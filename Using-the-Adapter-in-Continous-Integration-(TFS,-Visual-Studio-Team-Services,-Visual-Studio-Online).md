To run MSpec tests in [Visual Studio Team Services](https://www.visualstudio.com/products/visual-studio-team-services-vs) (previously known as Visual Studio Online / VSO):

1. Install the [Machine.Specifications.Runner.VisualStudio](https://www.nuget.org/packages/Machine.Specifications.Runner.VisualStudio/) NuGet package 

2. Use the `Visual Studio Test` task

That's it. The task will automatically pick up the presence adapter in the packages folder and use it to run the tests.

### Friendlier test results output

1. Create a `test.runsettings` file with the following `MSpec` section in it:

```xml
<RunSettings>
  <MSpec>
    <DisplayFullTestNameInOutput>true</DisplayFullTestNameInOutput>
  </MSpec>
</RunSettings>
```

2. In the `Execution Options` of the `Visual Studio Test` task set `Run Settings File` to point to the `test.runsettings` file.

#### Before:

![before](images/ci-names-before.jpg)

#### After:

![after](images/ci-names-after.jpg)
