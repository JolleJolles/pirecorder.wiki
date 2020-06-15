Okay so you got your raspberry pi up and running and fully setup (if not, follow the previous guide [here](https://github.com/JolleJolles/pirecorder/wiki/Setting-up-your-Raspberry-Pi)). Let's now install `pirecorder`. 

The simple explanation is `pip install pirecorder`! A more detailed explanation can be found below:

**1. Create a virtual environment**

When you start working with Python, it is great practice to create isolated Python environments to work on your specific projects. The standard python environment is used by a large number of system scripts and therefore best to leave alone. I therefore strongly suggest to start by creating a virtual python environment and install pirecorder there.  

First we need to install the virtual environment modules. I recommend to use `virtualenv`. To install this module and the necessary wrapper module type in:

```
pip3 install virtualenv virtualenvwrapper
```

To get it to work easily on the command line, edit the file .bashrc (`nano ~/.bashrc`) and append the following lines to the bottom of the file:

```
#Virtualenvwrapper settings:
export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python3
export WORKON_HOME=$HOME/.virtualenvs
export VIRTUALENVWRAPPER_VIRTUALENV=/usr/local/bin/virtualenv
source /usr/local/bin/virtualenvwrapper.s
export VIRTUALENVWRAPPER_ENV_BIN_DIR=bin
```

Exit the file (`ctrl+x`, then `y`, and `Enter`). Now reload the file to make the changes come into effect:

```
source ~/.bashrc
```

Now we can simply create a virtual environment with the command:

```
mkvirtualenv NAME
```

where NAME is the name you want to give to your virtual environment. Each virtual environment will have their own install python packages, which can be checked with `pip freeze`.

**2. Install pirecorder and dependencies**
It is very easy to install pirecorder with pip. First of all, make sure you are in the desired virtual environment, if you have one (e.g. `workon MYENV`). Then simply enter:

```
pip install pirecorder
``` 

This will also install the majority of dependencies, which include `pandas`, `numpy`, and my `pythutils` package [link](https://github.com/JolleJolles/pythutils). One of the main dependencies, `picamera` should already be installed by default. If it is not, follow the simple steps [here](https://picamera.readthedocs.io/en/release-1.13/install.html). `opencv` is a dependency that needs to be manually installed. Follow my 5min guide for Mac, ubuntu and raspberry pi [here](https://github.com/JolleJolles/pirecorder/wiki/Install-OpenCV-for-Python-on-Mac,-Ubuntu,-Raspberry-Pi).

If you plan on using the converter functionality then you will additionally need to install `ffmpeg`. Follow my guide for installing ffmpeg on Mac OSX [here](https://github.com/JolleJolles/pirecorder/wiki/Installing-ffmpeg-on-Mac-OS-X) and on raspberry pi [here](https://github.com/JolleJolles/pirecorder/wiki/Installing-ffmpeg-on-Raspberry-Pi-with-h264-support).

You should now be fully set up and have pirecorder working. To test it, open a terminal window and type in `python3` to enter python, and then import the pirecorder module:

```python
import pirecorder
```

If you don't get any message, pirecorder is installed succesfully.

**3. Run pirecorder for the first time**

The main functionality of the pirecorder package is the PiRecorder class (`pirecorder.PiRecorder()`). The first time `PiRecorder` is run, it will create a `setup` directory in the user's home directory with the default configuration file that will be used as the basis for future recordings. To initiate the PiRecorder class simply enter:

```python
Rec = pirecorder.PiRecorder()
```

Remember that the PiRecorder functionality is a class instance and therefore needs to be stored as a variable. Above we used the variable name `Rec`, but any variable is fine as long as you are consistent in using it.

To make it is easy to see what recordings you did back in time, all commands and output created with the PiRecorder instance will be stored in a log file in the setup directory with a date and time stamp (default location: `~/setup/pirecorder.log`). 

The PiRecorder class comes with detailed documentation, which can be easily called from within Python with `print(Rec.__doc__)` (or the variable name you chose). It is displayed below in full.

**PiRecorder documentation**
```
Recorder class for setting up the rpi for controlled image & video recording

    Parameters
    ----------
    recdir : str, default = "pirecorder/recordings"
        The directory where media will be stored. Default is "recordings". If
        different, a folder with name corresponding to location will be created
        inside the home directory. If no name is provided (""), the files are
        stored in the home directory. If "NAS" is provided it will additionally
        check if the folder links to a mounted drive.
    label : str, default = "test"
        Label for associating with the recording and stored in the filenames.
    rectype : ["img", "imgseq", "vid", "vidseq"], default = "img"
        Recording type, either a single image or video or a sequence of images
        or videos.

    Config settings
    ---------------
    rotation : int, default = 0
        Custom rotation specific to the Raspberry Pi, should be either 0 or 180.
    brighttune : int, default = 0
        A rpi-specific brightness compensation factor to standardize light levels
        across multiple rpi's, an integer between -10 and 10.
    roi : tuple, default = None
        Region of interest to be used for recording. Consists of coordinates of
        topleft and bottom right coordinate of a rectangular area encompassing
        the region of interest. Can be set with the set_roi() method.
    gains : tuple, default = (1.0, 2.5)
        Custom gains specific to the Raspberry PI to set the colorspace. The
        gains for an ideal white balance can be automatically set with the
        get_gains() method.

    brightness : int, default = 45
        The brightness level of the camera, an integer value between 0 and 100.
    contrast : int, default = 20
        The image contrast, an integer value between 0 and 100.
    saturation : int, default -100
        The color saturation level of the image, an integer value between -100
        and 100.
    iso : int, default = 200
        The camera ISO value, an integer value in sequence [200,400,800,1600].
        Higher values are more light sensitive but have higher gain.
    sharpness : int, default = 50
        The sharpness of the camera, an integer value between -100 and 100.
    compensation : int, default = 0
        Camera lighting compensation. Ranges between 0 and 20. Compensation
        artificially adds extra light to the image.
    shutterspeed : int, detault = 10000
        Shutter speed of the camera in microseconds, i.e. the default of 10000
        is equivalent to 1/100th of a second. A longer shutterspeed will result
        in a brighter image but more motion blur. Important: the framerate of
        the camera will be adjusted based on the shutterspeed. At shutter-
        speeds above ~ 0.2s this results in increasingly longer waiting times
        between images so a standard imgwait time should be chosen that is 6+
        times more than the shutterspeed. For example, for a shutterspeed of
        300000 imgwait should be > 1.8s.
    imgdims : tuple, default = (2592, 1944)
        The resolution of the images to be taken in pixels. The default is the
        max resolution that does not return an error for this mode for the v1.5
        rpi camera. Note that rpi camera v2 has a much higher maximum resolution
        of 3280 x 2464.
    viddims : tuple, default = (1640,1232)
        The resolution of the videos to be taken in pixels. The default is the
        max resolution that does not return an error for this mode.
    imgfps : int, default = 1
        The framerate for recording images. Will be set automatically based on
        the imgwait setting so should not be set by user.
    vidfps : int, default = 24
        The framerate for recording video.
    imgwait : float, default = 5.0
    	The delay between subsequent images in seconds. When a delay is provided
      	that is less than ~x5 the shutterspeed, the camera processing time will
        take more time than the provided imgwait parameter and so images are
        taken immideately one after the other. To take a sequence of images at
        the exact right delay interval the imgwait parameter should be at least
        5x the shutterspeed (e.g. shutterspeed of 400ms needs imgwait of 2s).
    imgnr : int, default = 12
        The number of images that should be taken. When this number is reached,
        the recorder will automatically terminate.
    imgtime : integer, default = 60
        The time in seconds during which images should be taken. The minimum of
        a) imgnr and b) nr of images based on imgwait and imgtime will be
        selected.
    imgquality : int, default = 50
        Specifies the quality that the jpeg encoder should attempt to maintain.
        Use values between 1 and 100, where higher values are higher quality.
    vidduration : int, default = 10
        Duration of video recording in seconds.
    viddelay : int, default = 0
        Extra recording time in seconds that will be added to vidduration. Its
        use is for filming acclimatisation time that can then easily be cropped
        for tracking.
    vidquality : int, default = 11
        Specifies the quality that the h264 encoder should attempt to maintain.
        Use values between 10 and 40, where 10 is extremely high quality, and
        40 is extremely low.

    Output
    -------
    Either one or multiple .h264 or .jpg files. All files are automatically
    named according to the label, the host name, date, time and potentially
    session number or count nr, e.g.
    - single image: 'pilot_180312_PI13_101300.jpg
    - multiple images: 'pilot_180312_PI13_img00231_101300.jpg
    - video: 'pilot_180312_PI13_S01_101300.h264

    Returns
    -------
    self : class
        Recorder class instance
```