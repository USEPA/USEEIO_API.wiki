## Deploy the Go version locally

Once built, you can deploy the run the Go application is just a single executable file. The folder with the
data files, the server port, and the location of the static files (HTML,
JavaScript, CSS) of the application can be specified via command line arguments:

On Windows, open a command line, browse to the `build` directory and type:
```
app -data <folder with data files> -static <folder with static files> -port <server port>
```
All arguments are optional and the defaults are the same like starting the
application in the following way:

```
app -data data -static static -port 5000
```

## Deploying the Go version to a Cloud Foundry instance (like cloud.gov)
The go version can be deployed in a [Cloud Foundry](https://cloudfoundry.org/)
instance using the [binary build pack](https://docs.cloudfoundry.org/buildpacks/binary/index.html).
The script `apidoc/cfdist.bat` compiles the back-end for Linux and packages all the
resources into the folder `apidoc/cfdist` that can be then deployed using the
[Cloud Foundry Command Line Interface](https://docs.cloudfoundry.org/cf-cli/).

The `cfdist.bat` script expects that the `build` folder exists and that
you put the data that should be deployed with the server into the folder
`build/data`, otherwise it will exit with an error message. You should
then be able to run the script. You probably need to change the meta-data in the
`cfdist/manifest.yaml` file before deploying the application but in general the
workflow should look like this:

```bash
cd apidoc
cfdist.bat
cd cfdist
# change meta-data in manifest.yaml
cf login -a api.run.pivotal.io   # login
# deploy the application as binary package:
cf push -b https://github.com/cloudfoundry/binary-buildpack.git