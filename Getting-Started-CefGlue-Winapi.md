### Creating .NET CefGlue Applications (64-bit)
**Note: Visual Studio 2017 is preferred.
Recent older versions like 2015 should work too but not supported.**

1. Create .NET Console Application
2. Ensure that the build platform target is x64.
3. From project property, change "Console Application"" to "Windows Application" [Project -> Properties -> Application -> Output type: "Windows Application"].
4. Add Chromely.CefGlue.Winapi from [Nuget](https://www.nuget.org/packages/Chromely.CefGlue.Winapi). (A warning may show, if this happens unload the project and reload.) 
  - Chromely.CefGlue.Winapi has following dependencies and should be verified
    * Winapi from [Nuget](https://www.nuget.org/packages/WinApi). (Ensure minimum of 4.0 version is installed that was released for .NET Standard.) 
    * Chromely.Core from [Nuget](https://www.nuget.org/packages/Chromely.Core)
5. Add the following code snippet to the Main function in Program.cs. 

**Notes on Upgrade to CefGlue version 70 and CefSharp version 71 (Chromely v4)** - Please [see](https://github.com/chromelyapps/Chromely/wiki/Upgrade-to-CefGlue-v70-and-CefSharp-v71).
````csharp
class Program
{
   static int Main(string[] args)
   {
      string startUrl = "https://google.com";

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

6. Build the project. From version 66 and above, building the project also downloads the required CEF binaries.
7. **From Chromely.CefGlue.Winapi version 66 and upward, CEF binaries download is not required anymore. Only valid for nuget packages.**

   If CEF binaries files/folders download is required, please check - [CefGlue Application Layout](CefGlue-Application-Layout).

8. Run the built exe file.
9. If successful the following will be shown:
![](https://github.com/mattkol/Chromely/blob/master/Screenshots/getting_started.png)

