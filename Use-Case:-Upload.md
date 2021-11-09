# 1 Upload image

Uploading an image

## 1.1 Brief Description

Every user needs to upload an image before using our software. Therefore, this step is essential in the whole process of manipulating images with our software. The image which should be uploaded needs to be in `JPEG` or `PNG` format for the upload to work. The uploaded images aren't saved in a database or similar technologies.

# 2 Flow of Events

## 2.1 Basic Flow

- The user chooses an action for manipulating images.
- The user drags image onto an input field and drops it there.
- A progress bar indicates that the image is uploaded. The image is, therefore, uploaded to the server.
- The server checks if the image is in the right file format.
- On success, the user can start manipulating images
- On failure, the user can repeat the whole process again

### 2.1.1 Activity Diagram

![Organization Application Activity Diagram](https://github.com/se-pixs/docs/blob/main/ucd/uc-upload-image/ucd-activity-diagram_upload.drawio.svg)

### 2.1.2 Mock-up

![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/1Start.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/2Dragging-Image.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/3Uploading.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/4Loading-Action.png)

### 2.1.3 Narrative

[Link to `.feature` file](https://github.com/se-pixs/docs/blob/main/narratives/features/upload_image.feature)

## 2.2 Alternative Flows

All alternative activity flows are aleady described above.
**Invalid file format**
If the user uploads an image that does not fit the `PNG` or `JPEG` format, a warning is thrown and the process of upload an image is cancelled. Now, the user can choose whether he/she/it wants to try the whole process again or not.

# 3 Special Requirements

This process only needs one special requirements which is the right file format. If the image, which the user wants to upload, does not fit the `PNG` or `JPEG` format, the upload is cancelled. 

# 4 Preconditions

No preconditions must be fulfilled.

# 5 Postconditions

(n/a)

# 6 Extension Points

One major extension for the future might be to allow an upload of other file formats than `PNG` or `JPEG`. Although most images fit one of these formats, there are some more image formats we could add support for.
