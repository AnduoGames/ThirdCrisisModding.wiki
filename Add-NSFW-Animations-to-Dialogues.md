# How to add a sex scene to a dialogue

Each line of the dialogue that should display the sex scene, needs to have the AnimationResource property set to the Resource of the sex scene you want to display.

```csharp
AnimationResource = "animations/PSB ScientistThreesome"
```

This is enough to make the sex scene appear in the dialogue. To control the animations happening in the sex scene, you need to set the AnimationSettings property. This is a string that is filled with a json of the properties you want to be active in this line.

This will require you to add two more dll references to your mod project: 
- Newtonsoft.Json.dll
- UnityEngine.AnimationModule.dll

```csharp
AnimationSettings = JsonConvert.SerializeObject(new DialogueAnimationSettingsSaver()
{
    Properties = {
        new DialogueAnimationProperty()
        {
            Name = "Level",
            IntValue = 0, 
            Active = true,
            type = AnimatorControllerParameterType.Int
        },
        new DialogueAnimationProperty() {
            Name = "Cum on Face",
            BoolValue = false,
            Active = true,
            type = AnimatorControllerParameterType.Bool
        }
    }
}   
```

Here is a full example of how to show a sex scene in a dialogue:

```csharp
var character = Character.Get("Jenna");
var expression = character.GetPresetExpressionID(PresetExpression.Idle);

var newLine = new DialogueLine()
{
    LineID = "line_0",
    Text = "That's pretty lewd.",
    Character = character,
    TextColor = Color.white,
    NextID = "",
    DisplaySpriteInTextbox = true,
    BrowExpression = expression,
    EyeExpression = expression,
    MouthExpression = expression,
    AnimationResource = "animations/PSB ScientistThreesome",
    AnimationSettings = JsonConvert.SerializeObject(new DialogueAnimationSettingsSaver()
    {
        Properties = {
            new DialogueAnimationProperty()
            {
                Name = "Level",
                IntValue = 0, 
                Active = true,
                type = AnimatorControllerParameterType.Int
            },
            new DialogueAnimationProperty() {
                Name = "Cum on Face",
                BoolValue = false,
                Active = true,
                type = AnimatorControllerParameterType.Bool
            }
        }
    }
    )
};


var generatedDialogue = ScriptableObject.CreateInstance<Dialogue>();
generatedDialogue.Lines.Add(newLine);

DialogueManager.StartDialogue(generatedDialogue);
```

To preview what an animation will look like with a specific set of parameters, you can use the advanced settings in the in-game animation gallery.

<img src="https://github.com/user-attachments/assets/5c98d93b-3a85-4391-9dd5-245c783fc7b0" alt="Description" width="400">

# All Available Sex Scenes
## Amy Punishment
Name|Resource
---|---
Amy Punishment|animations/PSB ScientistThreesome

Parameter Name|Type
---|---
Level|Int
Cum on Face|Bool


## April X Drone
Name|Resource
---|---
April X Drone|Animations/Spine GameObject (AITentacles)

Parameter Name|Type
---|---
Insert|Bool
Level|Float
Cum|Bool


## ArnoldSophie Holding Up
Name|Resource
---|---
ArnoldSophie Holding Up|animations/ArnoldSophie Holding Up

Parameter Name|Type
---|---
Level|Int


## Badgeless Bar Man
Name|Resource
---|---
Badgeless Bar Man|animations/standard_jennaxdude (1)

Parameter Name|Type
---|---
ManBreathingSpeed|Float
JennaBreathingSpeed|Float
FuckingSpeed|Float


## Badgeless encounter
Name|Resource
---|---
Badgeless encounter|animations/random_sex2022-1-18

Parameter Name|Type
---|---
FuckingSpeed|Int
JennaBreathingSpeed|Float
JennaClimax|Bool


## Badgeless Guard 1
Name|Resource
---|---
Badgeless Guard 1|animations/Spine GameObject (Guard_x_Jenna_Random)

Parameter Name|Type
---|---
Start|Bool
Grind Level|Float
Cum|Bool
Insert|Bool
Fuck Level|Float


## Badgeless Guard 2
Name|Resource
---|---
Badgeless Guard 2|animations/Spine GameObject (jenna_stuck_in_a_wall)

Parameter Name|Type
---|---
Insert|Bool
Level|Float
Cum|Bool


## Badgeless Guard 1
Name|Resource
---|---
Badgeless Guard 1|animations/JennaDiscoOutfit

Parameter Name|Type
---|---
Insert|Bool
Cum|Bool
Level|Int


## Badgeless encounter
Name|Resource
---|---
Badgeless encounter|animations/Random_Sex_Jenna_12-2-2021

Parameter Name|Type
---|---
FuckingSpeed|Int
JennaBreathingSpeed|Float


## Bar Ending - Anal Sex
Name|Resource
---|---
Bar Ending - Anal Sex|animations/jenna bar ending cg 1

Parameter Name|Type
---|---
Jenna Horizontal Rotation|Float
Fucking Level|Int
Dick Rubbing Speed|Float
Dick Twitch|Trigger
Intro|Trigger
Heat|Float
IGNOREME_FuckingLevelChanged|Trigger
Cum|Trigger
Stop Hand Movement|Trigger


## Bar Ending - Ass Eating
Name|Resource
---|---
Bar Ending - Ass Eating|animations/bar bad end cg2

Parameter Name|Type
---|---
Ass Lick Depth|Float
Ass Licking Level|Int
Ass Lick Changed|Trigger
Tongue Move|Bool
ANIMLAYER$Ava$ Visible|Bool
Jenna move|Int
Push out Cum|Trigger
Remove Cum|Trigger
Hips Shake left right|Bool
Torso Shake left right|Bool


## Bar Ending - Cum Eating
Name|Resource
---|---
Bar Ending - Cum Eating|animations/bar bad end cg 3

Parameter Name|Type
---|---
Insert Tongue|Trigger
Pull Cum|Trigger
Swallow|Trigger


## Bar Ending - Ending
Name|Resource
---|---
Bar Ending - Ending|animations/bar ending ending

Parameter Name|Type
---|---
Cum|Trigger
IdleBreaker|Trigger
IdleBreaker Selector|Int
FaceDirection|Float
Futa|Bool
Show End|Trigger


## Bar Ending - Intro
Name|Resource
---|---
Bar Ending - Intro|animations/jenna bar intro

Parameter Name|Type
---|---
Horizontal Head Movement|Float
Dancing|Bool
Lick Lips|Trigger
Dancing Type Selector|Float
Intro|Trigger
Light|Int
Behind Lights|Int
Cock Throbing Random|Int
Hipsbounce|Trigger
Cock Throb|Trigger


## Bar Gangbang
Name|Resource
---|---
Bar Gangbang|animations/jenna bar cg 3

Parameter Name|Type
---|---
Fucking Enabled|Bool
Random Fucking |Int
IGNOREME_Fucking Speed|Float
Fucking Level|Int
Pulled Dick Above|Bool
Above Fucking Level|Int
CUMMM|Trigger
Heat|Float
ANIMLAYER$Blowjob Penis$ Visible|Bool
Blowjob Level|Int
Blowjob Cum|Trigger
IGNOREME_BlowjobLevelChanged|Trigger
Top Right Guy|Bool
Bottom Right Guy|Bool
Top Left Guy|Bool
Bottom Left Guy|Bool
ANIMLAYER$Top Left Man$ Visible|Bool
ANIMLAYER$Top Right Man$ Visible|Bool
ANIMLAYER$Bottom LeftMan$ Visible|Bool
ANIMLAYER$Bottom Right Man$ Visible|Bool
Blackout|Bool
Cum Covering Visible|Bool
ANIMLAYER$Fucking Man$ Visible|Bool


## Bar Table Sex
Name|Resource
---|---
Bar Table Sex|animations/jenna on bar table animation

Parameter Name|Type
---|---
Ahego Expression|Trigger
Enjoying Expression|Trigger
Default Expression|Trigger
Tempting Expression|Trigger
ANIMLAYER$Penis$ Visible|Bool
ANIMLAYER$Blush$ Visible|Bool
Stroking Hair|Bool
Insert Penis|Trigger
Vagina Sex Level|Int
Vaginal Sex Cum|Trigger
ANIMLAYER$Panties$ Visible|Bool
ANIMLAYER$Horse Dildo$ Visible|Bool
Insert Horse Dildo|Trigger
Insert Horse Dildo Fully|Trigger
Horse Dildo Pull Out|Trigger
ANIMLAYER$Left Leg Condome$ Visible|Bool
ANIMLAYER$Condoms On Table$ Visible|Bool
ANIMLAYER$XRay$ Visible|Bool
Groping Breast|Bool
ANIMLAYER$Lower Leg Condoms$ Visible|Bool
ANIMLAYER$Hair Stroking Hand$ Visible|Bool
ANIMLAYER$Hair Stroking Hand Outfit$ Visible|Bool
ANIMLAYER$Pussy Hand$ Visible|Bool
ANIMLAYER$Pussy Hand Outfit$ Visible|Bool
Fingering Level|Int
ANIMLAYER$Mouth$Default$ Visible|Bool
ANIMLAYER$Mouth$Open-Unhappy$ Visible|Bool
ANIMLAYER$Mouth$Open-Tongue$ Visible|Bool
Heavy Breathing|Bool


