# Notifications
Notifications in Third Crisis are small UI displaying information to the player. These are typically used as reminders, hints, or tutorial messages.
To create your own Notification, you just need to pass the message in like so:
```cs
Notification.Create("This is a modded notification!");
```
<img width="357" alt="opera_OYa9IDZVjF" src="https://github.com/user-attachments/assets/495feecc-5dec-4ebe-a31a-7cc33db4b8db">

# Popups
Popups are a different form of notification that includes buttons. These can be used for yes/no prompts or simply making sure the player acknolowedges something.
To create a Popup easily, and in the same manner as a Notification:
```cs
Popup.Create("This is a modded popup!");
```
<img width="486" alt="Third_Crisis_0H2w72Ygdy" src="https://github.com/user-attachments/assets/04569733-b325-40a2-af92-c840976a777f">

Alternatively, you can add more to the Popup such as: Yes/No buttons, Title, Text, and even run extra code per button.
```cs
// First you need a PopupData. 
var popupdata = new PopupData()
{
    Title = "Mod Popup",
    Message = "This is a modded popup!",
    OnYes = () =>
    {
        Debug.Log("Yes Action!");
    },
    OnNo = () =>
    {
        Debug.Log("No Action!");
    }
};

// Pass the PopupData into the Create() just like before
Popup.Create(popupdata);
```
<img width="493" alt="Third_Crisis_H06xnNJPpz" src="https://github.com/user-attachments/assets/cec5cc80-2ce0-4cbe-8c31-ce782a67122f">
