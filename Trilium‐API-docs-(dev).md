trilium-sync uses the internal api instead of the external api.

this is documentation for that internal api.

## GET /api/tree
gets the tree data for the currently expanded notes.

if you want the full expanded tree data, use the subTreeNoteId: root

### expects
sid
(optional) query:
```
subTreeNoteId: (noteId)
```

### returns
The tree in json format:

```JSON
{
    "branches": [{
        "branchId": "none_root",
        "noteId": "root",
        "parentNoteId": "none",
        "notePosition": 0,
        "prefix": "",
        "isExpanded": true
    }],
    "notes": [{
        "noteId": "root",
        "title": "root",
        "isProtected": false,
        "type": "text",
        "mime": "text/html",
        "blobId": "z4PhNX7vuL3xVChQ1m2A"
    }],
    "attributes": [{
        "attributeId": "u2wfn2W7jfkb",
        "noteId": "uhTCDg8f7fwU",
        "type": "label",
        "name": "calendarRoot",
        "value": "",
        "position": 10,
        "isInheritable": false
    }]
}
```


## GET /api/notes/(noteid)
Get a note's info.

### expects
sid

### returns
```JSON
{
  "noteId": "JPiPByfvo2lA",
  "title": "(title)",
  "isProtected": false,
  "type": "text",
  "mime": "text/html",
  "blobId": "z4PhNX7vuL3xVChQ1m2A",
  "isDeleted": false,
  "dateCreated": "2025-06-27 22:48:01.909-0500",
  "dateModified": "2025-06-27 22:48:08.218-0500",
  "utcDateCreated": "2025-06-28 03:49:02.311Z",
  "utcDateModified": "2025-06-28 03:49:08.584Z"
}
```


## GET /api/notes/(noteid)/blob
Gets a note's content.

### expects
sid

### returns
```JSON
{
    "blobId": "JUqrmgvaDxRcBCEluWgX",
    "content": "(content in HTML)"
    "contentLength": 42,
    "dateModified": "2025-06-18 18:10:39.807-0500",
    "utcDateModified": "2025-06-18 23:11:35.119Z"
}
```


## PUT /api/notes/(noteid)/data
Updates a note with payload data (HTML).

### expects
sid
csrf

payload:
```JSON
{
    "content": "the content you want to put in html format"
}
```

### returns
nothing if valid, various error messages (auth or csrf) if not


## DELETE /api/notes/(noteid)
Deletes a note (still accessible in history).
do not use this!! will delete the clones as well.

### expects
sid
(maybe) csrf
(maybe) query data

### returns
nothing if valid


## POST /api/notes/(noteid)/children
Creates a note under the specified noteid (root for no parent)

### expects
query:

```
target: into
```
payload:
```JSON
{
    "content": "",
    "isProtected": false,
    "type": "text"
}
```

### returns
```JSON
{
    "note": {
        "noteId": "im5ePFrRsISg",
        "title": "New note",
        "isProtected": false,
        "type": "text",
        "mime": "text/html",
        "blobId": "z4PhNX7vuL3xVChQ1m2A",
        "isDeleted": false,
        "dateCreated": "2025-07-14 23:50:44.824-0500",
        "dateModified": "2025-07-14 23:50:44.824-0500",
        "utcDateCreated": "2025-07-15 04:50:56.738Z",
        "utcDateModified": "2025-07-15 04:50:56.739Z"
    },
    "branch": {
        "branchId": "root_im5ePFrRsISg",
        "noteId": "im5ePFrRsISg",
        "parentNoteId": "root",
        "prefix": null,
        "notePosition": 1000000149,
        "isExpanded": false,
        "isDeleted": false,
        "utcDateModified": "2025-07-15 04:50:56.741Z"
    }
}
```


## DELETE /api/branches/(branchId)
branchId is parentNoteId_noteId

### expects
sid
(maybe) csrf

query:
```
taskId: wNRmwBc2jS(?)
eraseNotes: false -- specifies if the note should be perma deleted
last: true(?)
```

### returns
```
{
    "noteDeleted": false -- specifies if the note was cloned or not
}
```


## PUT api/branches/none_root/expanded-subtree/1
expands the full tree(?)

### expects
sid
(maybe) csrf

### returns
```JSON
{
    "branchIds": [
        "root__hidden",
        "root_uhTCDg8f7fwU",
        "root_mYB5JsTPXW9M",
        "root_XqlkmGruhUqh",
        "root_bOVZfVVuqeF4"
    ]
}
```

## PUT /api/notes/(noteId)/title
updates the title of a note

### expects
sid
(maybe csrf)

payload:
```JSON
{
    "title": "(new title)"
}
```

### returns
Same as GET /api/notes/(noteId)