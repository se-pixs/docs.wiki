# 1 Convert to pixel art

Converting an already uploaded image to pixel art

## 1.1 Brief Description

One functionality of our software is to convert images to a pixel art version of itself. This action may need some very time intensive calculations and therefore can take a while before finishing. The number of pixels can be adjusted by the user.

# 2 Flow of Events

## 2.1 Basic Flow

- The user uploads an image to the server.
- The user chooses the convert to pixel art action.
- The user adjusts the configurations as required.
- A progress bar indicates that the image is processed.
- On success of the routine, the progress bar will disappear and the processed image will be displayed to the user. The user can then decide whether he wants to download the processed images or wants to continue  editing.
- On failure, an warning will be shown to the user, the server will log the error and the user can upload a new image or try again.

### 2.1.1 Activity Diagram

![Organization Application Activity Diagram](https://github.com/se-pixs/docs/blob/main/ucd/diagrams/ucd-activity_diagram_compress_image.drawio.svg)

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

All alternative activity flows are already described above. If an error occurred during the execution of the action convert image to pixel art, the action will be aborted and the error will be logged by the backend for further investigation.

# 3 Special Requirements

This process only needs one special requirements which is an already uploaded image in either `PNG` or `JPEG` file format. Otherwise the action will not be executed.

# 4 Preconditions

In order to use the convert to pixel art action the user must upload an image.

# 5 Postconditions

(n/a)

# 6 Extension Points

Because the action convert to pixel art is an image editing actions itself the only extension would be to support other file formats than `PNG` or `JPEG`.