## Bar Tease
Name|Resource
---|---
Bar Tease|animations/bar_cg1

Parameter Name|Type
---|---
ANIMLAYER$Eyes$default|Bool
ANIMLAYER$Eyes$left|Bool
ANIMLAYER$Eyes$right|Bool
ANIMLAYER$Eyes$down|Bool
ANIMLAYER$Eyes$up|Bool
ANIMLAYER$Blush$ Visible|Bool
ANIMLAYER$Outfit$ Visible|Bool
ANIMLAYER$Nude$ Visible|Bool
ANIMLAYER$Eyebrows$up|Bool
ANIMLAYER$Eyebrows$down|Bool
ANIMLAYER$Eyebrows$default|Bool
ANIMLAYER$Pupils$default|Bool
ANIMLAYER$Pupils$medium|Bool
ANIMLAYER$Pupils$small|Bool
Hips Sway|Float
Dick Rubbing|Bool
RubLevel|Int
Wetness|Float
ANIMLAYER$Penis$ Visible|Bool
Cum Covering|Bool
Panties Alpha|Float
Rubbing Speed|Float
Rub Cum|Trigger


## Sideview Blowjob
Name|Resource
---|---
Sideview Blowjob|animations/jenna blowjob replacement

Parameter Name|Type
---|---
ANIMLAYER$SuckingLevel$__0,4$|Int
Cum|Trigger
Pull Out|Trigger
Post-pullout|Trigger
Swallow|Trigger
ANIMLAYER$Blush$ Visible|Bool
ANIMLAYER$LookDirection$Default|Bool
ANIMLAYER$LookDirection$Up|Bool
ANIMLAYER$LookDirection$Down|Bool
ANIMLAYER$LookDirection$Left|Bool
ANIMLAYER$LookDirection$Right|Bool
ANIMLAYER$LookDirection$Ahego|Bool
ANIMLAYER$EyeSize$Default|Bool
ANIMLAYER$EyeSize$Small|Bool
ANIMLAYER$Male$Guard$ Visible|Bool
ANIMLAYER$Male$Default$ Visible|Bool
ANIMLAYER$Outfit$Vibrosuit|Bool
ANIMLAYER$Outfit$Dancer|Bool
ANIMLAYER$Outfit$None|Bool
Idle|Bool
Wait for MouthWetness|Bool


## Blowjob
Name|Resource
---|---
Blowjob|animations/blowjob animation

Parameter Name|Type
---|---
Blowjob 2 Index Selector|Int
Expression Normal|Trigger
Expression Shocked|Trigger
Expression Annoyed|Trigger
Expression Enjoy|Trigger
Switch to Blowjob 3|Bool
Switch to Blowjob 4|Bool
Cum Inside|Trigger


## Boobjob
Name|Resource
---|---
Boobjob|animations/jennaboobjob

Parameter Name|Type
---|---
level|Int
Cum|Trigger
Start Masturbate|Trigger
Masturbate Level|Int


## Circlejerk
Name|Resource
---|---
Circlejerk|animations/cganimation_circlejerk

Parameter Name|Type
---|---
BR|Int
BR_Speed|Float
BR_Cum|Trigger
BL|Int
BL_Speed|Float
BL_Cum|Trigger
TL|Int
TL_Speed|Float
TL_Cum|Trigger
TR|Int
TR_Speed|Float
TR_Cum|Trigger
Jenna_Cum Visible|Bool
Jenna_HeadUp Visible|Bool
Jenna_HeadDown Visible|Bool
Jenna_HeadDown_tongueOut Visible|Bool
Jenna_HeadDown_AngryMouth Visible|Bool
Jenna_HeadDown_Blush Visible|Bool
Jenna_HeadDown_EyesClosed Visible|Bool
Jenna_HeadDown_EyesAhego Visible|Bool
Jenna_HeadDown_EyesMindless Visible|Bool
Jenna_HeadDown_EyesSlapped Visible|Bool
Jenna_HeadDown_EyeBrows Visible|Bool
Jenna_Puddle Visible|Bool
Jenna_HeadDown_Drool Visible|Bool
Leath_Slap|Trigger
Guys Visible|Bool
Leath Foot Visible|Bool
Leath Foot IsRubbing|Bool
Leath Visible|Bool
Jenna Wet Visible|Bool


## Cowgirl
Name|Resource
---|---
Cowgirl|animations/cowgirl animation

Parameter Name|Type
---|---
Jenna Angry Eyes Visible|Bool
Jenna Angry Eyesbrows Visible|Bool
Jenna Angry Mouth Visible|Bool
Jenna Idle Eyes Visible|Bool
Jenna Idle Eyesbrows Visible|Bool
Jenna Idle Mouth Visible|Bool
Jenna Enjoying Eyes Visible|Bool
Jenna Enjoying Eyebrows Visible|Bool
Jenna Enjoying Mouth Visible|Bool
Jenna Ahego Eyes Visible|Bool
Jenna Ahego Eyebrows Visible|Bool
Jenna Ahego Mouth Visible|Bool
Insert|Trigger
Grind|Trigger
Jenna Blush Visible|Bool
Fuckspeed|Float
Cum|Bool


## Cross
Name|Resource
---|---
Cross|animations/jenna cross cg

Parameter Name|Type
---|---
Rida Visible|Bool
Rida Start Fucking|Trigger
ANIMLAYER$$Rida Fucking Level$__0,2$|Int
Rida Cum|Trigger
ANIMLAYER$Floria Whip Visible$ Visible|Bool
Floria Slap|Trigger
ANIMLAYER$Jewel Whip Visible$ Visible|Bool
Jewel Slap|Trigger
ANIMLAYER$Throb Whip Visible$ Visible|Bool
Throb Slap|Trigger
ANIMLAYER$Sofie Whip Visible$ Visible|Bool
Sofie Zap|Trigger
Jewel Visible|Bool
Jenna Side Head|Bool
Jewel Knee Rub|Bool
Jewel Boob Grope|Bool
Jenna Cum|Trigger
Jewel Rub Speed|Float


## Deepthroat
Name|Resource
---|---
Deepthroat|animations/sdt automode

Parameter Name|Type
---|---
Automode_Enabled|Bool
Automode_Level|Int
Cum|Trigger
Move|Bool
Smelly Dick|Bool


## Doggy
Name|Resource
---|---
Doggy|animations/jennadoggysideview

Parameter Name|Type
---|---
Inserted|Bool
Anal|Bool
Fucking Level|Int
Eyes$Open$|Bool
Eyes$Mid$|Bool
Eyes$Low$|Bool
Mouth$Open$|Bool
Mouth$Closed$|Bool
Look$Normal$|Bool
Look$Up$|Bool
Look$Down$|Bool
Cum|Bool


## Dumbster Sex
Name|Resource
---|---
Dumbster Sex|animations/jennaholding

Parameter Name|Type
---|---
Inserted|Bool
Level|Int
Cum|Trigger


## Female Guard Licking
Name|Resource
---|---
Female Guard Licking|animations/female guard licking animation

Parameter Name|Type
---|---
ANIMLAYER$Fingering Hand$ Visible|Bool
ANIMLAYER$Guard$ Visible|Bool
ANIMLAYER$Blush$ Visible|Bool
ANIMLAYER$Mouth$Licking$ Visible|Bool
ANIMLAYER$Mouth$Idle$ Visible|Bool
Guard Idle|Bool
Jenna Idle|Bool
Fingering|Bool
ANIMLAYER$Fingering Level$__0,4$|Int
Licking|Bool
ANIMLAYER$Licking Level$__0,3$|Int
Cum|Bool
Drip Mouth to Boob|Trigger
Drip Pussy to Floor|Trigger
Drip Guard Pussy to Mouth|Trigger
Drip Jenna Pussy To Fingers|Trigger
ANIMLAYER$Moaning Level$__0,2$|Int


## Floria x Florian
Name|Resource
---|---
Floria x Florian|animations/Florian_x_Floria

Parameter Name|Type
---|---
Level|Int


## Floria X Man
Name|Resource
---|---
Floria X Man|animations/floria cg

