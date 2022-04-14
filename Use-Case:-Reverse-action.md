# 1 Convert to pixel art

Reverse a previous executed action by restoring the previous state of the uploaded 

## 1.1 Brief Description

One functionality of our software is to reverse other previous executed actions. This action will be very quick as it just restores the previous state of the images. No further configuration is needed.

# 2 Flow of Events

## 2.1 Basic Flow

- The user uploads an image to the server.
- The user executes one or multiple actions
- The user chooses the reverse action.
- A progress bar indicates that the previous state is restored
- On success of the routine, the progress bar will disappear and the restored state will be displayed to the user. The user can then decide whether he wants to download the restored image or wants to continue editing.
- On failure, an warning will be shown to the user, the server will log the error and the user can upload a new image or try again.

### 2.1.1 Activity Diagram

![Organization Application Activity Diagram](https://github.com/se-pixs/docs/blob/main/ucd/diagrams/ucd-activity_diagram_pixel_art.drawio.svg)

### 2.1.2 Mock-up

![Start Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/1Start.png)
![Dragging Image Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/2Dragging-Image.png)
![Uploading Image Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/3Uploading.png)
![Loading Action Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/4.2Loading-Action-Pixel-Art.png)
![Process Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/5Process.png)
![Preview Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/6Preview.png)

### 2.1.3 Narrative

[Link to `.feature` file](NONE)

## 2.2 Alternative Flows

All alternative activity flows are already described above. If an error occurred during the execution of the reverse action, the action will be aborted and the error will be logged by the backend for further investigation.

# 3 Special Requirements

This process only needs one special requirements which is an already uploaded image in either `PNG` or `JPEG` file format. Otherwise the action will not be executed. Also not all previous states will be saved and therefore after a certain amount of reverse actions the state will remain in the current state.

# 4 Preconditions

In order to use the reverse action the user must upload an image.

# 5 Postconditions

(n/a)

# 6 Extension Points

Because the reverse action only restores the previous state and is therefore independent from the file format, no further extension point exists, as new supported file formats will not have an impact on the execution of the action.
