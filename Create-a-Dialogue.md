Dialogues in Third Crisis are basically a List of Dialogue Lines.

To create a Dialogue, you have to create at least one line first:

```csharp
var line = new DialogueLine()
{
    LineID = "line_0",
    Text = "Hey I'm a modded Dialogue!",
    Speaker = "Test Speaker",
    TextColor = Color.white,
    NextID = "" //Add the LineID of another line here to have lines play in order
};
```

You can then create a Dialogue. Dialogues are Scriptable Objects, which need to be created using `ScriptableObject.CreateInstance`.

```csharp
var dialogue = ScriptableObject.CreateInstance<Dialogue>();
```

Now, you can add lines to this dialogue

```csharp
dialogue.Lines.Add(line);
```

Lastly, to play the dialogue:
```csharp
DialogueManager.StartDialogue(dialogue);
```