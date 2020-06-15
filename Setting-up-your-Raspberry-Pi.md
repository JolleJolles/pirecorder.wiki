The below steps will guide you through setting up your raspberry pi to get `pirecorder` up and running. In most user cases, this should only be a few minutes of work, but extra detail is provided for complete beginners.

This guide presumes you have a raspberry pi with working version of Raspbian that is powered on with direct access (screen+keyboard+mouse) or VNC. SSH is also an option but then no direct view of the camera is possible, so is only recommended after initial setting up and calibration of the camera.

**Update your raspberry pi**

Let's first make sure that your raspberry pi is fully up to date. Open a terminal window and enter:

```
sudo apt-get update && sudo apt-get upgrade
```

**Test the camera**

If you haven't set up your raspberry pi camera yet, make sure your raspberry pi is turned off. Now connect one part of the ribbon cable to the camera and the other end to the raspberry pi by pulling up on the edges of the plastic clip of the camera module port and sliding in the ribbon cable, making sure the cable is the right way around. 

Turn on your raspberry pi, go to the main menu and open the Raspberry Pi Configuration tool. Select the Interfaces tab and ensure that the camera is enabled. You can test the camera quickly by entering the command `raspistill -t 0 -k` in a terminal window. To exit again, press `ctrl+c`.

**Setup python for working with the camera**

*PiRecorder* uses Python, which comes pre-installed with Raspbian any raspberry pi. To check your python version simply enter `python --version' in a terminal window. We need to update some python development tools for the raspberry pi camera to work properly. To do this simply open a terminal window and enter:

```
sudo apt-get install python-setuptools python-dev build-essential libpq-dev
```

**Create a virtual environment**

When you start working with Python, it is great practice to create isolated Python environments to work on your specific projects. The standard python environment is used by a large number of system scripts and therefore best to leave alone. I therefore strongly suggest to create a so-called virtual python environment. 

First we need to install the virtual environments. To do so type in:

```
pip3 install virtualenv virtualenvwrapper
nano ~/.bashrc
```

Now append the following lines to the bottom of the file:

```
#Virtualenvwrapper settings:
export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python3
export WORKON_HOME=$HOME/.virtualenvs
export VIRTUALENVWRAPPER_VIRTUALENV=/usr/local/bin/virtualenv
source /usr/local/bin/virtualenvwrapper.s
export VIRTUALENVWRAPPER_ENV_BIN_DIR=bin
```

Reload the file
```
source ~/.bashrc
```

Now you can create separate virtual environments with the command:
```
mkvirtualenv NAME
```

where NAME is the name you want to give to your virtual environment. Each virtual environment will have their own install python packages, which can be checked with `pip freeze`.

**Install pirecorder and dependencies**
It is very easy to install pirecorder with pip. First of all, make sure you are in the desired virtual environment, if you have one (e.g. `workon MYENV`). Then simply enter:

```
pip install pirecorder
``` 

This will also install the majority of dependencies, which include `pandas`, `numpy`, and my `pythutils` package [link](https://github.com/JolleJolles/pythutils). One of the main dependencies, `picamera` should already be installed by default. If it is not, follow the simple steps [here](https://picamera.readthedocs.io/en/release-1.13/install.html). `opencv` is a dependency that needs to be manually installed. Follow my 5min guide for Mac, ubuntu and raspberry pi [here](https://github.com/JolleJolles/pirecorder/wiki/Install-OpenCV-for-Python-on-Mac,-Ubuntu,-Raspberry-Pi).

If you plan on using the converter functionality then you will additionally need to install `ffmpeg`. Follow my guide for installing ffmpeg on Mac OSX [here](https://github.com/JolleJolles/pirecorder/wiki/Installing-ffmpeg-on-Mac-OS-X) and on raspberry pi [here](https://github.com/JolleJolles/pirecorder/wiki/Installing-ffmpeg-on-Raspberry-Pi-with-h264-support).

You should now be fully set up and have pirecorder working. To test it, open a terminal window and enter

```
python3 -c "import pirecorder"
```

Great! Let's now move on to [using pirecorder for the first time](https://github.com/JolleJolles/pirecorder/wiki/Using-pirecorder-for-the-first-time).