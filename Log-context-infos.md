```cshart
using log4net;
using ToolsPack.Log4net;
using System.IO;
using System.Diagnostics;
using System.Reflection;

private static readonly ILog Log = LogManager.GetLogger(typeof(Global));
```

```csharp
Log4NetQuickSetup.SetUpFile(@"D:\dev\ws_dev03\lemonway_webservice_mb_xml\bin\Logs");

Log.Info("Service is started");
Log.InfoFormat("Environment.CurrentDirectory = {0}", Environment.CurrentDirectory);
Log.InfoFormat("Directory.CurrentDirectory = {0}", Directory.GetCurrentDirectory());
var assemblyLocation = Assembly.GetExecutingAssembly().Location;
Log.InfoFormat("ExecutingAssembly.Location = {0}", assemblyLocation);
Log.InfoFormat("ExecutingAssembly.Version = {0}", FileVersionInfo.GetVersionInfo(assemblyLocation).FileVersion);
```