
Now we have downloaded the correct software needed to create mods, we can start making them!

## Creating the project

First, we need to create this new project. Open Visual Studio and click on create a new project. You'll be shown a list of different types of projects you can create, the one we want is a Class Library (.NET Framework).
![](https://raw.githubusercontent.com/wiki/MarshMello0/VTOLVR-ModLoader/CreatingNewClassLibrary.PNG)
Next, you want to configure your new project, you can put any name but for this tutorial, I am calling mine "VTOLVRTutorialMod". Make sure it's using .NET Framework 3.5 then press create.
![](https://raw.githubusercontent.com/wiki/MarshMello0/VTOLVR-ModLoader/ConfiguringNewProject.PNG)

## Adding References
Now with this empty project, we need to add the Unity.dll's to the project so we can access things from the Unity engine. On the right, right click on references and click on "Add Reference...".
![](https://raw.githubusercontent.com/wiki/MarshMello0/VTOLVR-ModLoader/AddingReference.PNG)
Press "Browse..." at the bottom and then you need to navigate to where VTOL VR is installed, then you need to go to the Managed folder in VTOLVR_Data.

    VTOL VR\VTOLVR_Data\Managed

For this example, we just need, "UnityEngine.dll" and "UnityEngine.IMGUIModule.dll", but for other mods, you make later down the line, you might need more references from here.
Now we just need to say that we are using this .dll file in this script with using at the top.
```cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using UnityEngine;
```

## Adding the essential load code

The first bit of code we need to add is the part the injector uses to inject this script into the game. You can just copy and paste this from project to project.
```cs
    namespace VTOLVRTutorialMod
    {
	    public class Load
	    {
		    public static void Init()
		    {
			    new GameObject("VTOLVRTutorialMod", typeof(VTOLVRTutorialMod));
		    }
	    }
	}
```			
Some important things to remember, the namespace has to be the same name as the .dll file (which is your project name). For example, mine is "VTOLVRTutorialMod.dll", so my namespace is "VTOLVRTutorialMod". 
The class has to be called Load, and a static method called Init otherwise it won't work.

Inside this method, we create a new game object and add our class onto it. To create a class to add to that game object just create a new class and derive it from MonoBehaviuor.
```cs
    public class VTOLVRTutorialMod : MonoBehaviour
    {

    }
```
So our script should look along the lines of this

```cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using UnityEngine;

namespace VTOLVRTutorialMod
{
    public class Load
    {
        public static void Init()
        {
            new GameObject("VTOLVRTutorialMod", typeof(VTOLVRTutorialMod));
        }
    }

    public class VTOLVRTutorialMod : MonoBehaviour
    {

    }
}

```

## Time to add something into the game!

So with what we currently have, it will inject into the game our script but nothing else happens. Let's make a simple button output to the log so we know it's working fine.

We are going to use Unity's old GUI because we can easily create it in code. First, we are using the function OnGUI which gets called every frame and is used for UI, then creating a button and checking if it has been pressed in the if statement. If it has been pressed it will return true and run Debug.Log.

```cs
    public class VTOLVRTutorialMod : MonoBehaviour
    {
        private void OnGUI()
        {
            if (GUI.Button(new Rect(100,100,100,100),"My Button"))
            {
                Debug.Log("Ouch, that hurts");
            }
        }
    }
```


I haven't gone through this code in detail because this is something people with experience in Unity should know. If this is the first time getting into programming, I recommend at this step, looking up unity tutorials, any Unity tutorial would apply to this however it does become a bit harder when applying it to this situation of modding.

## Building the .dll file

Now we have our mod create, we need to create the .dll file. Thankfully this is simple, right clicking on the project and pressing Build.
![](https://raw.githubusercontent.com/wiki/MarshMello0/VTOLVR-ModLoader/Build%20Button.PNG)

The output window should show where the .dll file has been placed. Mine is in 
``A:\Code\VTOLVRTutorialMod\VTOLVRTutorialMod\bin\Debug\VTOLVRTutorialMod.dll``
All we need is our .dll, none of the other files is needed. Move our .dll file to the mods folder, launch the game, inject the mod and hopefully, you'll see the button appear.
![](https://raw.githubusercontent.com/wiki/MarshMello0/VTOLVR-ModLoader/FirstModBuildOutput.PNG)

## Completed our first mod!
So now you can see the button and pressing it will run the Debug.Log and with the console mod, you can see the output.
![](https://raw.githubusercontent.com/wiki/MarshMello0/VTOLVR-ModLoader/My%20First%20Butto.PNG)
![](https://raw.githubusercontent.com/wiki/MarshMello0/VTOLVR-ModLoader/Pressing%20the%20button.PNG)