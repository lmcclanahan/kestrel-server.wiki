https://github.com/OmniSharp/generator-aspnet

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