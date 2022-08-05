# Install dependencies

These plugins are required:

* [Zenject](https://github.com/modesttree/Zenject)
* [UniTask](https://github.com/Cysharp/UniTask)

If you install UniSwitcher using UPM, they will be included automatically.

> [NOTE]  
> If you have been using these plugins from the "Plugins" folder, you will run into issues  
> because they and the ones that UniSwitcher pulls via UPM clash with each other.  
> If this happens, you will need to remove the dependency from the "Plugins" folder.

# Enable UniSwitcher in your Project

If you have not used Zenject in this project, follow the next steps:
1. In all the scenes, **place `Scene Context`** by [GameObject] > [Zenject] > [Scene Context].  
   You don't have to do anything on it - place it and leave it.
1. **[Create `Project Context`](https://github.com/modesttree/Zenject#global-bindings-using-project-context)** in `Resources` folder.

After that, or if you already are using Zenject, start from here:
1. **Attach `UniSwitcherInstaller`** to `Project Context` as a component.  
   The component comes pre-filled with the default implementations of UniSwitcher components.
1. **Drag that component in the `Mono Installers` list in the `Project Context` component.**
1. Copy the following into a new file. **This is where you write your Scene definitions!**
    ```csharp
    using UniSwitcher.Domain;

    public class Scene: BaseScene
    {
        ///////////////////////////////////////
        // WRITE YOUR SCENE DEFINITION HERE! //
        ///////////////////////////////////////

        private Scene(string rawValue) : base(rawValue)
        { }
    }
    ```
1. In the file above, you will want to add the Scenes that are in your game like this; it should be a static property:
    ```csharp
    public static Scene FirstScene => new Scene("Assets/Scenes/SampleScene.unity");
    ```

# Change the Scene

To access the scene-changing ability of UniSwitcher, you need to use `Switcher.`

This class is an abstract class extending `MonoBehaviour,` so you can attach the script
as a component on your GameObject.

```csharp
public class SceneController: Switcher
{
    // This is a MonoBehaviour - you can use Unity event methods such as Start and Update
}
```

In this class, `PerformSceneTransition,` `ChangeScene,` and several other methods are provided.  
To change the scene, call this:

```csharp
PerformSceneTransition(
  ChangeScene(Scene.FirstScene)
);
```