Parameter Name|Type
---|---
Fucking|Bool
Fucking Speed|Float
Fucking Level|Int
Cum|Trigger
Lip Lick|Trigger
IGNOREME_Blend|Float


## Florian x Jenna
Name|Resource
---|---
Florian x Jenna|animations/Florian_x_Jenna

Parameter Name|Type
---|---
Level|Int


## Footjob
Name|Resource
---|---
Footjob|animations/jenna footjob

Parameter Name|Type
---|---
ANIMLAYER$EyeDirection$Default|Bool
ANIMLAYER$EyeDirection$Up|Bool
ANIMLAYER$EyeDirection$Down|Bool
ANIMLAYER$EyeDirection$Right|Bool
ANIMLAYER$EyeDirection$Left|Bool
ANIMLAYER$EyeDirection$DownRight|Bool
ANIMLAYER$Mouth$Default$ Visible|Bool
ANIMLAYER$Mouth$Open$ Visible|Bool
ANIMLAYER$Level$__0,7$|Int
ANIMLAYER$Level4Selector$__0,1$|Int
__IGNORE__LevelChanged|Trigger
Cum|Bool
ANIMLAYER$EyeSize$Small|Bool
ANIMLAYER$EyeSize$Default|Bool


## Free Shower
Name|Resource
---|---
Free Shower|animations/GenericCarceburg1

Parameter Name|Type
---|---
Wetness Visible|Bool
Fucking Level|Int
Breathing Speed|Float
Jenna Shake|Trigger
ANIMLAYER$Mouth$Angry$ Visible|Bool
ANIMLAYER$Mouth$Default$ Visible|Bool
ANIMLAYER$Mouth$New$ Visible|Bool
Start Animation|Bool
blub|Bool


## Frontal Grope
Name|Resource
---|---
Frontal Grope|animations/boob grab animation

Parameter Name|Type
---|---
Eyebrows Normal|Trigger
Eyebrows Surprised|Trigger
Eyebrows Angry|Trigger
Eyebrows Worried|Trigger
Eyebrows Very Worried|Trigger
Eyes Normal|Trigger
Eyes Angry|Trigger
Eyes Surprised|Trigger
Eyes Enjoying|Trigger
Eyes Ahaego|Trigger
Mouth Normal|Trigger
Mouth Angry|Trigger
Mouth Surprised|Trigger
Mouth Excited|Trigger
Mouth Ahaego|Trigger
Mouth Grin|Trigger
Add Right Hand|Trigger
Remove Right Hand|Trigger
Add Left Hand|Trigger
Remove Left Hand|Trigger
Breathing Speed|Float
Left Vibrator Vibrate|Bool
Left Vibrator Fade In|Trigger
Left Vibrator Fade Out|Trigger
Left Vibrator Level|Int
Right Vibrator Fade In|Trigger
Right Vibrator Fade Out|Trigger
Right Vibrator Vibrate|Bool
Right Vibrator Level|Int
Pussy Vibrator Fade In|Trigger
Pussy Vibrator Fade Out|Trigger
Pussy Vibrator Vibrate|Bool
Pussy Fingering Fade In|Trigger
Pussy Fingering Fade Out|Trigger
Pussy Fingering Active|Bool
Pussy Rub Penis Fade In|Trigger
Pussy Rub Penis Fade Out|Trigger
Blush|Bool
Wetness Min|Bool
Wetness Mid|Bool
Wetness Max|Bool
Sex Penis Fade In|Trigger
Sex Penis Fade Out|Trigger
Sex Penis Insert|Trigger
Sex Penis Fucking Level|Int
Sex Penis Fucking Speed|Float
Sex Penis Pull Out|Trigger
Sex Penis Cum|Trigger
Hip Hands Visible|Bool


## Carceburg Frontal Showoff
Name|Resource
---|---
Carceburg Frontal Showoff|animations/Jenna Frontal Showoff

Parameter Name|Type
---|---
ANIMLAYER$EyeDirection$Default$|Bool
ANIMLAYER$EyeDirection$Left$|Bool
ANIMLAYER$EyeDirection$Right$|Bool
ANIMLAYER$EyeDirection$Up$|Bool
ANIMLAYER$EyeDirection$Down$|Bool
ANIMLAYER$Breast Hand$ Visible|Bool
ANIMLAYER$Pussy Hand$ Visible|Bool
ANIMLAYER$Mouth$Unsure$ Visible|Bool
ANIMLAYER$Mouth$Ahego$ Visible|Bool
ANIMLAYER$Mouth$Smile$ Visible|Bool
ANIMLAYER$Mouth$Angry$ Visible|Bool
Fingering|Bool
Blend|Float
Lights|Bool
Heat|Float


## Jenna Legs Up
Name|Resource
---|---
Jenna Legs Up|animations/jenna legs up

Parameter Name|Type
---|---
ANIMLAYER$Eyes$Normal$ Visible|Bool
ANIMLAYER$Eyes$Ahego$ Visible|Bool
ANIMLAYER$Eyes$Worried$ Visible|Bool
ANIMLAYER$Eyes$Closed$ Visible|Bool
ANIMLAYER$Mouth$Normal$ Visible|Bool
ANIMLAYER$Mouth$Ahego$ Visible|Bool
ANIMLAYER$Mouth$Angry$ Visible|Bool
ANIMLAYER$Mouth$Enjoying$ Visible|Bool
ANIMLAYER$Eyebrows$Normal$ Visible|Bool
ANIMLAYER$Eyebrows$Enjoying$ Visible|Bool
ANIMLAYER$Eyebrows$Worried$ Visible|Bool
ANIMLAYER$Blush$ Visible|Bool
ANIMLAYER$Bukkake$ Visible|Bool
ANIMLAYER$Anal Cum$ Visible|Bool
ANIMLAYER$Vagina Cum$ Visible|Bool
ANIMLAYER$Spit$ Visible|Bool
ANIMLAYER$Vibrators$ Visible|Bool
Vibrators Vibrating|Bool
ANIMLAYER$Buttplug$ Visible|Bool
Insert Buttplug|Trigger
ANIMLAYER$Penis$ Visible|Bool
Penis Inserted|Bool
Penis Fucking Level|Int
ANIMLAYER$Groping Hand$ Visible|Bool
Eyebrows High|Bool
Eyes Small|Bool
Eyes Big|Bool
ANIMLAYER$Blowjob Penis$ Visible|Bool
ANIMLAYER$Blowjob Mouth$ Visible|Bool
Blowjob Penis Inserted|Bool
Blowjob Penis level|Int
ANIMLAYER$Fingering Hand$ Visible|Bool
Pussy Fingering Inserted|Bool
Pussy Fingering Level|Int
Anal Fingering Inserted|Bool
Anal Fingering Level|Int
ANIMLAYER$Right Breast Cum$ Visible|Bool
ANIMLAYER$Left Breast Cum$ Visible|Bool
ANIMLAYER$Left Breast Bodywriting$ Visible|Bool
ANIMLAYER$Right Leg Bodywriting$ Visible|Bool
ANIMLAYER$Right Leg Tally$ Visible|Bool
ANIMLAYER$Condoms in Ass$ Visible|Bool
ANIMLAYER$Tongue Cum$ Visible|Bool
ANIMLAYER$Cum Dump Bodywriting$ Visible|Bool
ANIMLAYER$Puddle$ Visible|Bool
ANIMLAYER$Wrappers$ Visible|Bool
ANIMLAYER$Mouth$None$ Visible|Bool


## Sex on Lap
Name|Resource
---|---
Sex on Lap|animations/jenna captain lap sex animation

Parameter Name|Type
---|---
ANIMLAYER$EyeDirection$Default|Bool
ANIMLAYER$EyeDirection$Up|Bool
ANIMLAYER$EyeDirection$Left|Bool
ANIMLAYER$EyeDirection$Right|Bool
ANIMLAYER$EyeDirection$Down|Bool
ANIMLAYER$Blush$ Visible|Bool
ANIMLAYER$Guard$ Visible|Bool
Eyes Small|Bool
Arm Movement|Bool
ANIMLAYER$Xray$ Visible|Bool
Insert|Trigger
Fucking Level|Int
Cum|Bool
ANIMLAYER$Mouth$Default$ Visible|Bool
ANIMLAYER$Mouth$Surprised$ Visible|Bool
ANIMLAYER$Mouth$TongueOut$ Visible|Bool


## Legs Up
Name|Resource
---|---
Legs Up|animations/jenna legs up

