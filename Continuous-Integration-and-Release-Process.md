# Releasing

## Release Versioning

The version is controlled in the [`appveyor.yml`](https://github.com/machine-visualstudio/machine.vstestadapter/blob/master/appveyor.yml) file in the root of the repository by the following section:

```
environment:
  release_version: '1.7.0-beta2'
  vsix_version: '1.7.0'
  assembly_version: '1.7.0'
```

With the above configuration and let's say build number *5* then the output of the build will result:

* NuGet package with version 1.7.0-beta2
* .VSIX (Visual Studio Extension) with version 1.7.0.5
* Assembly version 1.7.0.5

## Releasing the NuGet Package

1. Log-in into AppVeyor
2. Go to `Environments` and then `NuGet.org`
3. Click `Deploy`
4. Select the build to deploy.
5. Done.

## Releasing the Visual Studio Extension

1. Log-in into AppVeyor
2. Go to the build to deploy and click on `Artifacts`
3. Download `Machine.VSTestAdapter.vsix` and upload to Visual Studio Gallery


# Continuous Integration

## Overview

The project uses [AppVeyor](http://www.appveyor.com/) for:
* Continuous Integration (build + test run)
* Building the Visual Studio extenion 
* Creating and publishing the NuGet package

The latest build and build history is available at: https://ci.appveyor.com/project/machine-visualstudio/machine-vstestadapter

## Build Configuration

The build configuration is controlled through the [`appveyor.yml`](https://github.com/machine-visualstudio/machine.vstestadapter/blob/master/appveyor.yml) file in the root of the repository as per the [documentation here](http://www.appveyor.com/docs/build-configuration).

## Build Artifacts

There are two artifacts out of every successful build under the `Artifacts` tab:

1. The `Machine.VSTestAdapter.vsix` Visual Studio Extension
2. The `Machine.Specifications.Runner.VisualStudio.###version###.nupkg` NuGet package

## Build Triggers and Checks

The build in AppVeyor is triggered by the AppVeyor [webhook here](https://github.com/machine-visualstudio/machine.vstestadapter/settings/hooks) (only editable by admins) The webhook was automatically added by AppVeyor when it was authorized to access the organization.

The build is currently triggered when a pull request is created/updated and commits are pushed.

Pull requests can't be merged into `master` unless the CI build succeeds, which is achieved by GitHub `status checks` automatically provided by AppVeyor and [available to edit here](https://github.com/machine-visualstudio/machine.vstestadapter/settings/branches/master).


## Access management and credentials

* NuGet.org - access to the package on the NuGet portal have:
   * https://github.com/ivanz
   * https://github.com/JonathanWilkins

* Visual Studio Gallery access have:
   * https://github.com/JonathanWilkins

* AppVeyor CI
   * Everyone in the `Admin` Team in the GitHub organization has Admin access to AppVeyor
   * The admin login details to the AppVeyor account are kept by https://github.com/ivanz

* `machine-visualstudio-admin` GitHub user account used to connect AppVeyor to GitHub login details are held by:
  * https://github.com/ivanz