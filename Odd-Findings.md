## Ops Manager
For `resource_definition`, why must you specify `type: integer` for `ram`,
`ephemeral_disk`, `persistent_disk`, and `cpu`? This feels like it should be
built-in to Ops Manager and extracted from Tile Authors as it would just be
duplicated for every `job_type`.

For `instance_definition`, why must you specific `type: instances`? Isn't this
implied? When would it ever been anything else? Along with that, why does this
have a property called `label`?

Maybe these aren't actually needed according to the [Ops Manager Example Tile Repo??](https://github.com/pivotal-cf-experimental/ops-manager-example/blob/master/example-product/metadata/example-product.yml.erb#L1019-L1038)


## BOSH
Can't use double quotes with the `p` helper.. 