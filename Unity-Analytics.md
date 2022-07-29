```
Got a "Heads up!" warning and you ended up here? Scroll all the way down for your solution.
```

## :warning: [NOTE] :warning:
This page describes the **legacy, deprecated Unity Analytics** that no longer accepts integration of new projects.  
UniSwitcher was equipped with the ability to send the event for each completed screen transition by using the "ScreenVisit" event in the deprecated Unity Analytics event set. However, with the new Unity Gaming Service (UGS) Analytics, such event name is no longer the standard.  
 
Although a pre-release, UniSwitcher 1.2.3 supports the new UGS Analytics. Please refer to [this page](UGS-Analytics) for information about tracking Scene changes by UniSwitcher by the new Analytics.

---

This plugin supports Unity Analytics. When UniSwitcher detects UA is enabled, it will send the 'ScreenVisit' event whenever `PerformSceneTransition` is called.    
If you want to track scene switch events, it is _strongly recommended_ to add `UniSwitcher.Domain.IReportable` to your `BaseScene` implementation.

## But why?

Unity Analytics has a [rate limit](https://docs.unity3d.com/Manual/UnityAnalyticsEventLimits.html) on the number of events sent per set time.  
Since UniSwitcher reports every scene change (its destination) using `AnalyticsEvent.ScreenVisit` by default, too many scene changes in a short period can easily cause the game to hit the rate limit. Such change can occur if you implement, e.g., a dialog scene that can occur multiple times.  
By implementing `IReportable`, you can suppress the scene transition event sent to Unity Analytics.

## Implementing `IReportable`

The interface `IReportable` requires implementing the `DoNotReport` method.  
This method indicates Scenes that should _not_ be reported of their transitions, e.g., scenes that contain dialogs.  

```csharp
public class Scene: BaseScene, IReportable
{
    // Your implementation here

    /// <summary>
    /// If this returns true, DO NOT SEND ANALYTICS REPORT.
    /// </summary>
    /// <returns></returns>
    public bool DoNotReport()
    {
        var self = this;
        return NonReportingScenes().Any(scene => self == scene);
    }

    // Suppose that this is your pause dialog scene.
    public static Scene PauseDialog => new Scene("pause_dialog.unity");

    /// <summary>
    /// Scenes you DON'T want to send analytics reports about
    /// because, e.g., it can be loaded in quick succession.
    /// NOTE: This is just one way to implement this behavior;
    ///       if you have a better idea, you may use it instead.
    /// </summary>
    /// <returns></returns>
    private static IEnumerable<Scene> NonReportingScenes()
    {
        // List all scenes you want to suppress using 'yield return.'
        yield return PauseDialog;
    }
}
```

---

## :question: I received a _"Heads up!"_ warning from this plugin, and was sent to this page. What is this?

This plugin can send Analytics events to Unity Analytics when Scene transitions occur. 
You received this message because UniSwitcher detected the "Analytics Library" package in your Unity project. 

:arrow_down: Choose the headings that best describe your situation, and follow the instructions to get rid of this message. :arrow_down:

### :one: I did not mean to use such analysis; There is currently no plan to integrate analysis events.

In this case, it is best that you remove the "Analytics Library" package (`com.unity.analytics`) entirely from your Unity project.  
Use Package Manager to remove it.

### :two: I use UGS Analytics to track other events, but I don't need to record "Scene visited" events.

In this case, you can suppress the _"Heads up!"_ message by overriding this member in your `BaseScene` class.

```csharp
public class MyScene: BaseScene {
    // Set this member to true to suppress the message entirely.
    public override bool SuppressEvent => true;
}
```

### :three: I use Unity Analytics to track other events, and I'd like to track "Scene visited" events.

Please follow the instruction above on this page (note: Unity Analytics is deprecated and migration to UGS Analytics is recommended.)