**Applies Only to CefSharp apps**

.NET object bounded to JavaScript details can be found on CefSharp [site](https://github.com/cefsharp/CefSharp/wiki/General-Usage#3-how-do-you-expose-a-net-class-to-javascript) at section [How do you expose a .NET class to JavaScript?].

Chromely allows .NET objects exposed to JavaScript to be registered in [ChromelyConfiguration](https://github.com/mattkol/Chromely/blob/master/src/Chromely.Core/ChromelyConfiguration.cs). Registration is done by adding instance of [ChromelyJsHandler](https://github.com/mattkol/Chromely/blob/master/src/Chromely.Core/ChromelyJsHandler.cs) to the IoC container. The ChromelyJsHandler:

 ````csharp
 public class ChromelyJsHandler
 {
       ......

        public string Key { get; private set; }
        public string JsMethod { get; set; }
        public object BoundObject { get; set; }
        public object BindingOptions { get; set; }
        public bool RegisterAsAsync { get; set; }
    }

where RegisterAsAsync determines whether CefSharp RegisterAsyncJsObject or RegisterJsObject method is used for registration.
 ````

Following is an example of how registration is done:

 ````csharp
ChromelyConfiguration config = ChromelyConfiguration()
                              .Create()
                              ....
                              .RegisterJsHandler("boundControllerAsync", new CefSharpBoundObject(), null, true);
                              .RegisterJsHandler("boundControllerAsync2", new NewCefSharpBoundObject(), null, false);
                              .....
````