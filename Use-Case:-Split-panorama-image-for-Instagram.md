# 1 Split panorama image for Instagram
Splitting up an image in landscape format into squarish Instagram compatible smaller images.

## 1.1 Brief Description
By calculating how an uploaded image in landscape format can be split into squarish images with an resolution of 1080x1080 pixels,
our platform offers the ability to create swipe through Instagram feed posts. It's the users incumbency to provide the information
how the image will be cropped by positioning a frame over the original image.

# 2. Flow of Events

## 2.1 Basic Flow
- an image is uploaded by the user
- the user chooses the "Ig pano split option"
- the user positions a frame with the calculated resolution over the original image
- the user confirms his actions by clicking a button
- a progress bar indicates the status of the then executed processing
- the backend will check weather the provided image is in a valid format
- if not so, the image will be converted into a valid file format (jpeg)
- if so, the original image will be sliced in accordance with the calculation executed by the backend into squarish smaller images
- the backend then creates an .zip archive containing the slices
- by clicking the download button the user is offered with the download of the .zip file

### 2.1.1 Activity Diagram
![Organization Application Activity Diagram](https://github.com/se-pixs/docs/blob/main/ucd/diagrams/ucd-activity_diagram_igpanosplit.drawio.svg)

### 2.1.2 Mock-up
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/1Start.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/2Dragging-Image.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/3Uploading.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/5.1Loading-Action-IG-pano-split.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/5Process.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/Preview-IG-pano-split.png)