Please follow the steps below to estimate a DaySim model on Geary:

### 1. Open DaySim in Visual Studio

Double-click on D:\Code\DaySim\DaySim.sln

### 2. Update model name in properties file

The estimation properties file is D:\ABM_Transfer\sfcta_estimation.properties. Open it and update EstimationModel, OutputAlogitDataPath, and OutputAlogitControlPath properties. For example, if you would like to estimate the "WorkTourModeModel".
```
EstimationModel=WorkTourModeModel
OutputAlogitDataPath=WorkTourModeModel1.dat
OutputAlogitControlPath=WorkTourModeModel1.alo
```

The exact model name itself can be found in DaySim code for relevant model. For example, see the CHOICE_MODEL_NAME variable definition in DaySim.ChoiceModels.Default.Models.WorkTourModeModel.cs in Visual Studio.

### 3. Run DaySim in estimation mode
Once the estimation properties file has been updated, simply run DaySim from Visual Studio by clicking on "> Start" in the top menu bar. DaySim run is setup in D:\ABM_Transfer\TestRun. "inputs" folder has all the inputs (see the properties file for exact locations for each of the inputs). "inputs\coefficients" has all the coefficient\F12 files.

Running DaySim in estimation mode could take 10-15 minutes. Once that is done, there will be a new *.dat and *.alo file in D:\ABM_Transfer\TestRun\estimation.

### 4. Run ALOGIT estimation
The *.alo file contains estimation instructions for ALOGIT. Open ALOGIT (Window Start Button -> AlogShell). Within ALOGIT, open the *.alo file created by DaySim and click on ">/Run Alogit (F9)" button in top menu bar. This creates a new coefficient/F12 file for the chosen model.