Download all the package, fix the nuget project references

## Package console

    Update-Package -Project YourProjectName
    Update-Package -reinstall
    Update-Package -reinstall -Project YourProjectName

## Nuget command

    nuget install packages.config
    nuget restore YourSolution.sln
    nuget update YourSolution.sln

# Redirect binding

Some installed nuget package depends on the `log4net-1.2.14`, but you've just upgrade it to `log4net-1.2.15` and got the 
*"Could not load file or assembly.."*

    Get-Project All | Add-BindingRedirect

[Source](http://blog.maartenballiauw.be/post/2014/11/27/Could-not-load-file-or-assembly-NuGet-Assembly-Redirects.aspx)