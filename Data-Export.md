The FreiStat framework will create two folders (`Persistent_Data_Objects` and `Measurements`) in the same location as the executing Python file. These folders are then used to store `Persistent Data Objects` and `Measurement results` respectively.
  
The folder structure is thereby identical for both folders:  
- Persistent_Data_Objects\YY_MM_DD\HH_MM_SS\
- Measurements\YY_MM_DD\HH_MM_SS\
  
During the experiment, the measurement results are saved as `Persistent_Data_Objects` in the respective folder. This allows for a recovery of the data using the `Data Recovery` tool if the experiment is terminated.  
After the experiment is done, the start-function of the facade class returns a string (`strExportpath`) containing the path to the location of the stored .csv-file results. In this folder, the measurement results, as well as the measurement settings are saved as .csv-files.