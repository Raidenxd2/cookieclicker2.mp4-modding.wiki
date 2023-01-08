Step 1: Install Git from [here](https://git-scm.com/downloads) <br />
Step 2: Install Unity Hub ([Windows](https://public-cdn.cloud.unity3d.com/hub/prod/UnityHubSetup.exe) [Mac](https://public-cdn.cloud.unity3d.com/hub/prod/UnityHubSetup.dmg) [Linux](https://docs.unity3d.com/hub/manual/InstallHub.html#install-hub-linux)) <br />
Step 3: Install Unity 2021.3.16f1 [here](https://unity.com/releases/editor/archive)
![inst](https://user-images.githubusercontent.com/64755433/211164961-c2b09861-7052-45dc-812d-c3fd362359fe.png) <br />
Step 4: Select these components: Android Build Support, OpenJDK, Android SDK & NDK Tools, Linux Build Support (Mono), Mac Build Support (Mono)
![components](https://user-images.githubusercontent.com/64755433/211165111-cee1fc42-41b2-4a42-875c-c3cbf25e6cc7.png) <br />
You will need 13.02 GB for this. <br />
Step 5: Create a new project using the URP 3D Template.
![image](https://user-images.githubusercontent.com/64755433/211165794-80148008-4da0-4a93-89cd-6a8433959020.png) <br />
Step 6: Once the project is created, go to Window > Package Manager from the menu bar. <br />
![image](https://user-images.githubusercontent.com/64755433/211165833-97ddb67d-57c9-49b4-95ba-ab0baf6bd172.png) <br />
Step 7: Copy this link: https://github.com/Unity-Technologies/AssetBundles-Browser.git <br />
Step 8: Click the + icon then "Add package from git URL..." then paste the link then press "Add" <br />
![image](https://user-images.githubusercontent.com/64755433/211166021-312ef373-0cfb-4952-af9e-a9250e95a6d6.png) <br />
Step 9: Copy this link: https://github.com/Raidenxd2/Cookieclicker2.mp4-Theme-Manager.git <br />
Step 10: Click the + icon then "Add package from git URL..." then paste the link then press "Add" <br />
![image](https://user-images.githubusercontent.com/64755433/211166125-dc022340-44d2-464a-bc75-8e7de09d3660.png) <br />
Step 11: Wait 420 years for Unity to finish doing its crap. <br />
I found this random screenshot in the basement. <br />
![crash](https://user-images.githubusercontent.com/64755433/211166366-1b1ed366-1882-4580-9234-c99dda2ebcf6.png) <br />
Step 12: Go to Cookieclicker2.mp4 Theme Manager > Theme Manager... <br />
![image](https://user-images.githubusercontent.com/64755433/211166459-f7bc7b39-343b-478a-bb5e-b04eb7725a76.png) <br />
Step 13: Go to Create <br /> 
Step 14: Enter a Scene name then press "Create new Scene" <br />
![image](https://user-images.githubusercontent.com/64755433/211166491-4f17e974-6a73-4c77-a3d2-d51a98c3f658.png) <br />
You should now see a Scene like this <br />
![image](https://user-images.githubusercontent.com/64755433/211166590-6856311b-b8c9-4826-94ef-5a5490b436ec.png) <br />
Step 15: Make the Scene however you like! Make sure to look at the Unsupported and Android parts of this page. <br />
Step 16: Make sure that all of your Game Objects are a parent of "---customTheme---" <br />
![image](https://user-images.githubusercontent.com/64755433/211169835-37529a19-e29e-4634-839d-e54e9ff5df58.png) <br />
Step 17: Make a Prefab of the "---customTheme---" Game object by dragging it to the assets panel <br />
![drag](https://user-images.githubusercontent.com/64755433/211171482-63db8742-ae21-4cde-a797-7398887ba42c.png) <br />
Step 18: Go to Cookieclicker2.mp4 Theme Manager > Theme Manager... <br />
![image](https://user-images.githubusercontent.com/64755433/211166459-f7bc7b39-343b-478a-bb5e-b04eb7725a76.png) <br />
Step 19: Go to Other then click "Asset Bundle Browser" <br />
![image](https://user-images.githubusercontent.com/64755433/211171602-eafb89fc-07b9-4a05-a75e-0f3fffb7568c.png) <br />
Step 20: Select your Scene in the Assets window. <br />
![SelectThis!!!1](https://user-images.githubusercontent.com/64755433/211171633-a396d886-a06e-42a2-96bf-2eb1aa972ee7.png) <br />
Step 21: In the bottom right corner dropdown near "AssetBundle", select New... then type in "customTheme" then press enter. <br />
![DoThis!!!](https://user-images.githubusercontent.com/64755433/211171694-f96483ab-44f2-4478-9a58-f3ba27b48330.png) <br />
Step 22: Press the refresh button in the Asset Bundle Browser window <br />
![image](https://user-images.githubusercontent.com/64755433/211171748-fc0ce404-eb4d-4256-b47a-00a61d7338a5.png) <br />
Step 23: Click the "customtheme" button in the Asset Bundle Browser window <br />
![Name](https://user-images.githubusercontent.com/64755433/211171792-eb7c2201-5194-42b1-855c-c00070012ae3.png) <br />
Step 24: Click a item in the assets pane then press CTRL+A to select all of them. <br />
![image](https://user-images.githubusercontent.com/64755433/211171871-5af00534-2031-4194-a981-5de318041f1e.png) <br />
Step 25: In the Inspector, you should see a "Narrow the Selection" prompt. Click on one of them, then in the bottom right corner dropdown near "AssetBundle", select "customtheme". Repeat this for all of them. <br />
Step 26: Select your Scene asset, then in the bottom right corner dropdown near "AssetBundle", select "None". <br />
Step 27: Click "Create mod.json" a new window should pop up, fill out all of the info, then press "Create", A prompt should pop up asking if you want to create the mod.json file <br />
![image](https://user-images.githubusercontent.com/64755433/211172184-30718412-a6bf-4936-bd8c-5a974b8cc57b.png) <br />
Step 29: Go to Edit > Project Settings then go to Player then under "Other Settings", uncheck "Auto Graphics API for Windows", "Auto Graphics API for Mac", "Auto Graphics API for Linux" then click the + icon then click Vulkan and make sure its at the top. <br />
![image](https://user-images.githubusercontent.com/64755433/211174613-393e6df6-35d1-46fb-8d07-38861e396249.png) <br />
Restart Unity. <br />
Step 30: Go to the Android tab, then under "Other Settings", uncheck "Auto Graphics API" then click the + icon then click Vulkan and make sure its at the top. <br />
Step 31: Go back to the Theme Manager window, then go to Build, then if you have baked lighting, click "Bake Prefab Lightmaps", then for each platform you want your theme to be on, click on each of the buttons for them. <br />
![image](https://user-images.githubusercontent.com/64755433/211172554-c398930c-0df0-4156-9180-57e9b29ac006.png) <br />
Step 32: Make a folder for the Custom Theme. <br />
Step 33: Copy these files into the new folder: Assets/AssetBundles/Android/customTheme_Android.assets, Assets/AssetBundles/Linux/customTheme_Linux.assets, Assets/AssetBundles/Mac/customTheme_Mac.assets, Assets/AssetBundles/Windows/customTheme_Windows.assets, Assets/your_mod_name/mod.json <br />
Step 34: Copy all of the files in the new folder to %appdata%\\..\LocalLow\Raiden\Cookieclicker2_mp4\localmod <br />
Step 35: Open the game and go to Themes and test your Custom Theme. <br />
Thank you for reading this page on how to make a VRChat World! (Complicated Edition) <br />


# Unsupported
Scripts. I do not know anything else that's unsupported. <br />

# Android
You should keep your vertices below 100k for performance. <br />
Make sure to bake your lighting! ([tutorial](https://www.youtube.com/watch?v=VnG2gOKV9dw)) <br />

# [EasyQuestSwitch](https://github.com/JordoVR/EasyQuestSwitch/tree/v1.2.0)
Easy Quest Switch is supported even though its meant for VRChat. <br />
EasyQuestSwitch is a Unity editor tool developed for VRChat world creators, it can automate changes to components within a scene as soon as the build platform is changed from PC to Android (for Oculus Quest) or vice versa. <br />
<br />
Step 1: Download it from here https://github.com/JordoVR/EasyQuestSwitch/releases/download/v1.2.0/EasyQuestSwitch-v1.2.0.unitypackage <br />
Step 2: Open the file then import the package. <br />
Step 3: Go to Window > Easy Quest Switch from the menu bar or open it from the Cookieclicker2.mp4 Theme Manager. <br />
![image](https://user-images.githubusercontent.com/64755433/211208501-1c0e1bb6-2c76-4ce2-9eaa-aaebd4881ed3.png) <br />
