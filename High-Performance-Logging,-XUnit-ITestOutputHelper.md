https://learn.microsoft.com/en-us/dotnet/core/extensions/high-performance-logging

```C#
using Microsoft.Extensions.Logging;

public static partial class LoggerMessageDefGen
{
    [LoggerMessage(EventId = 0, Level = LogLevel.Information, Message = "Send request {message}")]
    public static partial void LogSendRequest(this ILogger logger, string message);
}
```

```C#
using Microsoft.Extensions.Logging;

ILoggerFactory LogFactory = LoggerFactory.Create(conf =>
{
    conf.AddConsole();
});
ILogger logger = LogFactory.CreateLogger("G");

logger.LogSendRequest("Hello World");
```


# XUnit ITestOutputHelper

https://xunit.net/docs/capturing-output#output-in-extensions

```sh
dotnet test --logger "console;verbosity=detailed"
dotnet test -filter:DisplayName~MyTest --logger "console;verbosity=detailed"
```
