### Creating .NET CefGlue Gtk Applications (32-bit)
**Note: Visual Studio 2017 is preferred.
Recent older versions like 2015 should work too but not supported.**

1. Create .NET Console Application
2. Ensure that the build platform target is x86.
3. From project property, change "Console Application"" to "Windows Application" [Project -> Properties -> Application -> Output type: "Windows Application"].
4. Add Chromely.CefGlue.Gtk.dll from [Nuget](https://www.nuget.org/packages/Chromely.CefGlue.Gtk/68.0.0-beta01) or [Binaries Folder](https://github.com/mattkol/Chromely/tree/master/binaries). 
5. If nuget package is not used in 4, add Chromely.Core.dll from [Binaries Folder](https://github.com/mattkol/Chromely/tree/master/binaries). 
6. Add the following code snippet to the Main function in Program.cs. 

**Notes on Upgrade to CefGlue version 70 and CefSharp version 71 (Chromely v4)** - Please [see](https://github.com/chromelyapps/Chromely/wiki/Upgrade-to-CefGlue-v70-and-CefSharp-v71).
````csharp
class Program
{
   static int Main(string[] args)
   {
      var startUrl = "https://google.com";

      var config = ChromelyConfiguration
                      .Create()
                      .WithHostMode(WindowState.Normal, true)
                      .WithHostTitle("chromely")
                      .WithHostIconFile("chromely.ico")
                      .WithAppArgs(args)
                      .WithHostSize(1000, 600)
                      .WithStartUrl(startUrl);

      using (var window = ChromelyWindow.Create(config))
      {
         return window.Run(args);
      }
  }
}
- Creates Chromely window of size 1000 x 600 pixels.
- Sets the window title to "chromely"
- Sets start url to "https://google.com"
- Centers the window 
````

7. Build the project.
8. Get Cef binaries from [download page](http://opensource.spotify.com/cefbuilds/index.html). Base Chromium version 59 or above (32-bit) with version matching Chromely.Unofficial.CefGlue.NetStd installed.
    * Copy all **files and folders** from /Release to the appropriate bin folder - where the project exe file is located.
    * Copy all **files and folders** from /Resources to appropriate bin folder - where the project exe file is located.

     For more info on cef binaries files/folders layout, please check - [CefGlue Application Layout](CefGlue-Application-Layout).

9. Get required [gtk binaries](https://github.com/mattkol/Chromely/tree/master/binaries/gtk32bit) or **Download Mono 32-bit** gtk binaries from [Mono Project](http://www.mono-project.com/download/) and copy necessary files to the bin folder.
10. Run the built exe file.
11. If successful the following will be shown:
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/getting_started_gtk.png)

