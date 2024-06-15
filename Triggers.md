Triggers are areas that run code when Jenna walks inside them.

Here's example code to create a trigger:
```cs
var triggerGameObject = new GameObject();
triggerGameObject.transform.position = new Vector3(4f, 0f, 0f);

var triggerBox = triggerGameObject.AddComponent<BoxCollider>();
triggerBox.isTrigger = true;
triggerBox.size = new Vector3(2f, 2f);

var trigger = triggerGameObject.AddComponent<Trigger>();
trigger.OnlyTriggerPlayer = true;
trigger.MustBeEntirelyInside = false;
trigger.OnEnter.AddListener(x =>
{
    Debug.Log("Jenna has stepped inside");
});
```