Parameter Name|Type
---|---
ANIMLAYER$Eyes$Normal$ Visible|Bool
ANIMLAYER$Eyes$Ahego$ Visible|Bool
ANIMLAYER$Eyes$Worried$ Visible|Bool
ANIMLAYER$Eyes$Closed$ Visible|Bool
ANIMLAYER$Mouth$Normal$ Visible|Bool
ANIMLAYER$Mouth$Ahego$ Visible|Bool
ANIMLAYER$Mouth$Angry$ Visible|Bool
ANIMLAYER$Mouth$Enjoying$ Visible|Bool
ANIMLAYER$Eyebrows$Normal$ Visible|Bool
ANIMLAYER$Eyebrows$Enjoying$ Visible|Bool
ANIMLAYER$Eyebrows$Worried$ Visible|Bool
ANIMLAYER$Blush$ Visible|Bool
ANIMLAYER$Bukkake$ Visible|Bool
ANIMLAYER$Anal Cum$ Visible|Bool
ANIMLAYER$Vagina Cum$ Visible|Bool
ANIMLAYER$Spit$ Visible|Bool
ANIMLAYER$Vibrators$ Visible|Bool
Vibrators Vibrating|Bool
ANIMLAYER$Buttplug$ Visible|Bool
Insert Buttplug|Trigger
ANIMLAYER$Penis$ Visible|Bool
Penis Inserted|Bool
Penis Fucking Level|Int
ANIMLAYER$Groping Hand$ Visible|Bool
Eyebrows High|Bool
Eyes Small|Bool
Eyes Big|Bool
ANIMLAYER$Blowjob Penis$ Visible|Bool
ANIMLAYER$Blowjob Mouth$ Visible|Bool
Blowjob Penis Inserted|Bool
Blowjob Penis level|Int
ANIMLAYER$Fingering Hand$ Visible|Bool
Pussy Fingering Inserted|Bool
Pussy Fingering Level|Int
Anal Fingering Inserted|Bool
Anal Fingering Level|Int
ANIMLAYER$Right Breast Cum$ Visible|Bool
ANIMLAYER$Left Breast Cum$ Visible|Bool
ANIMLAYER$Left Breast Bodywriting$ Visible|Bool
ANIMLAYER$Right Leg Bodywriting$ Visible|Bool
ANIMLAYER$Right Leg Tally$ Visible|Bool
ANIMLAYER$Condoms in Ass$ Visible|Bool
ANIMLAYER$Tongue Cum$ Visible|Bool
ANIMLAYER$Cum Dump Bodywriting$ Visible|Bool
ANIMLAYER$Puddle$ Visible|Bool
ANIMLAYER$Wrappers$ Visible|Bool
ANIMLAYER$Mouth$None$ Visible|Bool


## Jenna Streetwhore Multiview
Name|Resource
---|---
Jenna Streetwhore Multiview|animations/streetwhore on back multiview

Parameter Name|Type
---|---
ANIMLAYER$Head$default$ Visible|Bool
ANIMLAYER$Head$blowjob$ Visible|Bool
ANIMLAYER$eyes$normal$ Visible|Bool
ANIMLAYER$eyes$lostmind$ Visible|Bool
ANIMLAYER$eyes$None$ Visible|Bool
ANIMLAYER$dick$ Visible|Bool
ANIMLAYER$dick wetness$ Visible|Bool
ANIMLAYER$bottom$default$ Visible|Bool
ANIMLAYER$bottom$side$ Visible|Bool
ANIMLAYER$pussy$default$ Visible|Bool
ANIMLAYER$pussy$open$ Visible|Bool
ANIMLAYER$pussy dick$ Visible|Bool
ANIMLAYER$screen off top|Bool
ANIMLAYER$screen off bot|Bool
ANIMLAYER$foot$bare$ Visible|Bool
ANIMLAYER$clothes$on$ Visible|Bool
ANIMLAYER$Head&blush$ Visible|Bool
Eyes_default|Bool
Eyes_up|Bool
Eyes_down|Bool
Eyes_left|Bool
Eyes_right|Bool
Ahegao|Bool
Pupils_default|Bool
Pupils_small|Bool
Pupils_medium|Bool
Eyebrows_default|Bool
Eybrows_down|Bool
Eyebrows_up|Bool
ANIMLAYER$Fucking$__0,3$|Int
IGNOREME_FuckingLevelChanged|Trigger
FuckingCum|Trigger
ANIMLAYER$Blowjob$__0,3$|Int
ANIMLAYER$MainMouth$Open$ Visible|Bool
ANIMLAYER$MainMouth$Closed$ Visible|Bool
ANIMLAYER$MainMouth$TongueOut$ Visible|Bool
ANIMLAYER$MainMouth$None$ Visible|Bool
ANIMLAYER$HeadGrab$ Visible|Bool


## Jenna Sublevel 5 Loss
Name|Resource
---|---
Jenna Sublevel 5 Loss|animations/JennaCombatBadEnd

Parameter Name|Type
---|---
Level|Int
Left Cum|Bool
Right Cum|Bool


## Jenna X Arnold - Bench
Name|Resource
---|---
Jenna X Arnold - Bench|animations/jenna x arnold bowflex

Parameter Name|Type
---|---
ANIMLAYER$FuckingLevel$__0,5$|Int
IGNOREME_FuckingLevelChanged|Trigger
Arnold Cum|Trigger
JennaCumStrength|Float
JennaCumFrequency|Float
Play Jenna Cum Sound|Trigger
Breathing Sound|Bool


## Jenna X Arnold
Name|Resource
---|---
Jenna X Arnold|animations/jenna x arnold

Parameter Name|Type
---|---
ANIMLAYER$Level$__0,4$|Int
Speed|Float
__IGNORE__LevelChanged|Trigger
Cum|Trigger
ANIMLAYER$Blush$ Visible|Bool
ANIMLAYER$Blush 2$ Visible|Bool
ANIMLAYER$LookDirection$Default|Bool
ANIMLAYER$LookDirection$Up|Bool
ANIMLAYER$LookDirection$Down|Bool
ANIMLAYER$LookDirection$Left|Bool
ANIMLAYER$LookDirection$Right|Bool


## Jenna X Futa
Name|Resource
---|---
Jenna X Futa|animations/jenna gloryhole futa

Parameter Name|Type
---|---
ANIMLAYER$Futa$ Visible|Bool
Start Rubbing|Trigger
Insert|Trigger
Fuck|Bool
Fucking Level|Int
Cum|Trigger
ANIMLAYER$Mouth Gag$ Visible|Bool
ANIMLAYER$EyeDirection$Default|Bool
ANIMLAYER$EyeDirection$Up|Bool
ANIMLAYER$EyeDirection$Down|Bool
ANIMLAYER$EyeDirection$Right|Bool
Shocked Eyes|Bool
ANIMLAYER$Mouth$Open$ Visible|Bool
ANIMLAYER$Mouth$Closed$ Visible|Bool


## Jenna X Klaus 1
Name|Resource
---|---
Jenna X Klaus 1|animations/Jenna x Klaus Assgrope 2

Parameter Name|Type
---|---
Spread|Bool
Hands Visible|Bool
Random|Int
Random Float|Float
ANIMLAYER$Mouth$Default$ Visible|Bool
ANIMLAYER$Mouth$Gasp$ Visible|Bool
ANIMLAYER$Mouth$Lipbite$ Visible|Bool


## Jenna X Klaus 2
Name|Resource
---|---
Jenna X Klaus 2|animations/Jenna X Klaus Lap Grinding

Parameter Name|Type
---|---
Movement Level|Int
ANIMLAYER$Penis$ Visible|Bool
Grinding|Bool
Grinding Level|Int
Grinding Blend|Float
Grinding Speed|Float


## Jenna X Klaus 3
Name|Resource
---|---
Jenna X Klaus 3|animations/Jenna x Klaus Assgrope

Parameter Name|Type
---|---
ANIMLAYER$EyePosition$Default|Bool
ANIMLAYER$EyePosition$Up|Bool
ANIMLAYER$EyePosition$Down|Bool
ANIMLAYER$EyePosition$Left|Bool
ANIMLAYER$EyePosition$Right|Bool
Grope|Bool
ANIMLAYER$Grope Hands$ Visible|Bool
ANIMLAYER$Mouth$Angry$ Visible|Bool
ANIMLAYER$Mouth$Lipbite$ Visible|Bool
ANIMLAYER$Mouth$Unsure1$ Visible|Bool
ANIMLAYER$Mouth$Unsure2$ Visible|Bool
ANIMLAYER$Mouth$UnsureLipbite$ Visible|Bool
ANIMLAYER$Mouth$Happy$ Visible|Bool
Slap|Trigger


## Jenna x Mina Win Wrestling
Name|Resource
---|---
Jenna x Mina Win Wrestling|animations/Wrestling_Mina_-winner_Jenna

Parameter Name|Type
---|---
Level|Int
Cum|Bool


