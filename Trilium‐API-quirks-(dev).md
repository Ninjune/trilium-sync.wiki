trilium-sync uses the internal api instead of the external api because the external api only allows accessing files through exporting/importing zips and I did not want to deal with that. this is documentation for me mainly for that internal api.

## GET /api/tree
### expects
sid

### returns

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

## PUT /api/notes/(noteid)/data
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
### expects
sid
(maybe) csrf
(maybe) query data

### returns
nothing if valid

## POST /api/notes/(noteid)/children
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
