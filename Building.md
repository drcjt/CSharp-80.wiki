In Visual Studio load up the solution file, CSharp-80.sln, and just build.
Note that by default it'll build with a target platform of TRS80.

Although it is possible to alter the target platform in Visual Studio it can be easier to just build from the command line using msbuild:

`msbuild.exe CSharp-80.sln /p:TargetPlatform=ZXSpectrum /p:Configuration=Release`

The current values for TargetPlatform include:
* Trs80
* ZXSpectrum
* CPM
