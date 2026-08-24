---
name: zotero-codex-extra
description: This skill should be used when the user asks to manage Zotero collections and paper classification, reorganize a Zotero library directory structure, bulk-assign papers to collections, or write directly to the Zotero SQLite database. It extends the read-only zotero skill with collection-write capabilities via direct database manipulation.
version: 1.0.0
---

# Zotero Codex Extra

Operations for managing Zotero collections and paper classification beyond the read-only Zotero skill.

## Relation to the Zotero skill

- **zotero skill** handles: reading status, items, collections, tags; search; BibTeX export; import BibTeX/RIS records.
- **zotero-codex-extra** handles: **creating collections, renaming collections, moving items between collections, deleting stale collections, restructuring the library hierarchy** -- all operations that modify the Zotero library structure.

Load the zotero skill first for read operations. Use this extra skill when write operations are needed.

## Architecture overview

Zotero's local API (port 23119) is **read-only** for the local Desktop API (`/api/` path). The Connector (`/connector/`) supports importing new items but **cannot modify existing items' collection assignments**.

To modify collections or reassign items, write directly to the **Zotero SQLite database** at:
```
/Users/wusehn/Zotero/zotero.sqlite
```

The database is **locked by the running Zotero process**. Safe write workflow:
1. Stop Zotero (`lsof -ti :23119 | xargs kill -KILL`)
2. Back up the database
3. Write changes to SQLite directly
4. Restart Zotero
5. Verify via the read-only API

## Key database schema

### `collections` -- hierarchy

```sql
CREATE TABLE collections (
    collectionID INTEGER PRIMARY KEY,
    collectionName TEXT NOT NULL,
    parentCollectionID INT DEFAULT NULL,
    clientDateModified TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    libraryID INT NOT NULL,
    key TEXT NOT NULL,
    version INT NOT NULL DEFAULT 0,
    synced INT NOT NULL DEFAULT 0
);
```

**Important**: `parentCollectionID` references `collections.collectionID` (not the `key`). Null-parent collections are top-level.

### `collectionItems` -- which items are in which collections

```sql
CREATE TABLE collectionItems (
    collectionID INT NOT NULL,
    itemID INT NOT NULL,
    orderIndex INT NOT NULL DEFAULT 0,
    PRIMARY KEY (collectionID, itemID)
);
```

### `items` -- the items themselves

```sql
CREATE TABLE items (
    itemID INTEGER PRIMARY KEY,
    itemTypeID INT NOT NULL,
    clientDateModified TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    libraryID INT NOT NULL,
    key TEXT NOT NULL,
    version INT NOT NULL DEFAULT 0,
    synced INT NOT NULL DEFAULT 0
);
```

### `deletedCollections` -- tracking soft-deleted collections

```sql
CREATE TABLE deletedCollections (
    collectionID INTEGER PRIMARY KEY,
    dateDeleted DEFAULT CURRENT_TIMESTAMP NOT NULL
);
```

### `itemData` and `itemDataValues` -- item field values

FieldID 1 = title. Join: `itemData ∈ itemDataValues.valueID`.

### Key SQL pattern for listing top-level items with titles

```sql
SELECT i.itemID, i.key, idv.value AS title
FROM items i
LEFT JOIN itemData id ON i.itemID = id.itemID AND id.fieldID = 1
LEFT JOIN itemDataValues idv ON id.valueID = idv.valueID
WHERE i.key IN ('KEY1', 'KEY2')
ORDER BY i.itemID;
```

## Mapping between API keys and database IDs

| API | Database | Conversion |
|-----|----------|-----------|
| Collection key (e.g. `WCHHU57T`) | `collectionID` (int) | `SELECT collectionID FROM collections WHERE key='WCHHU57T'` |
| Item key (e.g. `M346BBPJ`) | `itemID` (int) | `SELECT itemID FROM items WHERE key='M346BBPJ'` |

## Safe write workflow

Always follow this exact sequence:

### 1. Stop Zotero
```bash
lsof -ti :23119 2>/dev/null | xargs kill -KILL 2>/dev/null; sleep 2
```
### 2. Back up
```bash
cp /Users/wusehn/Zotero/zotero.sqlite "/Users/wusehn/Zotero/zotero.sqlite.bak.$(date +%Y%m%d%H%M%S)"
```
### 3. Write changes
```python
db = sqlite3.connect('/Users/wusehn/Zotero/zotero.sqlite')
db.execute('PRAGMA busy_timeout = 30000')
db.execute('BEGIN IMMEDIATE')

# ... operations ...

# Always increment version counters
db.execute('UPDATE version SET version=? WHERE schema="userdata"', (new_ver,))
db.commit()
```
### 4. Restart Zotero
```bash
/Applications/Zotero.app/Contents/MacOS/zotero -foreground &
sleep 8
```
or use `zotero.py restart`.

### 5. Verify via API
```python
import json, urllib.request
base = 'http://127.0.0.1:23119/api/users/0'
req = urllib.request.Request(base + '/collections', headers={'Zotero-API-Version': '3'})
cols = json.load(urllib.request.urlopen(req))
for c in cols:
    url = base + f'/collections/{c["key"]}/items/top?limit=100'
    req = urllib.request.Request(url, headers={'Zotero-API-Version': '3'})
    items = json.load(urllib.request.urlopen(req))
    print(f'{c["data"]["name"]}: {len(items)}')
```

## Common operations

### Create a new collection
Generate an 8-char random key (uppercase + digits), INSERT with a new version number.

### Rename a collection
```sql
UPDATE collections SET collectionName=?, clientDateModified=?, version=?, synced=0 WHERE collectionID=?;
```

### Reparent a collection
```sql
UPDATE collections SET parentCollectionID=?, clientDateModified=?, version=?, synced=0 WHERE collectionID=?;
```

### Add items to a collection
```sql
INSERT INTO collectionItems (collectionID, itemID, orderIndex) VALUES (?, ?, ?);
UPDATE items SET version=?, synced=0, clientDateModified=? WHERE itemID=?;
```

### Remove items from a collection
```sql
DELETE FROM collectionItems WHERE collectionID=? AND itemID=?;
```

### Soft-delete a collection
Insert into `deletedCollections`, then update the collection's version.

### Bulk reassign items
1. DELETE all `collectionItems` for the parent collection
2. INSERT new collectionItems for target sub-collections
3. Update version/synced for each affected item

## Pitfalls

- **Do not write to SQLite while Zotero is running** -- database is locked.
- **Do not use `connector/saveItems` for modifying existing items** -- it creates duplicates.
- **Always increment version** and **set synced=0** on every modified row.
- **Use random 8-char keys** for new collections to avoid collisions.
- **Identify duplicates by itemID** (not API key) when cleaning up.
- **API may cache** after restart; wait a few seconds and retry if collection listing seems empty.

## Read-only API endpoints

Base: `http://127.0.0.1:23119/api/users/0`

- `/collections` -- all collections
- `/collections/{key}/items/top` -- top-level items in a collection
- `/items/{itemKey}` -- single item
- `/items/top?limit=200` -- all top-level items
- `/items/{itemKey}/children` -- attachments and notes
- `/tags` -- all tags
