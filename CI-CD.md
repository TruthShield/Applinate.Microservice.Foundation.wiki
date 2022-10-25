# DevOps

Build health is the priority
  - We use the [trunk based development](https://trunkbaseddevelopment.com/) model.
    - We use **short-lived** (1-2 day) feature branches for checking the build and conducting peer reviews.
    - We allocate time every day for code reviews and merge changes as fast as possible.
    - We use release branches off the trunk (main) branch.
  - Code is checked in to a branch every day and merged into the `main` branch the next day (three business days at the longest)
  - any merge much pass full CI build steps before being merged
  - We require all changes undergo a peer review before being merged.
  - We constantly enhance our build pipeline to automate as much of the review as possible.
- We use [Nuke](https://nuke.build/) for C# builds.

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

## CI/CD Environment Variables

the environment variable 'ci' MUST be set to 'ci' for the build script to mock out the encryption cert store
