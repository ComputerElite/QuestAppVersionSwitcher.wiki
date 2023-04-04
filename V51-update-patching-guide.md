**IMPORTANT: Every time after installing mods you have to install an experimental custom-types build that you can get from [here](https://github.com/ComputerElite/QuestAppVersionSwitcher/releases/download/1.10.8/CustomTypesPatched.qmod)** or at the top of this [website](https://computerelite.github.io/tools/Beat_Saber/questmods.html?version=1.28.0_4124311467)

## Help I can't install beat saber!

If you can't install beatsaber and it disappeared from your library after the update, you need to use adb to uninstall the game and reinstall it from the oculus store. Google how to use adb if you don't know how to use it. Here's the command to uninstall the game:

```
adb uninstall com.beatgames.beatsaber
```

## Prerequisites

* [latest QuestAppVersionSwitcher](https://github.com/ComputerElite/QuestAppVersionSwitcher/releases/latest) installed
* official beat saber installed (1.28 was tested for the guide)
* experimental [custom types](https://github.com/ComputerElite/QuestAppVersionSwitcher/releases/download/1.10.8/CustomTypesPatched.qmod) mod build

## Patching

1. Open the QuestAppVersionSwitcher and press "Change app"

![image](https://user-images.githubusercontent.com/8300099/229697326-c889e37f-50eb-4305-9e6a-cc69b447b59e.png)

2. Select the game you want to patch (com.beatgames.beatsaber), list is scrollable

![image](https://user-images.githubusercontent.com/8300099/229697579-dc935ee7-832f-46a5-9052-e034ce2e1b1f.png)

3. Click on "Mod my game" on the sidebar to open the modding page, and press "Patch it now".

![image](https://user-images.githubusercontent.com/8300099/229698145-ccca1ac4-7018-42c9-aba7-5b6f67287677.png)

4. Wait for the game to get patched (if it hangs for more than 5 minutes, rerun the app, it breaks sometimes)

![image](https://user-images.githubusercontent.com/8300099/229698325-790ebba8-f279-4d0e-9c59-e1be2a824b04.png)

5. Follow the steps in the popup to install patched beatsaber

![image](https://user-images.githubusercontent.com/8300099/229699206-50477290-51b5-4b1e-91e5-177d844bccdf.png)
![image](https://user-images.githubusercontent.com/8300099/229699230-6e9bd7d1-f6e0-4e70-9cf2-42c516bb0af9.png)
![image](https://user-images.githubusercontent.com/8300099/229699275-8643b4c2-0088-46ac-b348-379b87679ee4.png)
![image](https://user-images.githubusercontent.com/8300099/229699323-2c925fb6-3863-4d17-98ee-6339d6213722.png)

6. Make sure Beat Saber has permissions to access all files by going to "Tools and options" and click these two buttons, allow everything and go back to the app. 

Second button opens "All files access" permission settings for the game, allow it and press back. If it's greyed out it means that you haven't installed patched beat saber, start over lmao.

<img width="538" alt="image" src="https://user-images.githubusercontent.com/8300099/229699632-ba0c5613-0c28-4423-9e97-4201a541876c.png">
<img width="723" alt="image" src="https://user-images.githubusercontent.com/8300099/229700054-3b4f0a7c-f4be-4b1c-a4ef-4a2dfc6d3b6a.png">

7. Your Beat Saber is succesfully patched!

## How to get mods

### The built in website way



You can get mods by pressing "Get mods and cosmetics" and clicking on "Open Beat Saber Mods Page", it will open up a website with mods you can install just by clicking download, don't forget to select your game at the top.

**Install core mods first**: We have a bug where it won't install all core mods if you click on button "download all core mods", just click on "Download"
for every mod in "Core mods section", these mods are essential!

<img width="726" alt="image" src="https://user-images.githubusercontent.com/8300099/229703282-fb3f218c-8fcc-4d50-80b7-e106cb63e155.png">

Once you finished picking mods, press "QuestAppVersionSwitcher" button at the top right, it will return you to the main menu of QuestAppVersionSwitcher
Then go to installed mods and manage mods there.

### By using a pc

Mods page can be accessed if your quest is on the same network as your pc
To get your IP open the "Tools & Options" section and scroll to the bottom, you'll see adresses where your quest is available

<img width="570" alt="image" src="https://user-images.githubusercontent.com/8300099/229730271-0771b4e9-2614-4848-b14e-04a5a3ffda37.png">
 
Or you can download [Quest Patcher](https://github.com/Lauriethefish/QuestPatcher) on your pc and manage the mods through adb connection instead

## How to get custom types experimental fix on quest?

Open "Get mods and cosmetics" section and click on "Open Beat Saber Mods Page" and click on V51 experimental, it should start to install 

<img width="639" alt="image" src="https://user-images.githubusercontent.com/8300099/229727966-9f6c153e-7aa9-4248-a283-2f10f57fcaed.png">




