These are the rough steps I took in the progression of this exploration and Tile development.

Completed steps:
1. Create tile with minimum properties
2. Upload tile to Ops Manager and see it succeed
   - [caitlyns-tile4.pivotal](https://github.com/heycait/hello-pcf-tile/blob/master/products/caitlyns-tile4.pivotal)
3. Include `job_types` section using a basic BOSH release
    - Use [cf-cli-release](https://github.com/bosh-packages/cf-cli-release) as all it does is include the `cf-cli`
    - Upload tile with job ([hello-pcf-tile-v2.pivotal](https://github.com/heycait/hello-pcf-tile/blob/master/products/hello-pcf-tile-v2.pivotal)) and Apply Changes
    - `ssh` on the VM and test that cf-cli works
       1. Use [smiths](https://github.com/pivotal-cf-experimental/smith) to ssh on
       2. `bosh ssh` onto the new VM
       3. `cd /var/vcap/packages/cf-cli-6-linux`
       4. run `./bin/cf`

Next steps:

4. Use a BOSH release with a normal job and manifest
   - Add testing with `ops-manifest` and `planitest`
