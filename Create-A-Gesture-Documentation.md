# Creating a Gesture

This guide will walk you through the process of creating a new gesture for our Unity Package.

**Prerequisite:** Before you begin, please ensure that the package has been successfully installed in your Unity project. If you have not yet installed it, please refer to the *Installation Instructions*.

### Accessing the Create Gesture Screen

You can open the "Create Gesture" screen in one of two ways:

1.  **From the top menu bar:** Navigate to `Window` > `UI Toolkit` > `Create Gesture Screen`.
2.  **From the main window:** Click on the "Create a Gesture" button.

### Capturing the Gesture Image

Once the "Create Gesture" screen is open, follow these steps (see Walkthrough video below for a visual representation):

1.  **Select a Camera:** A dropdown menu will display all available cameras connected to your system. Choose your preferred camera from this list.
2.  **Confirm the Camera Feed:** After selecting a camera, a live feed should appear on the screen. Verify that you can see the video from your chosen camera.
3.  **Perform the Gesture:** Position yourself so that the gesture you wish to create (e.g., a peace sign) is clearly visible within the camera feed.
4.  **Take the Image:** Click the "Take Image" button to capture the current frame from the camera feed.
    * **Error Troubleshooting:** If an error occurs, ensure your gesture is fully visible in the camera's view and that your camera's resolution is set to at least 720p.

### Saving the Gesture

After successfully capturing the image, you will need to name and save it:

1.  **Name the Gesture:** In the designated text field, enter a descriptive name for your gesture (e.g., `peace_sign`).
2.  **Save the Image:** Click the "Save Image" button.
    * **Error: Gesture Exists:** If a message indicates that the gesture name already exists in the database, you will need to choose a different name.
    * **Unexpected Errors:** In the unlikely event of another error, please review the log messages in the Unity Editor for more detailed information.

And that's it! You have successfully created a new gesture.

### Viewing the New Gesture

To see the gesture you just created, navigate to the **Gesture List**. You will find your new gesture and its associated image displayed there.

### Walkthrough Video

https://github.com/user-attachments/assets/444ff393-1067-42f9-bcdc-fb0b0da1294b


