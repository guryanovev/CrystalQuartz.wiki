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

#### 2.1.1 Scheduler instance

If you already have the `IScheduler` object instance then you can pass it directly to the configuration extension method:

```C#
public void Configuration(IAppBuilder app)
{
    IScheduler scheduler = StdSchedulerFactory.GetDefaultScheduler();

    // define the job and tie it to our HelloJob class
    IJobDetail job = JobBuilder.Create<HelloJob>()
        .WithIdentity("job1", "group1")
        .Build();

    // Trigger the job to run now, and then repeat every 10 seconds
    ITrigger trigger = TriggerBuilder.Create()
        .WithIdentity("trigger1", "group1")
        .StartNow()
        .WithSimpleSchedule(x => x
        .WithIntervalInSeconds(10)
        .RepeatForever())
        .Build();

    // Tell quartz to schedule the job using our trigger
    scheduler.ScheduleJob(job, trigger);

    scheduler.Start();

    /*
     * Init CrystalQuartz Panel with scheduler instance.
     */
    app.UseCrystalQuartz(scheduler);
}
```

[tbd]

#### 2.1.2 Scheduler Func provider

[tbd]

#### 2.1.3 Legacy Scheduler provider

[tbd]

### 2.2 Options

[tbd]