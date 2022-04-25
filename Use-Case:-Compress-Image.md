# 1 Compress Image
Compress an Image to reduce filesize.


## 1.1 Brief Description
Compressing an image by converting it into a format that implements lossless compression and therefore keep the original quality.
Or the user provides a value that represents the output filesize in percent by adjusting a slider. A lossy compression/conversion outputs a JPEG file.


# 2 Flow of Events
## 2.1 Basic Flow
- The user uploads an image
- The user chooses between lossy or lossless compression
- If lossy, the user provides a percent value that in relation to the input filesize indicates the output filesize (live preview?)
- The user submits his changes
- A progressbar is displayed while the server executes the compression/conversion
- On success, after the progressbar disappears, the user can download the image



### 2.1.1 Activity Diagram
![Organization Application Activity Diagram](https://github.com/se-pixs/docs/blob/main/ucd/diagrams/ucd-activity_diagram_compress_image.drawio.svg)

### 2.1.2 Mock-up
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/1Start.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/2Dragging-Image.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/3Uploading.png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/Loading-Action-Compressing%20(1).png)
![Create Operation Form Wireframe](https://github.com/se-pixs/docs/blob/main/ucd/wireframe/5Process.png)

https://github.com/se-pixs/docs/blob/main/ucd/wireframe/Loading-Action-Compressing%20(1).png

### 2.1.3 Narrative

## 2.2 Alternative Flows
If the execution fails the user is presented with an infotext that tells why it could not be performed successfully.

# 3 Special Requirements
So far we are not aware of special prerequisites concerning this feature. 

# 4 Preconditions
The user has uploaded an image in a valid format (JPEG/PNG).

# 5 Postconditions
- If the execution was successful
-- After the user has downloaded the image or the elapsed time after a successful execution reaches a given threshold, the input and the output image is deleted from the server

# 6 Extension Points

An extension would be to support other file formats than `PNG` or `JPEG`.
