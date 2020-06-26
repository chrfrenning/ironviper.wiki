## How to get started with dev work

I have not tested this on anything but Linux. If you don't have a Linux box, fire up a Ubuntu Linux instance in Azure, git clone the code, run 'setup.sh --development' and then use Visual Studio Code SSH Remote from your mac or windows machine to the Ubuntu box. (You can also consider using WSL on Windows, or virtualization solutions.)

After running the 'setup.sh --development' script, you will have a configuration.toml file produced. (This file is not produced for normal users as it contains secret keys to the azure instances. Don't loose the file!)

Set environment variable DEBUG=1 to tell components to use local configuration data (by default they expect the settings to come through the cloud instances).

You will need a bunch of components to run the converter locally. Python, python requirements, ImageMagick, .NET Functions, etc. Some components must be compiled. I aim at building the setup.sh script so that all these components are installed for you and your Ubuntu box has everything needed to run all parts of the solution locally. (You will still need the cloud instance for storage, messaging, etc.)

I love starting over, so I'll consider creating a 'setup.sh --destroy' mode too that deletes all the cloud stuff for you. This way you have absolutely zero cost when not actively working on the code. For now, simply delete the resource group.

## Contributing

If you want to contribute, let me know! [DM me on Twitter](https://twitter.com/chrfrenning/) or [send me an email](mailto:christopher@frenning.com). I don't have contribution agreements in place yet, but we'll work something out.