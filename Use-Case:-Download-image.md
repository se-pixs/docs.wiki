# 1 Download image

Downloading an image

## 1.1 Brief Description

After performing various actions in our application, the user should be able to download the manipulated image to his local file system.
Therefore, the process of downloading images has to be planned and implemented in our application.

# 2 Flow of Events

## 2.1 Basic Flow

- The has previously uploaded and manipulated an image.
- The user clicks on the start download button.
- The server provides the given files for the user and returns a download link.
- On success, the user starts downloading
- On failure, the user is shown an error message and can repeat the whole process again

### 2.1.1 Activity Diagram

![Download Image UCD](https://github.com/se-pixs/docs/blob/main/ucd/diagrams/ucd-activity_diagram_download.drawio.svg)

### 2.1.2 Mock-up

![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/6Preview.png)

### 2.1.3 Narrative

[link to .feature file](https://github.com/se-pixs/frontend/blob/main/features/download_image.feature)

## 2.2 Alternative Flows

All alternative activity flows are already described above. Only when the backend loses the image to download or the client loses connection to the server the action will not be successful.

# 3 Special Requirements

The requirements of "upload" and the given action have to be fulfilled. All actions have to be completed successfully.

# 4 Preconditions

The image has to exist on the server meaning the user has to have uploaded an image beforehand. 

# 5 Postconditions

(n/a)

# 6 Extension Points

One major extension for the future might be to allow a download of other file formats than `PNG` or `JPEG`. In this case, there could be a selection of various supported file formats.
