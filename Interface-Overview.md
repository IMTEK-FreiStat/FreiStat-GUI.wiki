# General
The graphical user interface consists of main window, which is separated into different sections, as shown in the picture below.

<img src="https://github.com/IMTEK-FreiStat/FreiStat-GUI/raw/main/Wiki/Assets/Interface_Overview.jpg" width="800">

# Core features
The top of the interface provides the main features of the GUI. These include a `Ribbon` as well as a `Header`, which contains the main features, experiment control, as well as an info box.

## Ribbon
### File
In the file tab are several options which are separated into three sections:
- Template management
- Preferences
- Exit
 
#### Template management 
The GUI saves all templates which are created for the electrochemical methods in an external file. This allows the user to access them again after closing the software, as well as re-using the templates on another computer.
  
Default location of the `backup` containing all created templates:  
```
installation_path_to_FreiStat-GUI/Python/FreiStat_GUI/backup/
```
  
With the `save as` option in the ribbon, the `backup` file can be exported to an arbitrary location.
  
#### Preferences
The preferences button allows access to the option window, where all general features can be adjusted.  
For further information see [[here|Preferences]].
  
### Help
Gives general information about the GUI and its features.
  
## Header
### Live Feed
The `Live Feed` button opens a graph in which the currently executed experiment is shown. If no experiment is running, the button is grayed out.
  
### Single mode
Opens the overview to execute a electrochemical method in the single mode ([[see here|Single Mode]]).
  
### Sequence mode
Opens the overview to execute a sequence of electrochemical methods in the sequence mode ([[see here|Sequence Mode]]).
  
### Experiment Control
Contains a `start-button` and `stop-button` to start and stop an experiment. If no templates are saved ([[see here|Templates]]) the start button is grayed out. If no experiment is running the stop button is grayed out.
  
### Info Box
The info box consists of a text box displaying the status of the GUI and framework. Below this, a progress bar displays the estimated time required for executing the running experiment.  

# Sub features
The sub feature area of the interface provides additional functionalities for the [[single mode|Single Mode]] and [[sequence mode|Sequence Mode]].

# Working area
The working area in the center of the GUI is used to display different information. While creating a template the configuration is done in this window, if an experiment is running the measurement results are plotted in this window.
  
# User feedback
The user feedback area has two different functions, listing the accessible templates which are saved in the backup-file and displaying the setting of the currently loaded electrochemical method.
  
# Experiment output
The experiment output consists out of two tabs. The `Terminal` provides beside the measurement results also general information about system processes, error messages and more. The `Plots` window is only supported in sequence mode and provides an overview over the results of the different electrochemical methods in the executed sequence.
  
