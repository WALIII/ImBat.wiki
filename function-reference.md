# Batch functions:


```
>> ImBat_BatchExtract; % Wrapper for all pre-processing. Contains ImBat_Start.m
```
```
>> ImBat_Start; % Wrapper for motion correction, and automated ROI extraction
```


***
Individual function reference
***



## Initial Extraction

```
>> FS_AV_Parse_batch; % converting .mov files to tif: 
```


## Pre-Processing

data that is currently contained in folder with the structure

[animal prefix][date of recording]

for example: 

za201003

to aggregate data for specific animals, run:

```
[ROI_Data] = ImBat_MultiDayAnalysis([animal prefix]);
```

% 1. ROI_Data
% 2. master_track_file
% 3. cell_registered_struct
% 4. aligned_data_struct


```
% Concatonate/Cluster data across days
[CombinedROI,ROI_Data] = ImBat_GroupCalcium(ROI_Data,cell_registered_struct,aligned_data_struct);

% repair z bat flight data:
ROI_Data = ImBat_RepairFlightData(ROI_Data);

% now, we have a restricted set for ROI_Data, now cluster the flights:
flightPaths = ImBat_GroupFlights(ROI_Data,'mtf',master_track_file,'dist',1.2);         % just the flights

```

### Within-day Analysis 