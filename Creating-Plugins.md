Plugins allow one to add custom behavior to Rau.  Have a website that posts data in a non-standard format that you want to mirror to Blue Sky?  Write a plugin for that!  Want to write a fun bot that posts every so often?  Write a plugin for that!

# Creating the Plugin Project

Rau is written in C# using modern versions of .NET.  As of writing, it targets .NET 8.  To get started, create a class library project.

Using the Dotnet SDK, you can do this with the following commands.  This will create a skeleton Dotnet class library project and a unit test project.

```shell
mkdir MyRauPlugin
cd MyRauPlugin
dotnet new sln
mkdir MyRauPlugin
cd MyRauPlugin
dotnet new classlib
cd ..
dotnet sln add MyRauPlugin/MyRauPlugin.csproj

# Optional if you want to make unit tests
mkdir MyRauPlugin.Tests
cd MyRauPlugin.Tests
dotnet new mstest
dotnet add reference ../MyRauPlugin/MyRauPlugin.csproj
cd ..
dotnet sln add MyRauPlugin.Tests/MyRauPlugin.Tests.csproj
```

Open the .sln file in either Visual Studio, Rider, or VS Code.  Check the .csproj files and make sure the <TargetFramework> XML element is set to "net8.0" so it targets .NET 8.

## Adding Reference to Rau.Standard

Rau.Standard is a small project that contains interfaces and classes that plugins can use to invoke Rau's services and schedule events, log stuff, or make posts to the PDS.  Plugins must reference Rau.Standard, and can do so in one of three ways.  Pick the one that's easiest for you.

### Add Package Reference

Rau.Standard is a NuGet package that can be used to compile Rau Plugins without having Rau installed on a system, or having Rau's source code checked out.

To add a package reference, use the following commands (assuming your working directory is the same as the .sln file):

```shell
cd MyRauPlugin
dotnet add package Rau.Standard
```

If you need to target a specific version of Rau.Standard (e.g. your version or Rau is out of date for some reason), add the "--version x.y.z" flag to the end of the "dotnet add package" command.

Once the reference is added, edit MyRauPlugin.csproj and add "<PrivateAssets>all</PrivateAssets> to the Rau.Standard package.  This way, when compiling, Rau.Standard is not included in the output directory (it will already be included in the Rau installation, no need to include it with your plugin).

```XML
    <PackageReference Include="Rau.Standard" Version="1.0.0">
        <PrivateAssets>all</PrivateAssets>
    </PackageReference>
```

### Add Project Reference

If you don't like NuGet, you can instead checkout the Rau source code and add a project reference.  The recommended way to do that is to add a submodule to your plugin's git repository that checks out Rau's main repo.  From there, add a project reference with the following commands (this assumes the submodule was checked out in the same directory as the .sln file):

```shell
cd MyRauPlugin
dotnet add project ../Rau/src/Rau.Standard/Rau.Standard.csproj
```

After, you'll want to turn "copy local" off for the Rau.Standard project reference.  This disables copying the Rau.Standard.dll to your plugin's output directory (it will already be included in the Rau installation, no need to include it with your plugin).  To do this, edit MyRauPlugin.csproj and add the "<Private>false</Private>" line as show below:

```XML
<ProjectReference Include="..\Rau\src\Rau.Standard\Rau.Standard.csproj">
  <Private>false</Private>
</ProjectReference>
```
