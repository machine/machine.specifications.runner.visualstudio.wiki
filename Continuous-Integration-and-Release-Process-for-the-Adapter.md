# Releasing

## Release Versioning

The version is controlled in the [`appveyor.yml`](https://github.com/machine-visualstudio/machine.vstestadapter/blob/master/appveyor.yml) file in the root of the repository by the following section:

```
environment:
  release_version: '1.7.0-beta2'
  vsix_version: '1.7.0'
  assembly_version: '1.7.0'
```
Release of the NuGet is triggered by creating a Git tag "v1.2.3", etc.

## Access management and credentials

* NuGet.org - access to the package on the NuGet portal have:
   * https://github.com/ivanz
   * https://github.com/JonathanWilkins

* Visual Studio Gallery access have:
   * https://github.com/JonathanWilkins

* AppVeyor CI
   * Everyone in the `Admin` Team in the GitHub organization has Admin access to AppVeyor
   * The admin login details to the AppVeyor account are kept by https://github.com/ivanz
