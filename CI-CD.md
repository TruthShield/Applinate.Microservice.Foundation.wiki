# CI/CD

The back-end stack is C#

### Setup
```posh
$ dotnet tool install Nuke.GlobalTool --global
```

### Build Project

The build project is [Build.sln](./Build.sln)

#### Build on Windows
```bat
./build.ps1
```

#### Build on Linux

```bat
sudo bash build.sh
```
> Note: You can setup and run the build through VsCode using the instructions [here](./docs/build-linux-vscode.md)


##CI/CD

the environemnt variable 'ci' MUST be set to 'ci' for the ci/cd server to mock out the encryption cert store
