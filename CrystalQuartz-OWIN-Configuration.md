This article describes how you can use OWIN version of CrystalQuartz to plug Quartz.NET Scheduler viewer into your application.

## 1. Setup ##

As a first step, you need to install [CrystalQuartz.Owin](http://nuget.org/List/Packages/CrystalQuartz.Owin) NuGet package to the target project:

```Install-Package CrystalQuartz.Owin```

That will add a `CrystalQuartz.Owin.dll` reference to your project. The `CrystalQuartz.Owin.dll` is a single dll that contains all the resources needed for CrystalQuartz to work.

## 2. Configuration ##

The generic syntax for panel configuration looks like this:

```C#
/*
 * app is your IAppBuilder instance
 */
app.UseCrystalQuartz(schedulerOrProvider, options);
```

The `UseCrystalQuartz` is an extension method that adds panel middleware to your environment. The arguments are:

* `schedulerOrProvider` is a direct `IScheduler` reference or a provider poining to it;
* `options` is an optional for panel customization.

### 2.1 Configuration - Scheduler

If you already have the `IScheduler` object instance then you can pass it directly to the configuration extension method.
[tbd]