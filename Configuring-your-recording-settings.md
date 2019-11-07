1. To start configuring the recording settings, I suggest to first have a look at the defaults. You can do this either by opening the *pirecorder.conf* in the setup directory or by entering `print(PiRec.config)` within Python after starting a Recorder instance (as explained [here](https://github.com/JolleJolles/pirecorder/wiki/Using-PiRecorder-for-the-first-time).

2. To change and store the recording parameters use the `set_config` method with any of the variables you wish to store. For the details of the parameters: `print(pirecorder.Recorder._doc_)`

3. The first parameter you may want to change is the recording directory. Default this is a folder called `recordings` in the home directory of the rpi. If you want to change this simply change the `recdir` parameter, such as `PiRec.set_config(recdir = "videos")`. If this directory does not exist yet it will be automatically created. Make sure not to have spaces in the folder name. When `recdir` is left empty recordings will be stored in the home directory.

    It is also possible to store recordings on an external drive or a NAS drive connected to the network of the rpi. To do so simply add the folder where the external drive is mounted to the `recdir` parameter. When this folder is named "NAS", *PiRecorder* will automatically check if it is linked to a mounted drive and if not, store the media the home directory instead. Therefore make sure that your NAS drive has been correctly mounted.

4. The next potential parameters you may wish to change are the label used in the recording filenames (`label`) and the type of recording (`rectype`), i.e. a single image (`img`), a sequence of images (`imgseq`), a single video (`vid`), or a sequence of videos (`vidseq`). To for example change the label to "test, and the recording type to a single video we can simply run the command: `PiRec.set_config(label = "test", rectype = "vid")`.

5. One can change a wide variety of image and video parameters in a similar way using the `set_config` function, such as the `brightness`, `saturation`, `sharpness`, `dimensions`, `vidduration`, and `viddims` among many others. For an overview of the parameters that can be set, what they do, and how to set them see the Recorder documentation `print(pirecorder.Recorder._doc_)`.

4. Let's continue configuring the recordings by taking a single image to get the right light levels, color, and file size for the camera configuration. We will start by using the defaults but use "img" as the rectype and "testimg" for the label:

    `PiRec.set_config(label = "testimg", rectype = "img")`

    Camera light levels depend on the following parameters: `brightness`,`iso`,`contrast`, and `compensation`. So play with these parameters until the image has the desired light levels.

    To set the saturation use the `saturation` parameter and enter a value between -100 and 100.

    You can also see if the file size of the image is as desired and further tweak this by playing with the `imgdims` and `imgquality` settings.

    If your recording is upside down simple change the `rotation` parameter from `0` to `180`.

    When you are happy with your chosen settings and have stored these with the `set_config` command, these settings will be used for all future recordings for that configuration file. 

5. The Recorder class automatically stores the configuration of your recording settings in the `setup/pirecorder.conf` file, but it is possible to work with multiple different configuration files. Simple enter your configuration file as `configfile` parameter when initiating the Recorder instance. For example, to create a separate configuration file for recording in infrared:

    `PiRec = picamera.Recorder(configfile = 'rec_ir.conf')`

6. In many cases you may wish to record in color. To automatically set the white balance of the camera and store those parameters we can use the `set_gains` method. This function will open the camera for 10 seconds and automatically determine the optimal parameters to get a perfect color recording. To run this function simply enter:

    `PiRec.set_gains()`

    This is an optional setting and defaults will otherwise be used that should be okay in most cases or not used at all in the case of recording in black and white.

7. Next we can also optionally set the right region of interest of the camera that should be used for recording, such as when only wanting to film part of the field of view of the camera to save storage space. To do so simply run:

    `PiRec.set_roi()`

    This will open a video stream of the rpi camera linked to the resolution set with the Recorder class. Now use your mouse to drag a rectangular area for your region of interest and enter `s` to store its coordinates. If you made a mistake simply enter `e`, or to exit this function enter `esc`.

8. When wanting to change the dimensions of the recording, i.e. by using `imgdims` or `viddims`, keep in mind the maximum resolutions capable of your rpi camera, otherwise an error message will be shown.

9. When recording video (`rectype = "vid"`) make sure that the `vidduration` parameter is additionally set correctly (in seconds).

10. When recording an image sequence (`rectype = "imgseq"`) make sure that you set the time delay between subsequent images (`imgwait`, minimally 0.5s) and either the number of images that you wish to take (`imgnr`) or the total time duration over which you want to take images (`imgtime`).

    The minimum of imgnr and the calculated number of images based on `imgwait` and `imgtime` will be selected. For example, if one wishes to specifically record 100 images 10.0s after one another, one would use the settings:`imgwait=10` `imgnr=100` and `imgtime=9999`, or if one wishes to record images every 0.5s for 10 hours irrespective of their total number one would use: `imgwait=0.5` `imgnr=999999` `imgtime=36000`.

11. To record in low light conditions, the `shutterspeed` parameter should be set (in microseconds). When recording something that moves with considerable speed, motion blur becomes clearly visible in the case a shutter speed of 50000+ is used. Tracking might still be possible in some cases, such as using blob detection. However, tracking barcodes or other methods that use details of the object, motion blur will likely result in failure.

    It is important to note that the frames recorded each second (FPS) will be automatically adapted to accomodate the shutter speed. For example, a shutter speed of 200000 is equivalent to 1/5th of a second and so a maximum fps of 5 would be possible and will therefore be set automatically.