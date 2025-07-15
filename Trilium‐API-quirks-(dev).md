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
## 
