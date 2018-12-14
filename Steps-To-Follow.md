These are the rough steps I took in the progression of this exploration and Tile development.

Completed steps:
1. Create tile with minimum properties
2. Upload tile to Ops Manager 2.2 and see it succeed
   - [caitlyns-tile4.pivotal](https://github.com/heycait/hello-pcf-tile/blob/master/products/caitlyns-tile4.pivotal)
3. Include `job_types` section using a basic BOSH release
    - Use [cf-cli-release](https://github.com/bosh-packages/cf-cli-release) as all it does is include the `cf-cli`
    - Upload tile with job ([hello-pcf-tile-v2.pivotal](https://github.com/heycait/hello-pcf-tile/blob/master/products/hello-pcf-tile-v2.pivotal)) and Apply Changes
    - `ssh` on the VM and test that cf-cli works
       1. Use [smiths](https://github.com/pivotal-cf-experimental/smith) to ssh on
       2. `bosh ssh` onto the new VM
       3. `cd /var/vcap/packages/cf-cli-6-linux`
       4. run `./bin/cf`
4. Create a BOSH release ([hello-pcf-release](https://github.com/heycait/hello-pcf-tile/tree/master/hello-pcf-release)) based off of Ops Manifest Example Release
   - The example-release contains a lot of configurable properties that are unnecessary for an MVP
   - Figure out how to actually run `bosh create-release` and create the release and tarball
       - Needed to grab the actual tarballs for `nginx` and `pcre` and use the `bosh add-blob` commands which will include them in the `hello-pcf-release/blobs` directory and modify the `hello-pcf-release/config/blobs.yml`
         -  Ran: `bosh add-blob ~/Downloads/nginx-1.6.2.tar.gz nginx/nginx-1.6.2.tar.gz`
         - Updated the `hello-pcf-release/config/final.yml` to set the blobstore to local and the path to `hello-pcf-release/blobs`
       - Ran `bosh create-release --force --final --tarball=/tmp/hello-pcf-dev3.tgz` to create the tarball that I could add to the `hello-pcf-tile/releases` directory
5. Include the `hello-pcf-release` and `web_server` job in the tile and pull in operator input
6. Upload to Ops Manager and deploy.

Next steps:

7. See the deploy succeed and the web page serving up the operator configured message.
   - How to fix this?!?!?!
```
Task 482 | 00:55:10 | Preparing deployment: Preparing deployment (00:00:03)
Task 482 | 00:55:16 | Error: Unable to render instance groups for deployment. Errors are:
 - Unable to render jobs for instance group 'web_server'. Errors are:
   - Unable to render templates for job 'web_server'. Errors are:
     - Error filling in template 'index.html.erb' (line 11: undefined local variable or method `operator' for #<Bosh::Template::EvaluationContext:0x00007f4ff09c73f8>)
```
8. Add in testing with `ops-manifest` and `planitest`
