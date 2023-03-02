# Update Policy

I will try to keep the .NET version of the project up to date. That means i will keep in sync with the latest version and the LTS version of .NET. This means that it might be not possible to update the lib and use the latest features before you migrate also your projects. But if you don't migrate your projects to one of those .NET versions as well you might also not be able to use the latest EFCore version. Main purpose of the lib was to create EFCore fixtures.

The reason of this decision is to keep the code as easy as possible. Supporting older .NET versions like `netstandard2.0` for the .NET Framework would force me to write a lot of compiler directives and code for older C# versions.

If you think you need it you can start a discussion and/or file an issue.