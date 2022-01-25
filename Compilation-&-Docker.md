# 🐳 Compilation & docker

Here are additional explanations on how to compile ExploreASL as well as the general docker build process.

## Compile ExploreASL

If you want to compile ExploreASL, you need to have access to the [Matlab Compiler](https://www.mathworks.com/products/compiler.html). The version of Matlab Runtime which is required to run your compiled code is linked the version that was used for the compilation. Make sure to install the correct version of the [Matlab Runtime](https://www.mathworks.com/products/compiler/matlab-runtime.html). To compile ExploreASL we run `xASL_adm_MakeStandalone`. To simplify the process and especially the build process of the docker, we usually compile the `latest` version. This is done by running the following command:

```matlab
xASL_adm_MakeStandalone(compilationPath, 1, 1);
```

For each release we upload the zipped and compiled linux version of ExploreASL to our google drive. Until now we always used Matlab `R2019b` for that.

## Docker ExploreASL

After uploading the zipped ExploreASL as `latest` to our google drive, we need to follow the deploy build process. There is additional information in the Deploy Repository README file, which is private. 