## Jenna x Rida Wrestling Lose
Name|Resource
---|---
Jenna x Rida Wrestling Lose|animations/PSB_Wrestling_RidaJenna02

Parameter Name|Type
---|---
Fucking Level|Int
Cum|Bool


## Jenna x Rida Wrestling Win
Name|Resource
---|---
Jenna x Rida Wrestling Win|animations/PSB_Wrestling_RidaJenna03

Parameter Name|Type
---|---
Phase|Int


## Jenna X Sofie
Name|Resource
---|---
Jenna X Sofie|animations/jenna x sofie

Parameter Name|Type
---|---
Rub Level|Int
Ass Lick Level|Int
Cum|Trigger
Rub Speed|Float
Lick Speed|Float


## Jenna X Wildfire
Name|Resource
---|---
Jenna X Wildfire|animations/wildfire x jenna

Parameter Name|Type
---|---
ANIMLAYER$Jenna$Nude$ Visible|Bool
ANIMLAYER$Jenna$Armor$ Visible|Bool
ANIMLAYER$SexLevel$__0,3$|Int
Speed|Float
Cum|Bool
ANIMLAYER$EyeDirection$Normal|Bool
ANIMLAYER$EyeDirection$Up|Bool
ANIMLAYER$EyeDirection$Down|Bool
Lightning Visible|Bool


## Jewel Mindcontrol
Name|Resource
---|---
Jewel Mindcontrol|Animations/Spine GameObject (jewel_on_tentacles_bed)

Parameter Name|Type
---|---
Insert|Bool
Level|Float
Cum|Bool


## Jewel x Rida Strapon
Name|Resource
---|---
Jewel x Rida Strapon|animations/Rida X Jewel

Parameter Name|Type
---|---
Jewel Head Vertical|Float
Rida Head Horizontal|Float
Fucking|Bool
Change Stance|Trigger
Fucking Speed|Float
Stance Fucking 2|Trigger
Cum|Trigger


## Karen in Fog
Name|Resource
---|---
Karen in Fog|animations/PSB JennaHornyGas

Parameter Name|Type
---|---
Level|Int
Karen Look Down|Bool
Cum|Trigger
Stop Fingering|Bool
Karen Disappear|Bool
Heat|Float


## Grinding on Lap
Name|Resource
---|---
Grinding on Lap|animations/jenna grinding on lap

Parameter Name|Type
---|---
Random Selector|Int
ANIMLAYER$Blush$ Visible|Bool
ANIMLAYER$LookDirection$Default|Bool
ANIMLAYER$LookDirection$Left|Bool
ANIMLAYER$LookDirection$Right|Bool
ANIMLAYER$LookDirection$Up|Bool
ANIMLAYER$LookDirection$Down|Bool
Breathing|Bool
Rubbing|Bool
Rubbing Speed|Float
ANIMLAYER$Male Clothes$ Visible|Bool
ANIMLAYER$Male Clothes Penis$ Visible|Bool
ANIMLAYER$Male Clothes Unzipped Penis$ Visible|Bool
ANIMLAYER$Penis$ Visible|Bool
Penis Initially Small|Bool
ANIMLAYER$Eyesize$Small|Bool
ANIMLAYER$Eyesize$Default|Bool


## Leila - Dildo Fucked
Name|Resource
---|---
Leila - Dildo Fucked|animations/Jenna X Leila - Dildo Fucking

Parameter Name|Type
---|---
State|Int


## Leila - Publicly Fucked
Name|Resource
---|---
Leila - Publicly Fucked|animations/Leila Sex CG

Parameter Name|Type
---|---
Button Press|Trigger
Jenna Laugh|Trigger
Insert|Trigger
ANIMLAYER$Eyes$Default$ Visible|Bool
ANIMLAYER$Eyes$Small$ Visible|Bool
ANIMLAYER$Eyebrows$Default$ Visible|Bool
ANIMLAYER$Eyebrows$High$ Visible|Bool
ANIMLAYER$Mouth$Default$ Visible|Bool
ANIMLAYER$Mouth$Angry$ Visible|Bool
ANIMLAYER$Mouth$Open$ Visible|Bool
Fucking Level|Int
Fucking Blend X|Float
Fucking Blend Y|Float
Vibrate|Bool
Overall Speed|Float
Cum|Trigger
Heat|Float
Leila Surprised|Trigger


## Leila Spreading
Name|Resource
---|---
Leila Spreading|animations/leila spreading

Parameter Name|Type
---|---
Plug Level|Int
Plug Inserted|Bool
Fucking Level|Int
Spit|Trigger
Man Visible|Bool
Plug Visible|Bool
Reset|Trigger
Hide Hand|Bool
ANIMLAYER$Back Shoe$ Visible|Bool
ANIMLAYER$Plug Shoe$ Visible|Bool
ANIMLAYER$Head Shoe$ Visible|Bool


## Leila Kneeling
Name|Resource
---|---
Leila Kneeling|animations/leila kneeling animation

Parameter Name|Type
---|---
Left Breast X|Float
Left Breast Y|Float
Right Breast X|Float
Right Breast Y|Float
ANIMLAYER$Blush$ Visible|Bool
ANIMLAYER$Brows$Angry|Bool
ANIMLAYER$Brows$Reluctant |Bool
ANIMLAYER$Brows$Horny|Bool
ANIMLAYER$Eyes$Angry|Bool
ANIMLAYER$Eyes$Horny|Bool
ANIMLAYER$Mouth$Angry|Bool
ANIMLAYER$Mouth$Horny|Bool
ANIMLAYER$Mouth$Reluctant|Bool
BreathSpeed|Float
ANIMLAYER$Nipple Pinching Female$ Visible|Bool
ANIMLAYER$Breast Squeeze Female$ Visible|Bool
ANIMLAYER$Right Breast$ Interactable|Bool
ANIMLAYER$Left Breast$ Interactable|Bool
ShowTooltip|Bool
ANIMLAYER$Male Groping Left Shoulder$ Visible|Bool
ANIMLAYER$Male Groping Left Hip$ Visible|Bool
ANIMLAYER$Male Groping Right Shoulder$ Visible|Bool
Left Male Shoulder Groping|Bool
Right Male Shoulder Grope|Bool
Left Male Hip Grope|Bool
ANIMLAYER$Male Groping Boob Left$ Visible|Bool
ANIMLAYER$Male Groping Boob Right$ Visible|Bool
ANIMLAYER$Male Left Hand On Head$ Visible|Bool
ANIMLAYER$Male Right Hand On Shoulder$ Visible|Bool
ANIMLAYER$Tongue$ Visible|Bool
Licking|Bool
Head Move|Trigger
Lower Body Move|Trigger
ANIMLAYER$Pussy Fondle$ Visible|Bool
PussyFondlingSpeed|Float
Fondle Pussy|Bool
OverrideBreathSpeed|Bool
BreathSpeedOverrideValue|Float


## Streetwhore Machine 1
Name|Resource
---|---
Streetwhore Machine 1|animations/streetwhore machine

Parameter Name|Type
---|---
Nipple Arm Away|Bool
Pussy Arm Away|Bool
Vibrate|Bool
Pull Nipples|Bool
Fucking Level|Int
Move Nipple Vibrators|Bool
Move Pussy Vibrator|Bool
ANIMLAYER$Eyes$Default|Bool
ANIMLAYER$Eyes$Up|Bool
ANIMLAYER$Eyes$Left|Bool
ANIMLAYER$Eyes$Right|Bool
ANIMLAYER$Eyes$Ahego|Bool
Heat|Float
ANIMLAYER$Futa$ Visible|Bool
ANIMLAYER$Blush$ Visible|Bool
ANIMLAYER$Mouth$Open$ Visible|Bool
ANIMLAYER$Mouth$TongueOut$ Visible|Bool
ANIMLAYER$Mouth$Default$ Visible|Bool
Cum|Trigger
__IGNOREME_FuckingLevelChanged|Trigger


## Streetwhore Machine 2
Name|Resource
---|---
Streetwhore Machine 2|animations/jenna streetwhore machine 2

Parameter Name|Type
---|---
Cable Pull|Float
Press Button|Trigger
Machine Test|Trigger
Machine Anal|Trigger
Jenna Move|Trigger
Jenna Move 2|Trigger
Jenna Move 3|Trigger
LoopSpeed|Float
Jenna Cum|Trigger
Liedryn Move|Trigger
Liedryn Move 2|Trigger
Liedryn Move 3|Trigger
Heat|Float
Fade To Black|Bool


## Streetwhore Machine 3
Name|Resource
---|---
Streetwhore Machine 3|animations/Streetwhore Machine 3

Parameter Name|Type
---|---
Fucking Level|Int
Insert|Trigger
Start|Bool
Cum|Trigger
Heat|Float
Black Overlay|Bool
Cum Covered|Bool


