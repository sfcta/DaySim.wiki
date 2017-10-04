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