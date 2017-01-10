This article describes how you can use OWIN version of CrystalQuartz to plug Quartz.NET Scheduler viewer to your application.

## Setup ##

As a first step, you need to install [CrystalQuartz.Owin](http://nuget.org/List/Packages/CrystalQuartz.Owin) NuGet package to the target project:

```Install-Package CrystalQuartz.Owin```

That will add a `CrystalQuartz.Owin.dll` reference to your project. The `CrystalQuartz.Owin.dll` is a single dll that contains all the resources needed for CrystalQuartz to work.

## Configuration ##

The generic syntax for panel configuration looks like this:

```C#
/*
 * app is your IAppBuilder instance
 */
app.UseCrystalQuartz(schedulerOrProvider, options);
```

[tbd]