## Missionary
Name|Resource
---|---
Missionary|animations/jennamissionary

Parameter Name|Type
---|---
level|Int
Level_3_Random|Int
Cum|Trigger


## Peitho Blowjob
Name|Resource
---|---
Peitho Blowjob|animations/Peitho Blowjob

Parameter Name|Type
---|---
Level|Int
Masturbate Speed|Float
Cum|Trigger
Jenna Cum|Trigger


## Legs Up - Peitho
Name|Resource
---|---
Legs Up - Peitho|animations/townhall 4

Parameter Name|Type
---|---
Jenna Peitho Outfit Visible|Bool
ANIMLAYER$Mouth$P Normal Visible|Bool
ANIMLAYER$Mouth$P Angry Visible|Bool
ANIMLAYER$Mouth$P TongueOut Visible|Bool
ANIMLAYER$Mouth$P Annoyed Visible|Bool
ANIMLAYER$Mouth$Sucking Visible|Bool
Bukkake Visible|Bool
Anal Cum Visible|Bool
Blush Visible|Bool
ANIMLAYER$Eyebrows$1 Visible|Bool
ANIMLAYER$Eyebrows$2 Visible|Bool
ANIMLAYER$Eyebrows$3 Visible|Bool
ANIMLAYER$Eyes$1 Visible|Bool
ANIMLAYER$Eyes$2 Visible|Bool
ANIMLAYER$Eyes$3 Visible|Bool
ANIMLAYER$Eyes$4 Visible|Bool
Eye Shadow Visible|Bool
Face Marking Visible|Bool
Fat Belly Visible|Bool
Fat Belly Writing Visible|Bool
Normal Head Visible|Bool
Normal Breasts Visible|Bool
Normal Breasts Piercings Black Visible|Bool
Normal Breasts Piercings Silver Visible|Bool
Spit Visible|Bool
Normal Torso Visible|Bool
Torso Writing Visible|Bool
Left Leg Writing Visible|Bool
Right Leg Writing Visible|Bool
Breath Speed|Float
Normal Hair Visible|Bool
Dildo Speed|Float
Tentacle Dildo|Bool
Tentacle Level|Int
Horse Dildo|Bool
Horse Level|Int
Monster Dildo|Bool
Monster Level|Int
Buttplug In|Bool
Pussy Hand|Bool
Pussy Hand Speed|Float


## Tripple Dildo - Peitho
Name|Resource
---|---
Tripple Dildo - Peitho|animations/Jenna Peitho Cum Machine

Parameter Name|Type
---|---
Arm Pull|Trigger
Leg Pull|Trigger
Front Dildo Level|Int
Middle Dildo Level|Int
Insert|Trigger
Double Level|Int
CumFillLevel|Int
Camera to Pussy|Bool


## Leila Sex - Peitho
Name|Resource
---|---
Leila Sex - Peitho|animations/Leila Sex CG

Parameter Name|Type
---|---
Button Press|Trigger
Jenna Laugh|Trigger
Insert|Trigger
ANIMLAYER$Eyes$Default$ Visible|Bool
ANIMLAYER$Eyes$Small$ Visible|Bool
ANIMLAYER$Eyebrows$Default$ Visible|Bool
ANIMLAYER$Eyebrows$High$ Visible|Bool
ANIMLAYER$Mouth$Default$ Visible|Bool
ANIMLAYER$Mouth$Angry$ Visible|Bool
ANIMLAYER$Mouth$Open$ Visible|Bool
Fucking Level|Int
Fucking Blend X|Float
Fucking Blend Y|Float
Vibrate|Bool
Overall Speed|Float
Cum|Trigger
Heat|Float
Leila Surprised|Trigger


## Porn - Bondage Bunny
Name|Resource
---|---
Porn - Bondage Bunny|animations/jenna cage cg

Parameter Name|Type
---|---
ANIMLAYER$Penis$ Visible|Bool
Hand Come In|Trigger
Animation|Int
Expression Default|Bool
Expression Ahego|Bool
Expression Down|Bool
Hand Random|Int


## Porn - Braid
Name|Resource
---|---
Porn - Braid|animations/PornActress Braid CG

Parameter Name|Type
---|---
Level|Int
Tears|Bool
Mouth Wetness|Bool
MascaraFlow|Bool
Sweating|Bool


## Porn - Sailor
Name|Resource
---|---
Porn - Sailor|animations/Jenna Sailor

Parameter Name|Type
---|---
Look Up|Bool
Stroking Level|Int
Stroking Level Changed|Trigger
Look at Camera|Bool
Cum|Trigger


## Porn - Ending Sex
Name|Resource
---|---
Porn - Ending Sex|animations/PSB JennaEvelyn3

Parameter Name|Type
---|---
Level|Int
Blend|Float
Cum|Bool


## Porn - Kissing
Name|Resource
---|---
Porn - Kissing|animations/PSB JennaEvelyn_OnlyCharacters

Parameter Name|Type
---|---
Kiss|Bool
Show End|Bool
Camera Move|Bool


## Porn - Jenna X Evelyn
Name|Resource
---|---
Porn - Jenna X Evelyn|animations/Jenna X Evelyn

Parameter Name|Type
---|---
Licking Level|Int
Jenna Pose|Trigger
Random Jenna Pose|Int
Random Evelyn Pose|Int
Eating out speed|Float
Heat|Float
Cum|Bool
Jenna Idle Animations|Bool
ANIMLAYER$Evelyn-Eyes$Default|Bool
ANIMLAYER$Evelyn-Eyes$Up|Bool
Evelyn Start Licking|Trigger


## Porn - Hero
Name|Resource
---|---
Porn - Hero|animations/JennaPorn KLK

Parameter Name|Type
---|---
Insert|Trigger
Heat|Float
Fucking Level|Int
Cum|Bool
CumTrigger|Trigger


## Porn - Maid
Name|Resource
---|---
Porn - Maid|animations/Jenna Porn Actress Maid

Parameter Name|Type
---|---
Fucking|Bool
Fade|Bool
Pussy Fucking Level|Int
Throat Fucking Level|Int
Heat|Float
ViewerCount|Int
Pussy Rub Blend|Float
Pussy Rub Speed|Float
Pussy Cum|Trigger
Throat Cum|Trigger
ANIMLAYER$Bra$ Visible|Bool
ANIMLAYER$Apron$ Visible|Bool


## Porn - Nun #1
Name|Resource
---|---
Porn - Nun #1|animations/Jenna_Nun

Parameter Name|Type
---|---
ANIMLAYER$Mouth$Open$ Visible|Bool
ANIMLAYER$Mouth$Closed$ Visible|Bool
Pray|Bool
Guy Stroking|Bool
Rub|Bool
Rub - Slap|Trigger
Sucking|Bool
Sucking Level|Int
Cum After Suck|Trigger
Camera Closeup|Bool


## Porn - Nun #2
Name|Resource
---|---
Porn - Nun #2|animations/Jenna_nun2

Parameter Name|Type
---|---
Level|Int
x|Float
y|Float
Cum|Trigger
Curtains Speed|Float
Cock Wet|Bool


## Porn - Nun #3
Name|Resource
---|---
Porn - Nun #3|animations/Jenna_nun3_in_church

Parameter Name|Type
---|---
Blowjob Level|Int
Stroking Blend|Float
Anal Blend|Float
Insert Anal|Bool
Anal Dildo Fucking|Bool
Pussy Dildo Fucking|Bool
Cum|Bool
Heat|Float
Zoom on Face|Bool
Zoom on Assets|Bool


## Porn - Elf
Name|Resource
---|---
Porn - Elf|animations/Jenna Elf

Parameter Name|Type
---|---
Insert|Trigger
Fucking Level|Int
Cum|Trigger


## Prelewd
Name|Resource
---|---
Prelewd|animations/leath and karen

Parameter Name|Type
---|---
Pull Down|Trigger
Karen Eyes Normal|Trigger
Karen Eyes Scared|Trigger
Karen Eyes Closed|Trigger
Karen Mouth Angry|Trigger
Karen Mouth Happy|Trigger
Karen Mouth Sad|Trigger
Leath Hand Normal|Trigger
Leath Hand Grip|Trigger
Let Up|Trigger
Lick Level|Int


## Pyra Bad End
Name|Resource
---|---
Pyra Bad End|Animations/Spine GameObject (PyraJennaJewel)

Parameter Name|Type
---|---
Jenna_Start|Bool
Jewel_Start|Bool
Jenna_Level|Float
Pyra_Jewel_Level|Float
Pinch|Bool
Jenna_Cum|Bool
Jewel_Cum|Bool


## Pyra Handjob
Name|Resource
---|---
Pyra Handjob|animations/pyra handjob animation

