# Local Installation for software programmers

Please refer to the User Manual (UM) and LMMD
[Software Configuration Management (SCM)](https://qatrack.epa.gov/media/sop_tab/1399/G-LMMD-SOP-1399-0_SCM_signed.pdf)[Internal EPA link only]
  SOP for more information.

## Export the model files and create the models.csv metadata file first

To build the USEEIO API from source, you must have generated data for the USEEIO models to be provided
in the specified [format](./doc/data_format.md). This should be performed using the [IO Model Builder
matio module](https://github.com/USEPA/IO-Model-Builder/blob/master/iomb/matio.py).
Assume 'eeio_model' is already created like in the [IO-Model-Builder example](https://github.com/USEPA/IO-Model-Builder/blob/master/example/example.ipynb)

```
import iomb.matio
model_matrices = matio.Matrices(eeio_model)
#Assume the data_dir is the same 'data' directory for USEEIO API model data
#exportDQImatrices is a parameter than specifies whether the data quality
#matrices should be exported
model_matrices.export_for_api(data_dir,exportDQImatrices=True)
```

This will export all the data files needed for the USEEIO API _except_:

1. [demands.csv](https://github.com/USEPA/USEEIO_API/blob/master/doc/data_format.md#demandscsv) and demand json files
2. [models.csv](https://github.com/USEPA/USEEIO_API/blob/master/doc/data_format.md#modelscsv)

The demand files can be created using a csv file in the [standard iomb demand format](https://github.com/USEPA/IO-Model-Builder/blob/master/doc/data_format.md#demand-vectors)
and the [prepare_demands.py](https://github.com/USEPA/IO-Model-Builder/blob/master/scripts/prepare_demands.py)
script.

The models.csv file must be created manually to define the models to be included.

### Prerequisites

1. Python 3x
2. [IO Model Builder] >= v1.2(<https://github.com/USEPA/IO-Model-Builder/)>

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

### Prerequisites npm/gulp

1. [npm >= 3.10](https://www.npmjs.com/get-npm)
2. [Gulp >= 3.9](https://gulpjs.com/)
3. [Gulp CLI >= 1.3](https://chocolatey.org/packages/gulp-cli/1.3.0)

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

### Prerequisites Go

1. Windows x64
2. [Go >= 1.9](https://golang.org/doc/install)

### Build Go version from the Windows command line

```
...useeio_api\go>make.bat
```

### Build the Python version of USEEIO_API

Building and deploying the Python version to localhost are done simulataenously. See [Deploying the Python version locally](Deploy.md#Deploying the Python version locally).

### Prerequisites Python

1. Python 3x
2. numpy >= 1.17
3. requests >= 2.20
4. flask >= 1.1
Once python is installed and pip is available from the command line, the other requirements can be installed like:

```
>pip install numpy
>pip install requests
>pip install flask
```
