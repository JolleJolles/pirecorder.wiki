1. To load *PiRecorder*, simply start your python instance, such as by entering `python` in the terminal, and then within Python enter `import pirecorder`.

2. The main functionality of the PiRecorder package is the Recorder class (`pirecorder.Recorder()`). It is important to consider that the first time this class is run, it will create a setup directory in the user's home directory with a default configuration file. To do this, simply enter:

    `PiRec = pirecorder.Recorder()`

    Remember that the Recorder functionality is a class instance and therefore needs to be stored as a variable. I chose the variable name `PiRec` above as an example, but any variable is fine as long as you are consistent in using it.

3. All commands and output after creating your Recorder instance will be stored in a log file ('~/setup/pirecorder.log') in the setup directory with a timestamp so it is easy to go through all recordings you did back in time.

4. Before continuing, first carefully read the documentation for the Recorder class to understand the wide range of possible settings:

    `print(pirecorder.Recorder._doc_)`