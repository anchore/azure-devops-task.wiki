# Building and Running Locally

### Dependencies
```
sudo apt-get install nodejs npm -y
sudo npm install -g typescript
sudo npm install -g tfx-cli
```

### Installing and Building the Task

```
cd /path/to/azure-devops-task/anchore-task
npm install
npm run build
```

In order to pass in inputs you must set environment variables using the `INPUT_<VARIABLENAME>` format. In order to run the task, the following environment variables *must* be set.

### Running the Task

```
INPUT_IMAGE=<your image>
INPUT_ANCHOREVERSION=<your version>
BUILD_SOURCESDIRECTORY=/path/to/azure-devops-task/anchore-task
```

Explanation:
* `image` is the only required input, it must be a valid image.  
* `anchoreVersion` has a default value in the pipeline itself, however it does not carry over to a developers environment so it must be set.  
* The `BUILD_SOURCESDIRECTORY` variable is an Azure Pipelines built-in variable that is used to get the directory of the repository. This must point to the `anchore-task/` directory.  

Please reference `anchore-task/task.json` or the README for a list of the other variables offered within this task.

In order to run the task use npm
```
npm run app
```

# Publishing the Extension

Please refer to [Microsoft documentation](https://docs.microsoft.com/en-us/azure/devops/extend/develop/add-build-task?view=azure-devops) for creating build and release tasks.

Everything should be set up for building and publishing the tasks. To do so you must increment the version manually in
```
anchore-task/task.json
```

So that it matches the next version of extension. Then when you are ready to build the extension to publish it, use the `tfx` utility in the root of the project (where `vss-extension.json` is located). The extension is packaged up in a `.vsix` file. This file must be uploaded to the Marketplace and can be done so manually or automatically using the `tfx` utility.

To simply create the `.vsix` file for manual upload use
```
tfx extension create --manifest-globs ./vss-extension.json --rev-version
```

If you would like to create *and* publish the extension you can use
```
tfx extension publish --rev-version
```

You will need a PAT which can be generated following [these instructions](https://docs.microsoft.com/en-us/azure/devops/extend/publish/command-line?view=azure-devops)


# Useful Links

* [Microsoft Tutorial for Creating Extensions](https://docs.microsoft.com/en-us/azure/devops/extend/develop/add-build-task?view=azure-devops)
* [Extension Manifest Reference (ex. vss-extenstion.json)](https://docs.microsoft.com/en-us/azure/devops/extend/develop/manifest?view=azure-devops)
* [Azure DevOps SDK](https://github.com/microsoft/azure-pipelines-task-lib)