Parameter Name|Type
---|---
Level|Int
ANIMLAYER$CocksleeveArm$ Visible|Bool
ANIMLAYER$HandjobArm$ Visible|Bool
PushBack|Trigger
Additional Pushback|Trigger
Sleeve|Trigger
Cum|Trigger
FallOver|Trigger


## Rida Doggo
Name|Resource
---|---
Rida Doggo|animation/Spine GameObject (RidaSexperiment)

Parameter Name|Type
---|---
Start|Bool
Cum|Bool
Level|Int


## Floria x Rida
Name|Resource
---|---
Floria x Rida|animations/Floria x Rida

Parameter Name|Type
---|---
Level|Int
Look Right|Bool


## Rida X Jenna
Name|Resource
---|---
Rida X Jenna|animations/rida x jenna animation

Parameter Name|Type
---|---
ANIMLAYER$Jenna Mouth$TongueOut$ Visible|Bool
ANIMLAYER$Jenna Mouth$Surprised$ Visible|Bool
ANIMLAYER$Jenna Mouth$Lipbite$ Visible|Bool
ANIMLAYER$Jenna Eyes$Enjoying$ Visible|Bool
ANIMLAYER$Jenna Eyes$Ahego$ Visible|Bool
ANIMLAYER$Jenna Eyes$Normal$ Visible|Bool
ANIMLAYER$Pussy Cum$ Visible|Bool
ANIMLAYER$Penis Wetness$ Visible|Bool
ANIMLAYER$Rida Mouth$Enjoying$ Visible|Bool
ANIMLAYER$Rida Mouth$Normal$ Visible|Bool
ANIMLAYER$Rida Blush$ Visible|Bool
ANIMLAYER$Rida Eyes$Ahego$ Visible|Bool
ANIMLAYER$Rida Eyes$Normal$ Visible|Bool
ANIMLAYER$Rida Brows$Enjoying$ Visible|Bool
ANIMLAYER$Rida Brows$Normal$ Visible|Bool
ANIMLAYER$Jenna Fingering Hand$ Visible|Bool
ANIMLAYER$Jenna Normal Hand$ Visible|Bool
ANIMLAYER$Jenna Blush$ Visible|Bool
Jenna Breath Speed|Float
Rida Breath Speed|Float
Insert|Trigger
Fucking Level|Int
Cum|Trigger
Fucking Speed|Float
Jenna Fingering|Bool
Jenna Fingering Moving|Bool


## Riding Tentacle Dildo
Name|Resource
---|---
Riding Tentacle Dildo|animations/jenna tentacle dildo

Parameter Name|Type
---|---
ANIMLAYER$DildoFucking$__0,7$|Int
ANIMLAYER$Eyes$Normal|Bool
ANIMLAYER$Eyes$Down|Bool
ANIMLAYER$Eyes$Up|Bool
Eyes Small|Bool
Cum|Bool
Disable Post Processing|Bool


## Shower
Name|Resource
---|---
Shower|animations/jennashower

Parameter Name|Type
---|---
ANIMLAYER$Mouth$Default$ Visible|Bool
ANIMLAYER$Mouth$1$ Visible|Bool
ANIMLAYER$Mouth$2$ Visible|Bool
ANIMLAYER$Mouth$3$ Visible|Bool
ANIMLAYER$Eyebrows$Default$ Visible|Bool
ANIMLAYER$Eyebrows$1$ Visible|Bool
ANIMLAYER$EyesType$Default$ Visible|Bool
ANIMLAYER$EyesType$1$ Visible|Bool
ANIMLAYER$Blush$ Visible|Bool
ANIMLAYER$Eyes$Default|Bool
ANIMLAYER$Eyes$Down|Bool
ANIMLAYER$Eyes$Up|Bool
ANIMLAYER$Eyes$Right|Bool
ANIMLAYER$Eyes$Left|Bool
Small Eyes|Bool
Swaying Strength|Float


## Slime 1
Name|Resource
---|---
Slime 1|animations/PSB_JennaSlime1_-_Red

Parameter Name|Type
---|---
Tentacle Visible|Bool
Level|Int


## Slime 2
Name|Resource
---|---
Slime 2|animations/PSB JennaSlime2

Parameter Name|Type
---|---
Level|Int
ANIMLAYER$Mouth$Default$ Visible|Bool
ANIMLAYER$Mouth$Open$ Visible|Bool
ANIMLAYER$Mouth$Wet$ Visible|Bool
Heat|Float


## Slime 3
Name|Resource
---|---
Slime 3|animations/PSB_JennaSlime3

Parameter Name|Type
---|---
Level|Int


## Sofie Legs Up
Name|Resource
---|---
Sofie Legs Up|animations/sofie legs up

Parameter Name|Type
---|---
Additional3Strength|Float
Twitching Strength|Float
ANIMLAYER$EyeDirection$Default|Bool
ANIMLAYER$EyeDirection$Down|Bool
ANIMLAYER$EyeDirection$Up|Bool
ANIMLAYER$EyeDirection$Weird|Bool
ANIMLAYER$Level$__0,3$|Int
ANIMLAYER$Blush 1$ Visible|Bool
ANIMLAYER$Blush 2$ Visible|Bool
Fucking Speed|Float
Insert Anal|Trigger
Insert Anal Deeper|Trigger
Deeper Inserted Anal Fucking|Bool
Cum|Trigger
__IGNORE__LevelChanged|Trigger
ANIMLAYER$Xray Visible$ Visible|Bool
ANIMLAYER$Vibrator$ Visible|Bool


## Streetwhore - Foursome
Name|Resource
---|---
Streetwhore - Foursome|animations/Jenna x Liedryn x Guards

Parameter Name|Type
---|---


## Streetwhore - Guard 2
Name|Resource
---|---
Streetwhore - Guard 2|animations/jenna streetwhore cg 2

Parameter Name|Type
---|---
Start Rubbing|Trigger
Insert for Fucking|Trigger
Fade in Mouth Wetness|Trigger
Level|Int
Anal|Trigger
Cum|Trigger


## Streetwhore - On Stomach
Name|Resource
---|---
Streetwhore - On Stomach|animations/jenna streetwhore on stomach

Parameter Name|Type
---|---
Black Fade|Bool
Level|Int


## Surprise Strip
Name|Resource
---|---
Surprise Strip|animations/jewel surprise strip jenna animation

Parameter Name|Type
---|---
Right Boob Base X|Float
Right Boob Base Y|Float
Left Boob Base X|Float
Left Boob Base Y|Float


## Tentacles
Name|Resource
---|---
Tentacles|animations/tentacle animation

Parameter Name|Type
---|---
Wiggle|Trigger
Breathing Speed|Float
Jenna Mouth Ahego Visible|Bool
Jenna Eyebrows Ahego Visible|Bool
Jenna Eyes Ahego Visible|Bool
Jenna Mouth Angry Visible|Bool
Jenna Eyebrows Angry Visible|Bool
Jenna Eyes Angry Visible|Bool
Jenna Mouth Normal Visible|Bool
Jenna Eyebrows Default Visible|Bool
Jenna Eyes Normal Visible|Bool
Jenna Bulge Visible|Bool
Jenna Stretched Vagina Visible|Bool
Jenna Vagina Visible|Bool
Jenna Stretched Anal Visible|Bool
Jenna Cum Vagina Visible|Bool
Jenna Cum Overflow Visible|Bool
Jenna Cum Anal Visible|Bool
Tentacle Ribbed Visible|Bool
Tentacle Segmented Visible|Bool
Jenna Blush Visible|Bool
Ribbed Tentacle Slide In|Trigger
Ribbed Fucking Level|Int
Ribbed Insert Into Pussy|Trigger
Segmented Tentacle Slide In|Trigger
Segmented Insert into Ass|Trigger
Titsucking Right Slide In|Trigger
Titsucking Right Attach|Trigger
Jenna Squirt |Bool
Double Tentacle Cum Inside|Trigger
Pumpkin Variant|Bool
Pumpkin Appears|Trigger
Pumpkin Insert|Trigger
Pumpkin Fucking Level|Int
Pumpkin Cum|Trigger
Jewel Appear|Trigger
Jewel Start Licking|Trigger
Jewel Licking Level|Int
Jewel Prepare Spraying|Trigger
Jewel Gets Sprayed|Trigger
Ribbed Slap|Trigger


## Carceburg Threesome
Name|Resource
---|---
Carceburg Threesome|animations/PSB_JennaThreesome

Parameter Name|Type
---|---
X|Float
Foot Wiggle|Bool
Throat Use|Bool
Throat Level|Int
Heat|Float
Cum|Bool


