1. Let's first make sure that your rpi is fully up to date. Open a terminal window and enter:

    `sudo apt-get update && sudo apt-get upgrade`.

2. If you haven't set up your rpi camera yet, connect it to your rpi and position it in the right orientation. Now open a video stream to further improve its positioning by entering `raspistill -t 0 -k` in a terminal window. When you are happy enter `ctrl+c` to close the video stream window. For this step to work you will need to have video access to the pi, which is possible either via hdmi connection or with VNC viewer connection.

3. *PiRecorder* uses Python, which is pre-installed on any rpi. To check your python version simply enter `python --version' in a terminal window. There are two major versions of python: 2.7 and 3.x. It is recommended to use Python3 from now on, which, if not your native version (shown using above command) you can start with 'python3'. We need to update some python development tools for the picamera to work properly. To do this simply open a terminal window and enter:

    `sudo apt-get install python-setuptools python-dev build-essential libpq-dev`

4. When you start working with Python, it is great practice to create isolated Python environments to work on your specific projects. The standard python environment is used by a large number of system scripts and therefore best to leave alone. I therefore strongly suggest to create a so-called virtual python environment. Follow my specific guide [here](http://jollejolles.com/installing-virtual-python-environments/).