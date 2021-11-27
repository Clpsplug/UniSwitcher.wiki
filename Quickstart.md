# Install dependencies

These plugins are required:

```
* [Zenject](https://github.com/modesttree/Zenject) v9.1.0
* [UniTask](https://github.com/Cysharp/UniTask) v2.0.31
```

# Enable UniSwitcher in your Project

1. In all the scenes, **place `Scene Context`** by [GameObject] > [Zenject] > [Scene Context].  
   You don't have to do anything on it - place it and leave it.
1. **[Create `Project Context`](https://github.com/modesttree/Zenject#global-bindings-using-project-context)** in `Resources` folder.
1. **Attach `UniSwitcherInstaller`** to `Project Context` as a component.  
   The component comes pre-filled with the default implementations of UniSwitcher components.
1. **Drag that component in the `Mono Installers` list in the `Project Context` component.**
1. Copy the following into a new file. This is how UniSwitcher handles Scenes.
  ```csharp
  using UniSwitcher.Domain;
  public class MyScene: IScene {
    private readonly string _rawValue;
    public MyScene(string rawValue) {
      _rawValue = rawValue;
    }
    
    public string GetRawValue() {
      return _rawValue;
    }
  }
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
  ChangeScene(
    new MyScene("Assets/path/to/scene.unity")
  )
);
```