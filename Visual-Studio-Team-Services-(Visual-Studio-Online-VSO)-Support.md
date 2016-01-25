To run MSpec tests in [Visual Studio Team Services](https://www.visualstudio.com/products/visual-studio-team-services-vs) (previously known as Visual Studio Online / VSO):

1. Make sure that the NuGet package is installed in at least one of your projecst
2. Add a `Visual Studio Test` task

That's it. The task will automatically pick up the presence adapter and use it to run the tests.