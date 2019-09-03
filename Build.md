## Build the models first

To build the USEEIO API from source, you must have generated data for the USEEIO models to be provided
in the specified [format](./doc/data_format.md). This may be performed using the [IO Model Builder
matio module](https://github.com/USEPA/IO-Model-Builder/blob/master/iomb/matio.py).


## Build the API documentation

The files in the [apidoc folder](https://github.com/USEPA/USEEIO_API/tree/master/apidoc) generate
 the documentation files of the USEEIO API from
  a [Swagger (OpenAPI)](https://swagger.io/specification/) document:
[apidoc.yaml](./apidoc.yaml). You can directly copy and edit the `apidoc.yaml`
file in the [Swagger Editor](http://editor.swagger.io/). We use
[Gulp](https://gulpjs.com/) and the
[bootprint-openapi](https://github.com/bootprint/bootprint-openapi) to build the
HTML page (with CSS and JavaScript) from this specification. So if you have
[npm]() and [Gulp](https://gulpjs.com/) installed, you can switch to the `apidoc`
folder, install the respective node modules, and finally run the build:

```bash
cd apidoc
npm install
gulp
```

The API documentation files are then located in the `apidoc/build` folder.



## Build the Go version
You need to have the Go compiler installed in order to build the Go version USEEIO API.
From within the go directory, On Windows, you simply run the `make.bat` file from the command line. This will create a `build`
 folder in the main directory. The model data then need to be put into a `data` folder inside the `build` folder.
 

 A cloud foundry distribution can then be created. See [Deploying to Cloud Foundry](Deploy.md).

