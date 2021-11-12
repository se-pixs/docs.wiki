# 1 Convert to/from jpeg

Converting an already uploaded image to jpeg or png.

## 1.1 Brief Description

One functionality of our software is to convert images to jpeg or png format.

# 2 Flow of Events

## 2.1 Basic Flow

- The user uploads an image to the server.
- The user chooses the convert final image format.
- A progress bar indicates that the image is processed.
- The server will convert the image to the choosen file format.
- On success of the routine, the progress bar will disappear. The user can then download the processed image.
- On failure, an warning will be shown to the user, the server will log the error and the user can upload a new image or try again.

### 2.1.1 Activity Diagram

![Organization Application Activity Diagram](https://github.com/se-pixs/docs/blob/main/ucd/diagrams/ucd-activity_diagram_convert_to_from_jpeg.drawio.svg)

### 2.1.2 Mock-up

![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/1Start.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/2Dragging-Image.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/3Uploading.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/4Loading-Action.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/5Process.png)

### 2.1.3 Narrative

[Link to `.feature` file](https://github.com/se-pixs/docs/blob/main/narratives/features/convert_from_to_jpeg.feature)

## 2.2 Alternative Flows

All alternative activity flows are already described above. If an error occurred during the execution of the action convert to/from image, the action will be aborted and the error will be logged by the backend for further investigation.

# 3 Special Requirements

This process only needs one special requirements which is an already uploaded image in either `PNG` or `JPEG` file format. Otherwise the action will not be executed.

# 4 Preconditions

In order to use the convert to/from jpeg action the user must upload an image.

# 5 Postconditions

(n/a)

# 6 Extension Points

An extension would be to support other file formats than `PNG` or `JPEG`.
