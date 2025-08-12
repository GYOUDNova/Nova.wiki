# :wrench: Installing the Unity Plugin

Follow these steps to install the required packages and set up the plugin in your Unity project.

---

## 1. Open Unity Package Manager
1. In Unity, go to `Window → Package Manager`.
2. Click the **+** button and choose **Add package from git URL**.

---

## 2. Add Required Packages

Install each of the following Git URLs **one at a time** using the URL option:

    https://github.com/gilzoide/unity-sqlite-net.git
    https://github.com/GYOUDNova/NOVA-Mediapipe-Package.git#v0.16.2
    https://github.com/GYOUDNova/Nova.git#v1.0.0-beta

---

## 3. Move the `StreamingAssets` Folder

1. Locate:
    `Packages/Hand Recognition/StreamingAssets`
2. Copy the entire `StreamingAssets` folder into your project's **Assets** root folder:
    `Assets/StreamingAssets`

---

:white_check_mark: **Done!** The plugin should now be installed and ready to use.