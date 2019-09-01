## Build the models first

To build the USEEIO API from source, you must have generated data for the USEEIO models to be provided
in the specified [format](./doc/data_format.md). This may be performed using the [IO Model Builder
matio module](https://github.com/USEPA/IO-Model-Builder/blob/master/iomb/matio.py).



## Build the Go version
You need to have the Go compiler installed in order to build the Go version USEEIO API.
From within the go directory, On Windows, you simply run the `make.bat` file from the command line. This will create a `build`
 folder in the main directory. The model data then need to be put into a `data` folder inside the `build` folder.
 


 
 A cloud foundry distribution can then be created. See [Deploying to Cloud Foundry](Deploy.md).