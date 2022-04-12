# 1 Split panorama image for Instagram
Splitting up an image in landscape format into squarish Instagram compatible smaller images.

## 1.1 Brief Description
By calculating how an uploaded image in landscape format can be split into squarish images with an resolution of 1080x1080 pixels,
our platform offers the ability to create swipe through Instagram feed posts. It's the users incumbency to provide the information
how the image will be cropped by positioning a frame over the original image.

# 2. Flow of Events

## 2.1 Basic Flow
- an image is uploaded by the user
- the user chooses the "Instagram panorama split action"
- the user positions a frame with the calculated resolution over the original image
- the user confirms his actions by clicking a button
- a progress bar indicates the status of the then executed processing
- the backend will check weather the provided image is in a valid format
- if not so, the image will be converted into a valid file format (jpeg)
- if so, the original image will be sliced in accordance with the calculation executed by the backend into squarish smaller images
- the backend then creates an .zip archive containing all slices
- by clicking the download button the user is offered with the download of the .zip file

### 2.1.1 Activity Diagram
![Organization Application Activity Diagram](https://github.com/se-pixs/docs/blob/main/ucd/diagrams/ucd-activity_diagram_igpanosplit.drawio.svg)

### 2.1.2 Mock-up
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/1Start.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/2Dragging-Image.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/3Uploading.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/4.7Loading-Action-IG-pano-split.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/5Process.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/Preview-IG-pano-split.png)

### 2.1.3 Narrative
[Link to `.feature` file](https://github.com/se-pixs/frontend/blob/main/features/ig_pano_split.feature)

## 2.2 Alternative Flows

All alternative activity flows are already described above. If an error occurred during the execution of the action convert image to low poly art, the action will be aborted and the error will be logged by the backend for further analysis.

# 3 Special Requirements

This process only needs one special requirements which is an already uploaded image in either `PNG` or `JPEG` file format. Otherwise the action will not be executed.

# 4 Preconditions

In order to use the Instagram panorama split action the user must upload an image.

# 5 Postconditions

(n/a)

# 6 Extension Points

Because the action Instagram panorama split is an image editing action itself, the only extension would be to support other file formats than `PNG` or `JPEG`.