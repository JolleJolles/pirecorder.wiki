The below steps will guide you through some basic settings to get your raspberry pi setup for working with the raspberry pi camera and `pirecorder`. For many users these steps are not needed, but they are shown for completeness for beginners.

**1. Start up your raspberry pi**
This guide presumes you have a raspberry pi with working version of Raspbian that is powered on with direct access (screen+keyboard+mouse) or VNC. SSH is also an option but then no direct view of the camera is possible, so is only recommended after initial setting up and calibration of the camera.

**2. Update your raspberry pi**

Let's make sure that your raspberry pi is fully up to date. Open a terminal window and enter:

```
sudo apt-get update && sudo apt-get upgrade
```

**3. Enable and test the camera**

If you haven't set up your raspberry pi camera yet, make sure your raspberry pi is turned off. Now connect one part of the ribbon cable to the camera and the other end to the raspberry pi by pulling up on the edges of the plastic clip of the camera module port and sliding in the ribbon cable, making sure the cable is the right way around. 

Turn on your raspberry pi, go to the main menu and open the Raspberry Pi Configuration tool. Select the Interfaces tab and ensure that the camera is enabled. You can test the camera quickly by entering the command `raspistill -t 0 -k` in a terminal window. To exit again, press `ctrl+c`.

**4. Setup python for working with the camera**

*PiRecorder* uses Python, which comes pre-installed with Raspbian any raspberry pi. To check your python version simply enter `python --version' in a terminal window. We need to update some python development tools for the raspberry pi camera to work properly. To do this simply open a terminal window and enter:

```
sudo apt-get install python-setuptools python-dev build-essential libpq-dev
```