## Throb x Carcen Anal
Name|Resource
---|---
Throb x Carcen Anal|animations/Spine GameObject (PeerPressure)

Parameter Name|Type
---|---
Level|Int
Grind|Bool
Cum Inside|Bool
Cum Outside|Bool
Idle end|Bool
Sex Speed|Float


## Tiny and Throb
Name|Resource
---|---
Tiny and Throb|animations/throb x tiny animation

Parameter Name|Type
---|---
ANIMLAYER$Mouth$Lipbite$ Visible|Bool
ANIMLAYER$Mouth$Angry$ Visible|Bool
ANIMLAYER$Mouth$Sad$ Visible|Bool
ANIMLAYER$Mouth$Normal$ Visible|Bool
ANIMLAYER$Mouth$None$ Visible|Bool
ANIMLAYER$Eyes$Enjoying$ Visible|Bool
ANIMLAYER$Eyes$Normal$ Visible|Bool
ANIMLAYER$Eyes$Looking Down$ Visible|Bool
ANIMLAYER$Brows$3$ Visible|Bool
ANIMLAYER$Brows$2$ Visible|Bool
ANIMLAYER$Brows$1$ Visible|Bool
ANIMLAYER$Jenna Clothing$ Visible|Bool
ANIMLAYER$Jenna Nipple$ Visible|Bool
ANIMLAYER$Throb Penis$ Visible|Bool
ANIMLAYER$Jenna Penis Arm$ Visible|Bool
ANIMLAYER$Blush$ Visible|Bool
ANIMLAYER$Throb Arm$ Visible|Bool
Groping|Bool
ANIMLAYER$Jenna Suck Mouth$ Visible|Bool
ANIMLAYER$Closed Mouth$ Visible|Bool
ANIMLAYER$Tiny Penis$ Visible|Bool
Sucking|Bool
Sucking Level|Int
ANIMLAYER$Jenna Penis Arm Clothing$ Visible|Bool
ANIMLAYER$Jenna Lower Arm Clothing$ Visible|Bool
ANIMLAYER$StrokingLevel$__0,4$|Int
IGNOREME_StrokingLevelChanged|Trigger
Tiny Cum|Trigger
Heat|Float
ANIMLAYER$ThrobRightSideCock$ Visible|Bool
Throb Slap Random|Int
Throb Cockslap|Bool


## Townhall #1
Name|Resource
---|---
Townhall #1|animations/town_hall_dumps_1

Parameter Name|Type
---|---
Fucking|Trigger
Fucking Level|Int
Stop Fucking|Trigger
Speed|Float
Pussy Fucking Cum|Trigger
Bodywriting Freeuse Visible|Bool
Bodywriting Tally Visible|Bool
Bodywriting CumDump|Bool
Cum Left Leg Visible|Bool
Cum Right Leg Visible|Bool
Fishnet Visible|Bool
Stockings Visible|Bool
Barcode Visible|Bool
Cock Visible|Bool
Stall Dirty Visible|Bool
Cuffs Visible|Bool
Asshole Cum Visible|Bool
Pussy Cum Visible|Bool
Condoms Visible|Bool
Force Fuck Level|Trigger
Right Hand Visible|Bool
Left Hand Visible|Bool
Stuffed Pussy Visible|Bool
Stuffed Asshole Visible|Bool
Gaping Asshole Visible|Bool
Gaping Pussy Visible|Bool
Left Hand Groping|Bool
Right Hand Groping|Bool
Vibrosuit Ripped Visible|Bool
Vibrosuit Normal Visible|Bool
Vibrosuit Halfway Visible|Bool
Vibrosuit Full Down Visible|Bool
Vibrosuit Shoes Visible|Bool
Dildo Visible|Bool
Buttplug Tail Visible|Bool
Cock Condom Visible|Bool
Cock Wetness Visible|Bool
Vibrator Visible|Bool
Barcode Tape Visible|Bool
Fingering Hand Visible|Bool
Fingering|Trigger
Fingering Level|Int
Stop Fingering|Trigger
Fingering Cum|Trigger
Fingering Above Suit Layer|Bool
Asshole Visible|Bool
CondomsOnAss Visible|Bool
Dildo Insert in Pussy|Trigger
Dildo pull out of pussy|Trigger
Dildo Pussy fuck level|Int
Dildo Anal Insert|Trigger
Dildo Anal Pull Out|Trigger
Dildo Anal Fuck Level|Int
Dildo Fucking Speed|Float
Asshole is Gaping|Bool


## Townhall #2
Name|Resource
---|---
Townhall #2|animations/psb_town_hall_dumps_3 (1) 1

Parameter Name|Type
---|---
Breathing Speed|Float
Fog Level|Int
Licking Active|Bool
Licking level|Int
Boob Fucking Active|Bool
Boob Fucking Level|Int
Cocksucking Active|Bool
Cocksucking Level|Int
Cock Cum On Face|Trigger
Cock cum on Right Tit|Trigger
Cock cum on Left Tit|Trigger
Dildo Blowjob Active|Bool
Dildo Blowjob Level|Int
Tail Inserted|Bool
Graffiti Visible|Bool
Mugshot Visible|Bool
Wrappers Visible|Bool
Filled Condoms Visible|Bool
Stall Cum Visible|Bool
Jenna Body Visible|Bool
Tongue Cum Visible|Bool
Around Mouth Cum Visible|Bool
Drool 1 Visible|Bool
Drool 2 Visible|Bool
Drool 3 Visible|Bool
Chest Cum Visible|Bool
Left Breast Cum Visible|Bool
Left Breast Writing Visible|Bool
Left Breast Black Piercing Visible|Bool
Left Breast Silver Piercing Visible|Bool
Right Breast Cum Visible|Bool
Right Breast Writing Visible|Bool
Right Breast Black Piercing Visible|Bool
Right Breast Silver Piercing Visible|Bool
Cock Visible|Bool
Fingering Hand Visible|Bool
Ball Butt Plug Visible|Bool
Tail Butt Plug Visible|Bool
Dildo Visible|Bool
Tongue Visible|Bool
External Tongue Visible|Bool
External Tongue Licking Right Nipple|Bool
External Tongue Licking Left Nipple|Bool
External Tongue Licking Jenna Tongue|Bool


## Townhall #3
Name|Resource
---|---
Townhall #3|animations/jenna townhall anim 3

Parameter Name|Type
---|---
Jenna Ahego Eyes Visible|Bool
Jenna Ahego Eyebrows Visible|Bool
Jenna Ahego Mouth Visible|Bool
Jenna Angry Eyebrows Visible|Bool
Jenna Angry Eyes Visible|Bool
Jenna Angry Mouth Visible|Bool
Jenna Calm Eyebrows Visible|Bool
Jenna Calm Eyes Visible|Bool
Jenna Calm Mouth Visible|Bool
Jenna Uncomfortable Eyebrows Visible|Bool
Jenna Uncomfortable Eyes Visible|Bool
Jenna Uncomfortable Mouth Visible|Bool
Jenna Lipbite Mouth Visible|Bool
Jenna Happy Mouth Visible|Bool
Jenna Idle Eyebrows Visible|Bool
Jenna Silver Piercings Visible|Bool
Jenna Black Piercings Visible|Bool
Jenna Body Cum Visible|Bool
Jenna Face Spit Visible|Bool
Jenna Pool Visible|Bool
Jenna Cocksucking Mouth Visible|Bool
Jenna Jacket Visible|Bool
Jenna Bodysuit Visible|Bool
Jenna Wet Crotch Visible|Bool
Groping|Bool
Yank|Trigger
Licking Under Foreskin|Bool
Cocksucking Level|Int
Cocksucking Cum|Trigger
Jenna Condom Collar Visible|Bool
Jenna Condom Ear Visible|Bool
Jenna Condom Breast Visible|Bool
Jenna Condom Suit Visible|Bool
Jenna Condom Mouth Visible|Bool
Jenna Condoms Head Visible|Bool
Jenna Right Nipple Vibrator Visible|Bool
Jenna Left Nipple Vibrator Visible|Bool
Right Nipple Vibrating|Bool
Left Nipple Vibrating|Bool
Dildo Visible|Bool
Dildo Grinding|Bool
Background Wall Cum Visible|Bool
Jenna Slut Bodywriting Visible|Bool
Background Fuck Me Graffiti Visible|Bool
Background Breed Me Graffiti Visible|Bool
Background Penis Me Graffiti Visible|Bool
Background Best Ho Graffiti Visible|Bool
Background Floor Condoms Visible|Bool
Background Tally Graffiti Visible|Bool
Background Condom Packagine Visible|Bool
Butplug Visible|Bool
Cock Visible Visible|Bool
Background Wall Condoms Visible Visible|Bool
Peitho Blinking|Bool
Fog Visible|Bool


