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

You can then create a Dialogue. Dialogues are Scriptable Objects, which need to be created using `ScriptableObject.CreateInstance`. Now, you can add lines to this dialogue and lastly play it.

```csharp
var dialogue = ScriptableObject.CreateInstance<Dialogue>();
dialogue.Lines.Add(line);

DialogueManager.StartDialogue(dialogue);
```



To make a character like Jenna show up in the dialogue, you need to give the line a Character Reference.
```csharp
var character = Character.Get("Jenna");
var expression = character.GetPresetExpressionID(PresetExpression.Idle);

var newLine = new DialogueLine()
{
    LineID = "line_1",
    Text = "Hey I'm Jenna!",
    Character = character,
    BrowExpression = expression,
    EyeExpression = expression,
    MouthExpression = expression
    NextID = "",
};
```