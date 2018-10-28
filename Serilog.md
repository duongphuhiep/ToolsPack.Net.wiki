[log4net] is complicate to configure. You will have to do [several steps](/duongphuhiep/ToolsPack.Net/wiki/log4net) to be able to use it in a new project.

It is the reason why I made the [ToolsPack.Log4net](https://www.nuget.org/packages/ToolsPack.Log4net/) which provides a [Log4netQuickSetup](https://github.com/duongphuhiep/ToolsPack.Net/blob/master/ToolsPack.Log4net/Log4netQuickSetup.cs) class to do the "boring" work, and help you to quickly got [log4net] working in your new project (or unit test project).

Unfortunately all of this have not yet available on [.NetCore] (the future of .NET framework)

Fortunately, I discover a better / quicker way to get log file in a new .NET and [.NetCore] project:

# [Serilog]

Go to your new .NET or .NetCore project, do you want some logs?

**Step 1**) Use nuget to install/add these packages to your project

* [Serilog](https://www.nuget.org/packages/Serilog)
* [Serilog.Sinks.RollingFile](https://www.nuget.org/packages/Serilog.Sinks.RollingFile)
* [Serilog.Sinks.Console](https://www.nuget.org/packages/Serilog.Sinks.Console)

**Step 2**) Setup in your code
```csharp
//once time config
Log.Logger = new LoggerConfiguration()
                .MinimumLevel.Debug()
                .Enrich.FromLogContext()
                .WriteTo.Console()  //write log to console, delete it if you don't want to
                .WriteTo.RollingFile("./logs/myproject-{Date}.log") //write log to a file
                .CreateLogger();

Log.Information("Here some logs");
```
My above setup will write log message to both Console and log file.

=> You got logs in your project with no hassle!

# Quick snippets

**xunit** test case

```c#
using Xunit;
using Xunit.Abstractions;
using Serilog;

public class SomethingTest
{
  public SomethingTest(ITestOutputHelper output)
  {
    Log.Logger = new LoggerConfiguration()
      .MinimumLevel.Debug()
      .Enrich.FromLogContext()
      .WriteTo.Xunit(output, outputTemplate: "[{Timestamp:HH:mm:ss,fff} {Level:u3}] {Message:lj}{NewLine}{Exception}")  //write log to xunit output
      .CreateLogger();
  }
  
  [Fact]
  public void FuncTest()
  {
    Log.Information("Here some logs {0} {@object}", foo, bar);
  }
}
```

[log4net]: https://logging.apache.org/log4net/
[.NetCore]: https://www.microsoft.com/net/
[Serilog]: https://serilog.net/