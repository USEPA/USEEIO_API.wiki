## Build the models first

To build the USEEIO API from source, you must have generated data for the USEEIO models to be provided
in the specified [format](./doc/data_format.md). This may be performed using the [IO Model Builder
matio module](https://github.com/USEPA/IO-Model-Builder/blob/master/iomb/matio.py).

### Dependencies
1. [IO Model Builder](https://github.com/USEPA/IO-Model-Builder/)

## Build the API documentation

The files in the [apidoc folder](https://github.com/USEPA/USEEIO_API/tree/master/apidoc) generate
 the documentation files of the USEEIO API from
  a [Swagger (OpenAPI)](https://swagger.io/specification/) document:
[apidoc.yaml](https://github.com/USEPA/USEEIO_API/tree/master/apidoc/apidoc.yaml). You can directly copy and edit the `apidoc.yaml`
file in the [Swagger Editor](http://editor.swagger.io/). We use
[Gulp](https://gulpjs.com/) and the
[bootprint-openapi](https://github.com/bootprint/bootprint-openapi) to build the
HTML page (with CSS and JavaScript) from this specification. So if you have
[npm](https://www.npmjs.com/get-npm) and [Gulp](https://gulpjs.com/) installed, you can switch to the `apidoc`
folder, install the respective node modules with npm, and finally run the build using gulp:

### Dependencies
1. [npm >= 3.10](https://www.npmjs.com/get-npm)
2. [Gulp >= 3.9](https://gulpjs.com/)
3. [Gulp CLI >= 1.3]()

### Build API docs from the Windows command line
Starting from the root project folder (useeio_api):
```
...useeio_api>cd apidoc
...useeio_api\apidoc>npm install
...useeio_api\apidoc>gulp
```

The API documentation files are then created in the `apidoc/build` folder.

## Build the Go version of USEEIO_API
You need to have the Go compiler installed in order to build the Go version USEEIO API.

From within the go directory, On Windows, you simply run the `make.bat` file from the command line.
This will build both Windows x64 (app.exe) and Linux x64 (app) versions and put them in a
`build` folder in the main directory.

The model data then need to be put into a `data` folder inside the `build` folder.
 
### Dependencies
1. Windows x64
2. [Go >= 1.9](https://golang.org/doc/install)
3. [mux library of the golang Gorilla web toolkit](https://www.gorillatoolkit.org/pkg/mux)

### Build Go version from the Windows command line
```
...useeio_api>make.bat
```

### Build the Python version of USEEIO_API

