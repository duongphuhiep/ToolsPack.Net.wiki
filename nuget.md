Download all the package, fix the nuget project references

## Package console

    Update-Package -Project YourProjectName
    Update-Package -reinstall
    Update-Package -reinstall -Project YourProjectName

## Nuget command

    nuget install packages.config
    nuget restore YourSolution.sln
    nuget update YourSolution.sln


