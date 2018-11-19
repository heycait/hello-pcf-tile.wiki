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

4. Create a BOSH release ([hello-pcf-release](https://github.com/heycait/hello-pcf-tile/tree/master/hello-pcf-release)) based off of Ops Manifest Example Release
   - The example-release contains a lot of configurable properties that are unnecessary for an MVP
   - Figure out how to actually run `bosh create-release` and create the release and tarball
5. Include the `hello-pcf-release` and `web_server` job in the tile and either create a new form or modify an existing one to pull operator input and put on the web page
6. Upload to Ops Manager and deploy. See this webpage exists and shows the operator input.
7. Add in testing with `ops-manifest` and `planitest`
