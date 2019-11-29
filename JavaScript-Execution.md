Frame handling allows developers to have access to the application browser and frames (**iframe**) objects, and with that JavaScript methods defined in the renderer can be executed from the browser.

To do that easily, a static helper class is provided - [CefSharp FrameHanlder](https://github.com/chromelyapps/Chromely/blob/master/src/Chromely.CefSharp.Winapi/FrameHandler.cs) or [CefGlue FrameHandler](https://github.com/chromelyapps/Chromely/blob/master/src/Chromely.CefGlue/FrameHandler.cs).

There are 3 methods provided:
* **GetMainFrame**
* **GetFrame** - requires the name of the frame as parameter.
* **GetBrowser**

To get the frame name, the developer will have to declare that in the **iframe** object.

````javascript
  <iframe id="demoframe" name="alldemoframe" .. />
  </div>
````
#### Executing JavaScript with CefSharp Apps
````csharp
  IFrame frame = FrameHandler.GetFrame(frameName);
  frame.ExecuteJavaScriptAsync(script);
````
#### Evaluating JavaScript with CefSharp Apps
````csharp
  IFrame frame = FrameHandler.GetFrame(frameName);
  Task<JavascriptResponse> javascriptResponse = frame.EvaluateScriptAsync(script);
  javascriptResponse.Wait();
````

#### Executing JavaScript with CefGlue Apps
````csharp
IFrame frame = FrameHandler.GetFrame(frameName);
frame.ExecuteJavaScript(script, null, 0);
````
For demo please see [CefSharp JavaScript](https://github.com/chromelyapps/demo-projects/blob/master/regular-chromely/Chromely.CefSharp.Winapi.Demo/app/pages/javascriptdemo.html) | [CefSharp Controller](https://github.com/chromelyapps/demo-projects/blob/master/regular-chromely/Chromely.CefSharp.Winapi.Demo/Controllers/ExecuteJavaScriptDemoController.cs) and [CefGlue JavaScript](https://github.com/chromelyapps/demo-projects/blob/master/regular-chromely/Chromely.CefGlue.Winapi.Demo/app/pages/javascriptdemo.html) | [CefGlue Controller](https://github.com/chromelyapps/demo-projects/blob/master/regular-chromely/Chromely.CefGlue.Winapi.Demo/Controllers/ExecuteJavaScriptDemoController.cs).

Demo Page:
![](https://github.com/chromelyapps/Chromely/blob/master/Screenshots/executejavascript.png)
