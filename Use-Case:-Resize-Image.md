# 1 Resize Image

Resizing a given image to a desired resolution.

## 1.1 Brief Description

This use case contains the process of converting a given image to a specified resolution. 

# 2 Flow of Events

## 2.1 Basic Flow

- The user uploads an image to the server.
- The user chooses the resize image action.
- The user decides the desired resolution of the image (A rectangle is shown and can be moved on top of the image).
- The user confirms his selection.
- A progress bar indicates that the image is processed.
- The server will convert the image to the chosen resolution.
- On success of the routine, the progress bar will disappear. The user can then download the processed image.
- On failure, an warning will be shown to the user, the server will log the error and the user can upload a new image or try again.

### 2.1.1 Activity Diagram

![Organization Application Activity Diagram](https://github.com/se-pixs/docs/blob/main/ucd/diagrams/ucd-activity_diagram_resize_image.drawio.svg)

### 2.1.2 Mock-up

![Start Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/1Start.png)
![Dragging Image Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/2Dragging-Image.png)
![Uploading Image Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/3Uploading.png)
TODO ![Loading Action Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/4.6Loading-Action-resize-image.png)
![Process Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/5Process.png)
![Preview Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/6Preview.png)

### 2.1.3 Narrative

[Link to `.feature` file](NONE)

## 2.2 Alternative Flows

All alternative activity flows are already described above. If an error occurred during the execution of the action resize image, the action will be aborted and the error will be logged by the backend for further investigation.

# 3 Special Requirements

This process only needs one special requirements which is an already uploaded image in either `PNG` or `JPEG` file format. Otherwise the action will not be executed.

# 4 Preconditions

In order to use the resize image action the user must upload an image first.

# 5 Postconditions

(n/a)

# 6 Extension Points

An extension would be to support other file formats than `PNG` or `JPEG`.
