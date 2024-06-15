Clothing items are called Equipment in Third Crisis. To create a new item, You need to create a new instance of ModEquipment and then call it's Initialize method:

```csharp
new ModEquipment()
{
    Name = "Modded Purple Collar",
    Slots = new List<string>()
    {
        EquipmentSlot.Choker.ToString()
    },
    PreviewImage = "Equipment\\PurpleCollarPreview.png",
    Sprites = new List<ModEquipmentSprite>()
    {
        new ModEquipmentSprite()
        {
            Name = "Shirt",
            Image = "Equipment\\PurpleCollar.png",
            Color = "#FFFFFFFF",
            SortingLayer = ApparelLayer.Outfit.ToString(),
            SortingOrder = 0
        }
    }
}.Initialize(manifest.SpriteResolver);

// Create an instance of that new item and cast it to an Apparel (Apparel are wearable items)
var item = Item.Create<Apparel>("Modded Purple Collar");

// Give the new item to Jenna, Autoequip it and play a dialogue announcing she received it.
GiveItems.GiveToCharacter(Character.Get("Jenna"), true, true, item);
```