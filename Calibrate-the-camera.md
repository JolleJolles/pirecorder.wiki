**Running the calibrate function**

The next step is to get the camera in optimal position for sharp and rightly positioned recordings. This is where the picamera `Calibrate` class comes in. When pirecorder is installed, its calibrate functionality can be directly called from the command line:

```
calibrate
```

To run the calibrate function from within python use:

```
import pirecorder
pirecorder.Calibrate()
```

The calibrate class uses [OpenCV](http://opencv.org) to display a live video stream. This makes it a bit slower than other methods but has the benefit that it is possible to draw on a frame of the video stream, which is used to help position the camera, zoom in on part of the video, and draw a region of interest.

The calibrate function works interactively and responds to the following keypresses (further explained below):
- `f`-key: go to fullscreen and back to a windowed video stream
- `c`-key: display/hide a cross across the screen
- `d`-key: to draw a rectangular area on the video
- `s`-key: to save the drawn rectangular area
- `e`-key: to erase the drawn rectangular area
- `z`-key: zoom in to the section of the video inside the rectangular area
- `esc`-key: to exit the drawing functionality, the zoom window, and the calibrate function completely

**Adjusting the stream settings**

When you run this command, a window with a live stream of the camera will open. You can make the video fullscreen and go back to a video in a window by pressing the `f` key. 

[two images side by side here that show window and fullscreen]

You can change the video size of the window using the `vidsize` parameter. By default the video stream will have a framerate of 8fps. You can increase or decrease this with the `framerate` parameter. To flip the video up-side-down you can use the `rotation` parameter. For example, to show a videostream with a window 50% the size of the raspberry pi resolution, with a framerate of 4fps, and up-side down:

```
pirecorder.Calibrate(vidsize=0.5, framerate=4, rotation=180)
```

**Positioning the camera**
With the calibrate functionality you can display (and subsequently hide) a white cross over the video with the `c` key to help accurately position the camera.

[image here of the video stream with cross]

**Selecting the roi**
To create the region of interest (roi) that should be used for recording enter the `d` key. Now when you click the mouse anywhere on the screen, a red rectangle will be drawn. As long as you hold the mouse you can move freely, so as soon as you are happy with the region selected, release the mouse. To readjust simply redraw by clicking and releasing the mouse again. When you want to store the rectangular area as the roi for recordings press the `s` key.

Note: The calibrate class also works on non-raspberry pi systems and will automatically determine the right settings based on the system it detects.