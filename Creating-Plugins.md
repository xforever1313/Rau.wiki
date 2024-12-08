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

### Add a Direct Reference

If Rau is already installed on your computer, you can have your plugin reference the installed Rau.Standard.dll directly.  However, this means that if you try building your project on a computer that does not have Rau installed, it will not compile.

In your plugin's .csproj, add the following lines:

```XML
<ItemGroup>
    <Reference Include="Rau.Standard">
        <HintPath>/usr/lib/Rau/bin/Rau.Standard.dll</HintPath>
    </Reference>
</ItemGroup>
```

# Writing Plugin Code

With your .csproj all set up, you can now start writing Rau Plugins.  To do so, your project must have at least one class that implements the [IRauPlugin](https://github.com/xforever1313/Rau/blob/main/src/Rau.Standard/IRauPlugin.cs) interface, and has the [RauPluginAttribute](https://github.com/xforever1313/Rau/blob/main/src/Rau.Standard/RauPluginAttribute.cs).

You assembly can have more than one plugin inside of it if you choose, but generally speaking its recommended to have one plugin per assembly.

Your assembly should have somewhere in it an assembly-level RauConfigurationNamespaceAttribute defined.  When defined, the given namespace will be included when compiling Rau's config.  This way, a user doesn't need to remember to include your plugin's namespace when writing the config file.

## Implement IRauPlugin Interface

Your plugin class should look something like the following.  It has the RauPlugin attribute set, and the class implements the IRauPlugin interface.

```C#
using Rau.Standard;
using Rau.Standard.Configuration;

// Assembly-level attribute can go anywhere, but its usually put in
// the same file as the plugin implementation for convenience.
[assembly:RauConfigurationNamespace( $"MyRauPlugin" )]

namespace MyRauPlugin
{
    [RauPlugin( PluginId )]
    public sealed class MyPlugin : IRauPlugin
    {
        // ---------------- Fields ----------------

        internal const string PluginId = "C603CF33-1056-4794-BF3D-744400FBB79B";

        public static readonly Guid PluginGuid = Guid.Parse( PluginId );

        private IRauApi? api;

        // ---------------- Constructor ----------------

        public MyPlugin()
        {
            this.PluginVersion = GetType().Assembly.GetName().Version ?? new Version( 0, 0, 0 );
        }

        // ---------------- Properties ----------------

        public string PluginName => "My Plugin";

        public Version PluginVersion { get; }

        Guid IRauPlugin.PluginGuid => PluginGuid;

        internal IRauApi Api =>
            this.api ?? throw new InvalidOperationException( $"Tried to grab the API before {nameof( Initialize )} was called." );

        // ---------------- Methods ----------------
        
        // Initialize is called after the configuration file's ConfigureRauSettings method is called,
        // but before ConfigureBot() is called.

        public void Initialize( IRauApi api )
        {
            this.api = api;

            // TODO: Implement your plugin by calling services in the IRauApi.
        }

        public void Dispose()
        {
            // TODO: Clean up your plugin

            this.api = null;
        }
    }
```

## Add IRauApi Extension Methods

This step is optional, but will be very useful to your users.  By adding IRauApi extension methods, users of your plugin can call helper methods in the config file so they don't need to type as much.

At a minimum, you should have a helper method that gets a direct reference to your plugin.  That looks like this:

```C#
    public static class IRauApiExtensions
    {
        public static MyPlugin GetMyRauPlugin( this IRauApi api )
        {
            return api.GetPlugin<MyPlugin>( MyPlugin.PluginGuid );
        }
    }
```

Users can then invoke your plugin's methods in the config file using the following code in the ConfigureBot method:

```C#
api.GetMyRauPlugin().SetSomeSetting( 3 );
```

# Install

Users can reference your plugin in the config file using the #plugin directive, and pass in any path to the .dll.  Therefore, you can install your plugins wherever you want, you just need to tell your users the installation path so they can reference it in their config file.

As of writing, I'm not sure where the best place to install them would be.  Official plugins go inside of the "Plugins" directory of the Rau installation, but I'm unsure if sticking them in there is wise in case of re-installs or upgrades of Rau itself.