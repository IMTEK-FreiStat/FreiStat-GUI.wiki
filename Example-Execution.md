The following section shows an example execution for creating a sequence of two electrochemical methods (i.e. [chronoamperometry](https://github.com/IMTEK-FreiStat/FreiStat-Framework/wiki/Chronoamperometry) followed by [cyclic voltammetry](https://github.com/IMTEK-FreiStat/FreiStat-Framework/wiki/Cyclic-Voltammetry)).
  
## 1 Start Interface
After starting the interface, we see the following screen.  
  
<img src="https://github.com/IMTEK-FreiStat/FreiStat-GUI/raw/main/Wiki/Assets/Start_Screen.JPG" width="800">
  
## 2 Open Sequence Mode
We navigate in the `header` to the `sequence mode` by pressing the respective button. This opens the view of the sequence mode, as shown below.  
  
<img src="https://github.com/IMTEK-FreiStat/FreiStat-GUI/raw/main/Wiki/Assets/Sequence_Mode_Empty_Template.jpg" width="800">
  
## 3 Add Methods
Since the sequence is currently empty, we proceed by adding new methods. This is done by pressing `Add` and selecting the respective method.  
  
<img src="https://github.com/IMTEK-FreiStat/FreiStat-GUI/raw/main/Wiki/Assets/Sequence_Mode_Add.jpg" width="800">
  
In our example we first add a chronoamperometry method, followed by a cyclic voltammetry method.
  
<img src="https://github.com/IMTEK-FreiStat/FreiStat-GUI/raw/main/Wiki/Assets/Sequence_Mode_Empty_Methods.jpg" width="800">
  
## 4 Configuring the templates
Since our methods are still empty (indicated by `Template : Undefined`), we need to configure them. This is done by clicking on a method. If the method is highlighted in orange, the method is ready for configuration. On the right sight we can now configure the experiment setting for this specific method. If the experiment parameters are adjusted, we save the template by pressing the `save-button`.
  
Note: The save button for the method within the sequence is indicated by the arrow pointing towards the hard drive (**NO "S" Indicator**). The "S" Indicator is used to save the whole sequence.
  
After we filled in all the parameters for both sequences, we should end up with something like this.
  
<img src="https://github.com/IMTEK-FreiStat/FreiStat-GUI/raw/main/Wiki/Assets/Sequence_Mode_Example_Sequence.jpg" width="800">
  
## 5 Save sequence and start experiment
In the last step, the sequence needs to be saved, by pressing the `save-button` for the sequence (**WITH "S" Indicator**).
  
<img src="https://github.com/IMTEK-FreiStat/FreiStat-GUI/raw/main/Wiki/Assets/Sequence_Mode_Sequence_Saved.jpg" width="800">
  
The right sight should now show the information about the sequence, as well as the methods inside the sequence. As a last step we start the experiment by pressing the `start-button` in the header.
