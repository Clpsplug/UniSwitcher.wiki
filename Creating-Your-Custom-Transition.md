To get the full potential of UniSwitcher, definitely create a transition effect!

## What the Transition Effect for UniSwitcher looks like

A transition effect in UniSwitcher **exists as a GameObject in your game.** 
It must check all the following boxes.

-----

* [x] Must be able to handle all four states defined in `TransitionState`.
* [x] Is a Canvas GameObject with a script (at the root) that implements `ITransitionBackgroundController`.
* [x] Is a prefab.
* [x] Is referenced from the `UniSwitcherInstaller`.

-----

## Enum `TransitionState`

In UniSwitcher, the Transition is defined in four states, which is defined in the `TransitionState` enum.

|State Name|Description|
|:---:|:---|
|Ready|The Transition is not started, i.e., ready for deployment. This one is the default state.|
|In|This is where the previous scene is getting covered with the transition screen.|
|Wait|The user only sees the transition screen.|
|Out|This is where the next scene starts to appear below the transition screen.|

### How do the states change?
(This diagram is here until GitHub Wiki supports mermaid notations)  
![Diagram](https://mermaid.ink/img/pako:eNp90M9qwkAQBvBXGeYgCvoCKRSi8eCppQZ6yHqYZifJUDNrN7uUoL57E_9gL-1tGL758TFHLJ1lTLDau--yIR8gz4wCpMUbk-13sFg8nwzmnrSTIE4h91LX7NnCRw-v7Cvn223Jyo_MdGbwBMtio7vRWt6QyVd04ekXJXpdAam0dFlVotI1bEdgVbyThAuxuhGb7nGe7ofObKczmEzg0gDWGnx_cKLhDnXgo6poPYJZ8RKvXvZXJRfDv51SnGPLviWxw9eOo2UwNNyywWQYLflPg0bPQy4eLAVeWwnOY1LRvuM5Ugxu22uJSfCR76FMqPbU3lLnH0R1jUI)
```mermaid
flowchart TD
  A[Ready] -->|"Transition Triggered by PerformSceneTransition()"| B[In]
  B -->|"&quot;Transition in&quot; animation finished"| C[Wait]
  C -->|"IsTransitionAllowed() && Scene Entrypoint finishes running"| D[Out]
  D -->|"&quot;Transition out&quot; animation finished"| A
```

The transition effect **must** be able to handle those states correctly.  
For example, you could have an Animator with the four states above as its Animator state.

## Interface `ITransitionBackgroundController`

Your transition effect must have a script that implements this interface (and extends `MonoBehaviour.`)

For an example implementation, check out `Assets/Plugins/UniSwitcher/Sample/TransitionBackgroundController.cs`.

### `DetectMainCamera()`

#### When is it called?
When a new Scene is loaded (non-additively.)

#### What should I do here?
If your Canvas on your transition effect GameObject is using `Screen space - Camera` mode, you need to poll the current `Camera.main` and 
update the canvas camera to that one.  
Otherwise, you can leave this method as a no-op.

```csharp
// Your IDE may warn that this is expensive - you may safely suppress the warning because it's only called once per scene change.
var mainCamera = Camera.main;
if (mainCamera != null)
{
    mainCanvas.worldCamera = mainCamera;
    return;
}
Debug.LogWarning("No main camera found for transition object. It might work weirdly");
```

### `TriggerTransitionIn<T>(Switcher.SceneTransitionConfiguration<T> config)`

#### When is it called?
When the Transition In is needed. 

#### What should I do here?
Put the Transition into the "In" state by, e.g., calling SetTrigger on the Animator.

### `TriggerTransitionOut<T>(Switcher.SceneTransitionConfiguration<T> config)`

#### When is it called?
When the Transition Out is needed.

#### What should I do here?
Put the Transition into the "Out" state.

### `IsTransitionAllowed()`

#### When is it called?
* When the `Switcher` tries to start a scene change.
* When the `Switcher` tries to load the next scene.

#### What should I do here?
This one is super important! This method tells UniSwitcher if it is okay to trigger the following transition effects.  
Usually, it is enough that you check if the transition state is `Ready` or `Wait.`

```csharp
return GetTransitionState() == TransitionState.Ready || GetTransitionState() == TransitionState.Wait;
```

### `GetTransitionState()`

#### When is it called?
* Used for `IsTransitionAllowed().`

#### What should I do here?
Report the current transition state as `TransitionState` enum. 
This probably requires polling your Animator, such as:

```csharp
var stateHash = transitionAnimator.GetCurrentAnimatorStateInfo(0).fullPathHash;
if (stateHash == Animator.StringToHash("Base Layer.TransitionIn")) {
    return TransitionState.In;
} else if ( // and so on
```

> [TIP]  
> `StringToHash` can be allocation intensive.  
> Cache the hash value as a property to avoid large GC.

### `ForceTransitionWait()`

#### When is it called?
Called for a rare case where you want to force the transition state to the `Wait` state.  

> **[TIP]**  
> You could create a transition in your Animator to handle this case,  
> but this is only called when `Switcher.ForceTransitionWait`.  
> If you are not using that, you can implement this method as a no-op.
