# Creating a Gesture

This guide will walk you through the process of creating a new gesture for our Unity Package.

**Prerequisite:** Before you begin, please ensure that the package has been successfully installed in your Unity project. If you have not yet installed it, please refer to the *Installation Instructions*.

### Accessing the Create Gesture Screen

You can open the "Create Gesture" screen in one of two ways:

1.  **From the top menu bar:** Navigate to `Window` > `UI Toolkit` > `Create Gesture Screen`.
2.  **From the main window:** Click on the "Create a Gesture" button.

### Capturing the Gesture Image

Once the "Create Gesture" screen is open there are two ways to create a gesture.

### Method One - Taking a Picture

1.  **Select a Camera:** A dropdown menu will display all available cameras connected to your system. Choose your preferred camera from this list.
2.  **Confirm the Camera Feed:** After selecting a camera, a live feed should appear on the screen. Verify that you can see the video from your chosen camera.
3.  **Perform the Gesture:** Position yourself so that the gesture you wish to create (e.g., a peace sign) is clearly visible within the camera feed.
4.  **Take the Image:** Click the "Take Image" button to capture the current frame from the camera feed.
    * **Error Troubleshooting:** If an error occurs, ensure your gesture is fully visible in the camera's view and that your camera's resolution is set to at least 720p.

### Method Two - Uploading a picture

1.  **Click the "Upload Image" button:** Instead of selecting a camera, click the button that says "Upload Image".
2.  **Select an image:** Use the file explorer to select an image to upload.
3.  **Make sure the image looks okay:** You should now see the image in the middle of the editor screen. If the picture is valid, you should now be able to name and save it.


### Saving the Gesture

After successfully capturing the image, you will need to name and save it:

1.  **Name the Gesture:** In the designated text field, enter a descriptive name for your gesture (e.g., `peace_sign`).
2.  **Give the gesture a category:** You can now add a category to your gesture. This can be used later in the Gesture List for sorting/Filtering
3.  **Normalization:** Please be aware that the Name and Category of the gestures will be normalized when you save them. This means the first letter will be capitalized. ex. oNe FiNgEr -> One Finger
4.  **Save the Image:** Click the "Save Image" button.
    * **Error: Gesture Exists:** If a message indicates that the gesture name already exists in the database, you will need to choose a different name.
    * **Unexpected Errors:** In the unlikely event of another error, please review the log messages in the Unity Editor for more detailed information.

And that's it! You have successfully created a new gesture.

### Viewing the New Gesture

To see the gesture you just created, navigate to the **Gesture List**. You will find your new gesture and its associated image displayed there.


