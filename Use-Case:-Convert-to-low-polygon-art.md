# 1 Convert to low poly

Converting an already uploaded image to low poly art

## 1.1 Brief Description

One functionality of our software is to convert images to a low polygon version of itself. This not necessarily mean to decrease the resolution of an image but instead break down the image into many little triangles and recoloring them. This action needs some very time intensive calculations and therefore can take a while before finishing. The number of triangles can be adjusted by the user.

# 2 Flow of Events

## 2.1 Basic Flow

- The user uploads an image to the server.
- The user chooses the convert to low poly action.
- The user adjusts the configurations as required.
- A progress bar indicates that the image is processed.
- The server checks if the image is in png file format.
- If not, the server will convert the image to png before proceeding with the routine.
- On success of the routine, the progress bar will disappear and the processed image will be displayed to the user. The user can then decide wheter he wants to download the processed images or wants to continue  editing.
- On failure, an warning will be shown to the user, the server will log the error and the user can upload a new image or try again.

### 2.1.1 Activity Diagram

![Organization Application Activity Diagram](https://github.com/se-pixs/docs/blob/main/ucd/uc-upload-image/ucd-activity-diagram_low_poly.drawio.svg)

### 2.1.2 Mock-up

![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/1Start.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/2Dragging-Image.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/3Uploading.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/4.1Loading-Action-Low-Poly.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/5Process.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/6Preview.png)

### 2.1.3 Narrative

[Link to `.feature` file](https://github.com/se-pixs/docs/blob/main/narratives/features/convert_low_poly.feature)

## 2.2 Alternative Flows

All alternative activity flows are already described above. If an error occurred during the execution of the action convert image to low poly art, the action will be aborted and the error will be logged by the backend for further investigation.

# 3 Special Requirements

This process only needs one special requirements which is an already uploaded image in either `PNG` or `JPEG` file format. Otherwise the action will not be executed.

# 4 Preconditions

In order to use the convert to low polygon action the user must upload an image.

# 5 Postconditions

(n/a)

# 6 Extension Points

Because the action convert to low poly art is an image editing actions itself the only extension would be to support other file formats than `PNG` or `JPEG`.
