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
Step 13: Go to Create <br /> new Scene" <br />
![image](https://user-images.githubusercontent.com/64755433/211166491-4f17e974-6a73-4c77-a3d2-d51a98c3f658.png) <br />
You should now see a Scene like this <br />
![image](https://user-images.githubusercontent.com/64755433/211166590-6856311b-b8c9-4826-94ef-5a5490b436ec.png) <br />

Step 14: Enter a Scene name then press "Create new Scene" <br />
![image](https://user-images.githubusercontent.com/64755433/211166491-4f17e974-6a73-4c77-a3d2-d51a98c3f658.png) <br />
You should now see a Scene like this <br />
![image](https://user-images.githubusercontent.com/64755433/211166590-6856311b-b8c9-4826-94ef-5a5490b436ec.png) <br />
Step 15: Make the Scene however you like! Make sure to look at the Unsupported and Android parts of this page. <br />
Step 16: Make sure that all of your Game Objects are a parent of "---customTheme---" <br />
![image](https://user-images.githubusercontent.com/64755433/211169835-37529a19-e29e-4634-839d-e54e9ff5df58.png)



# Unsupported
Scripts. I do not know anything else that's unsupported.

# Android
You should keep your vertices below 100k for performance.