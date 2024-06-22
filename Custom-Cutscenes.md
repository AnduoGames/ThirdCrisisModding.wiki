<h1>Prerequisites</h1>
In order to access Timeline namespaces, you need to add 3 dll's to your mod project's references:

* UnityEngine.AnimationModule.dll
* UnityEngine.DirectorModule.dll
* Unity.Timeline.dll

<h1>Creating a Cutscene</h1>

Cutscenes in Third Crisis use Unity's Timeline feature. To create a modded Cutscene, you have to create such a Timeline and all the required data for it like Tracks and Clips. 

This is what the Timeline window looks like in the Unity Editor:
<img width="762" alt="Unity_iTZcZnM7K9" src="https://github.com/AnduoGames/ThirdCrisisModding/assets/63800758/41fe3e9d-40c6-4c88-9d8e-f11cce6a806a">

Since we do not have access to the Unity Editor in the modding environment, we need to add Timelines via code. Below is an example for a cutscene that will move Jenna up and down.
```csharp
private void CreateCutscene()
{
    // director handles play / stop / pause
    var director = new GameObject().AddComponent<PlayableDirector>();
    director.playOnAwake = false;

    // timeline holds all tracks
    var timeline = ScriptableObject.CreateInstance<TimelineAsset>();
    director.playableAsset = timeline;

    // tracks hold clips. Clips are what actually do things in cutscenes.
    var jennaTrack = timeline.CreateTrack<AnimationTrack>("Jenna");
    // move Jenna in clips
    jennaTrack.CreateClip(AddMovement(new Vector2(0f, 0f), new Vector2(5f, 9f), 8f));
    jennaTrack.CreateClip(AddMovement(new Vector2(5f, 9f), new Vector2(2f, 0f), 5f));
    var jenna = Entity.GetPlayer<PlayerController>().GetComponent<Animator>();
    director.SetGenericBinding(jennaTrack, jenna);

    // The InitCutscene Clip creates the black bars and disables player input.
    var initTrack = timeline.CreateTrack<PlayableTrack>("Init");
    initTrack.CreateClip<InitCutscene>();
    director.SetGenericBinding(initTrack, director.gameObject);

    director.Play();
}

// Just a helper method to create a movement AnimationClip
private AnimationClip AddMovement(Vector2 start, Vector2 end, float duration)
{
    var clip = new AnimationClip();
    var curveX = AnimationCurve.Linear(0f, start.x, duration, end.x);
    clip.SetCurve("", typeof(Transform), "localPosition.x", curveX);
    var curveY = AnimationCurve.Linear(0f, start.y, duration, end.y);
    clip.SetCurve("", typeof(Transform), "localPosition.y", curveY);
    return clip;
}
```


<h1>Play Dialogue in Cutscene</h1>

Cutscenes can also play Dialogues and wait for their completion:
```csharp
// Create a playableTrack to hold the clips
var dialogueTrack = timeline.CreateTrack<PlayableTrack>("Dialogue");
// This clip starts the Dialogue
var playDialogue = dialogueTrack.CreateClip<PlayDialogue>();
playDialogue.start = 5f;
playDialogue.duration = 0.5f;
((PlayDialogue)playDialogue.asset).Dialogue = GenerateDialogue();

// This clip pauses the Director until the Dialogue is completed.
var waitForDialogue = dialogueTrack.CreateClip<WaitForEndOfDialogue>();
waitForDialogue.start = 6f;
waitForDialogue.duration = 0.5f;
```


<h1>Camera Movement</h1>

```csharp
var cameraTrack = timeline.CreateTrack<AnimationTrack>("Camera");
var cameraClip = new AnimationClip();

// Set the FollowUnit script to disabled. This unlocks the Camera from Jenna
var disabledFollow = new AnimationCurve(new Keyframe[] { new Keyframe(0f, 0f) });
cameraClip.SetCurve("", typeof(FollowUnit), "m_Enabled", disabledFollow);

// Move the Camera
var xCurve = AnimationCurve.EaseInOut(0f, 0f, 5f, 4f);
cameraClip.SetCurve("", typeof(Transform), "localPosition.x", xCurve);
var yCurve = AnimationCurve.EaseInOut(0f, 0f, 4f, 5f);
cameraClip.SetCurve("", typeof(Transform), "localPosition.y", yCurve);

// Zoom the Camera
var zoomCurve = AnimationCurve.EaseInOut(0f, 5.5f, 8f, 3f);
cameraClip.SetCurve("Main Camera", typeof(Camera), "orthographic size", zoomCurve);

cameraTrack.CreateClip(cameraClip);
director.SetGenericBinding(cameraTrack, FollowUnit.Instance.gameObject);

// Once the cutscene is done, make the camera follow Jenna again
director.stopped += x => FollowUnit.Instance.enabled = true;
```