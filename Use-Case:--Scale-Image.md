# 1 Compress Image
Reduce or increase the resolution of an image.

## 1.1 Brief Description
The image is scaled to a resolution that is provided by the user. If the resolution entered by the user is higher than the resolution of the uploaded image an upscaling action will be performed. If the resolution provided by the user is lower than the resolution of the uploaded image a downscale action will be performed.


# 2 Flow of Events
## 2.1 Basic Flow
- The user uploads an image
- The user enters the desired resolution
- The user submits his changes
- A progressbar appears while the server executes the task
- On success, after the progressbar disappears, the user can download the image



### 2.1.1 Activity Diagram
![Organization Application Activity Diagram](https://github.com/se-pixs/docs/blob/main/ucd/diagrams/ucd-activity_diagram_scale_image.drawio.svg)

### 2.1.2 Mock-up
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/1Start.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/2Dragging-Image.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/3Uploading.png)
![Create Operation Form Wireframe]()
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/5Process.png)


### 2.1.3 Narrative
n/a

## 2.2 Alternative Flows
If the execution fails the user is presented with an info text that tells why it could not be performed successfully.

# 3 Special Requirements
So far we are not aware of special prerequisites concerning this feature. 

# 4 Preconditions
The user has uploaded an image in a valid format (JPEG/PNG).

# 5 Postconditions
*If the execution was successful*:
After the user has downloaded the image or the elapsed time after a successful execution reaches a given threshold, the input and the output image is deleted from the server

# 6 Extension Points

An extension would be to support other file formats than `PNG` or `JPEG`.
