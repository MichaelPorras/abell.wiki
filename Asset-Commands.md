### Creating an asset 
Sending a dictionary with the following parameters will create an asset of the given type in abell. Each asset must contain an arbitrary owner, cloud, and unique abell_id. 

**NOTE**: The asset type for the provided asset must already be created.

###### Parameters:
```
{"type": "asset_type",    # (r) Asset type must already exist
"owner": "owner",         # (r) Arbitrary owner, helpful for grouping large sets of assets across types
"cloud": "dfw_dc",        # (r) Arbitrary "cloud", helpful for grouping assets in a single project or datacenter
"abell_id": "unique_id",  # (r) Unique id across ALL assets in abell
"key1": "value1"}         # (o) Any set of managed or unmanged key value pairs listed in the asset_type object
```
###### Options:
By appending "create_keys=true" to the end of the POST call, you can have abell automatically add managed keys into the asset_type object. This is useful for importing large amounts of TRUSTED data. Instead of manually creating each tracked key in the asset_type object, simply run this POST and the asset_type will be updated with the new keys.
```
curl -X POST http://<abell_ip:5000>/api/v1/asset?create_keys=true \
  -H 'content-type: application/json' \
  -d '{"type": "server", "owner": "rax", "cloud": "rax_dfw", "abell_id": "rax.dfw.1", "NEW_KEY": "value"}
```
In the above example, NEW_KEY will now be a managed key for asset type server.

###### Example:
```
curl -X POST http://<abell_ip:5000>/api/v1/asset \
  -H 'content-type: application/json' \
  -d '{"type": "server", "owner": "rax", "cloud": "rax_dfw", "abell_id": "rax.dfw.1"}
```

###### Returns:
```
{
  "code": 200,
  "details": {
    "info": "asset with abell_id: 3 created"
  },
  "payload": null
}
```
----------------------
### Deleting asset
This will remove an asset from abell. All assets matched by the required filter will be removed.

###### Parameters:
```
{"filter":                    # (r) Filter dict to match assets
     {"type": "asset_type",   # (r) Asset type must be a value in the filter
	      "abell_id":"5"} # (o) Key/value pairs to match desired assets
}
```

###### Example:
```
curl -X DELETE 'http://<abell_ip:5000>/api/v1/asset' \
  -H 'content-type: application/json'
  -d '{"filter": {"type": "server", "abell_id":"5"}}'
```

###### Returns:
```
{
  "code": 200,
  "details": {
    "deleted_asset_ids": [
      "5"
    ],
    "message": null
  },
  "payload": null
}
```