```csharp
Log.Info("Service is started");
Log.InfoFormat("Environment.CurrentDirectory = {0}", Environment.CurrentDirectory);
Log.InfoFormat("Directory.CurrentDirectory = {0}", Directory.GetCurrentDirectory());
var assemblyLocation = Assembly.GetExecutingAssembly().Location;
Log.InfoFormat("ExecutingAssembly.Location = {0}", assemblyLocation);
Log.InfoFormat("ExecutingAssembly.Version = {0}", FileVersionInfo.GetVersionInfo(assemblyLocation).FileVersion);
```