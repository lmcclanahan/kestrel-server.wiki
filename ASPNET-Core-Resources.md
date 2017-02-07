# [Practical ASPNETCore](https://github.com/lmcclanahan/practical-aspnetcore)

# [Omnisharp Scaffolding](https://github.com/OmniSharp/omnisharp-scaffolding)
## Command line automation

The project type and application name can be specified as optional command line arguments:

    yo aspnet [projecttype [applicationname] [uiframework]]

The valid project types are:

- `emptyweb` for Empty Web Application
- `consoleapp` for Console Application
- `web` for Web Application
- `webbasic` for Web Application Basic
- `webapi` for Web API Application
- `nancy` for Nancy ASP.NET Application
- `classlibrary` for Class Library
- `unittest` Unit Test project (xUnit.net)
- `fsharp_emptyweb` for F# Empty Web Application
- `fsharp_console` for F# Console Application
- `fsharp_lib` for F# Class Library
- `fsharp_webapi` for F# Web API Application
- `fsharp_webbasic` for F# Web Application Basic
- `fsharp_test` for F# Unit Test project (xUnit.net)

The valid UI framework types are:

- `bootstrap` for Bootstrap (this is the default and does not have to be specified explicitly)
- `semantic` for Semantic UI

> Example: `yo aspnet webbasic "my semantic app" semantic` will create a "Web Application Basic" project called "my semantic app" using the Semantic UI framework.

> Example: `yo aspnet webbasic "my bootstrap app"` OR `yo aspnet webbasic "my bootstrap app" bootstrap` will create a "Web Application Basic" project called "my bootstrap app" using the Bootstrap framework.

## Related yeoman generators

The goal of `generator-aspnet` is to provide an experience consistent with creating new ASP.NET Core `dotnet cli` projects
and files in Visual Studio 2015.

The list of related generators [can be seen on our Wiki section](https://github.com/OmniSharp/generator-aspnet/wiki#related-yeoman-generators)

## Sub Generators

The alphabetic list of available sub generators (_to create files after the project has been created_):

* [aspnet:angularcontroller](#angularcontroller)
* [aspnet:angularcontrolleras](#angularcontrolleras)
* [aspnet:angulardirective](#angulardirective)
* [aspnet:angularfactory](#angularfactory)
* [aspnet:angularmodule](#angularmodule)
* [aspnet:appsettings](#appsettings)
* [aspnet:bowerjson](#bowerjson)
* [aspnet:class](#class)
* [aspnet:coffeescript](#coffeescript)
* [aspnet:dockerfile](#dockerfile)
* [aspnet:gitignore](#gitignore)
* [aspnet:gruntfile](#gruntfile)
* [aspnet:gulpfile](#gulpfile)
* [aspnet:htmlpage](#htmlpage)
* [aspnet:interface](#interface)
* [aspnet:javascript](#javascript)
* [aspnet:json](#json)
* [aspnet:jsonschema](#jsonschema)
* [aspnet:jsx](#jsx)
* [aspnet:middleware](#middleware)
* [aspnet:mvccontroller](#mvccontroller)
* [aspnet:mvcview](#mvcview)
* [aspnet:nuget](#nuget)
* [aspnet:packagejson](#packagejson)
* [aspnet:program](#program)
* [aspnet:readme](#readme)
* [aspnet:startup](#startup)
* [aspnet:stylesheet](#stylesheet)
* [aspnet:stylesheetless](#stylesheetless)
* [aspnet:stylesheetscss](#stylesheetscss)
* [aspnet:taghelper](#taghelper)
* [aspnet:textfile](#textfile)
* [aspnet:tfignore](#tfignore)
* [aspnet:typescript](#typescript)
* [aspnet:typescriptconfig](#typescriptconfig)
* [aspnet:typescriptjsx](#typescriptjsx)
* [aspnet:usersecrets](#usersecrets)
* [aspnet:webapicontroller](#webapicontroller)

** Note: files generated are created in the working directory, no conventions are forced **



# [Omnisharp ASPNET Yoman Generator for RAD](https://github.com/OmniSharp/generator-aspnet)
## Building OmniSharp Scaffolding

This project is currently using [condo][condo-url]: a cross-platform build, test, and packaging system for DNX-based projects. Once you have 
cloned the repository, you can build the project using the commands below:

### Windows
``` cmd
# with code coverage results
condo --coverage default

# without code coverage results
condo
```

*Note: code coverage results are only available on Windows. We are not currently aware of any cross-platform code coverage tools for dnx-based
projects.*