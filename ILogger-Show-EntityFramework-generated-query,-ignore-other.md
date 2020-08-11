
```
public static readonly ILoggerFactory LoggerFactory = Microsoft.Extensions.Logging.LoggerFactory.Create(c =>
{
c.ClearProviders()
.AddFilter("Microsoft.EntityFrameworkCore.Database.Command", LogLevel.Debug)
.AddFilter("Microsoft.EntityFrameworkCore.Model.Validation", LogLevel.Warning)
.AddNLog(LogQuickConfig.SetupFileAndConsole("./logs/test.log"); //optional
}
```

in .csproj install package

```
<PackageReference Include="NLog.Extensions.Logging" Version="1.6.4" />
<PackageReference Include="ToolsPack.NLog" Version="2.0.0" />
```