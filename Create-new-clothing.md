Clothing items are called Apparel in Third Crisis. To create a new item, You need to create a new instance of ModEquipment and then call it's Initialize method:

```csharp
// Ensure this initialize call is happening during your OnModLoaded Method, to ensure save/load works.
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


Here is a template file for creating outfits for Jenna [Jenna_Outfit_Template.psd](https://github.com/AnduoGames/ThirdCrisisModding/blob/main/Jenna_Outfit_Template.psd)

The preview image should be a small image of the item on transparent background as png, here is an example:
![PurpleCollarPreview](https://github.com/AnduoGames/ThirdCrisisModding/assets/63800758/84173d6f-dbbc-4873-be4f-de6d93cdbadb)

The actual Image that will be shown on Jenna needs to be in a 1:1 aspect ratio, we use 4000x4000 pixels. It should be only the item on transparent background as png. For an example, refer to the psd linked above.


Result:
![image](https://github.com/AnduoGames/ThirdCrisisModding/assets/63800758/0f6a3685-1de8-4d70-b32c-e30fefaa4f60)
