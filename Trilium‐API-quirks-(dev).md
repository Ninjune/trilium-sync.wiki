trilium-sync uses the internal api instead of the external api because the external api only allows accessing files through exporting/importing zips and I did not want to deal with that. this is documentation for me mainly for that internal api.

## GET /api/tree
### expects
sid

### returns
```JS
{
    branches: [

    ],
    notes: {

    },
    attributes: {}
}
```
## 