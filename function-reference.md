# Batch functions:


```
>> ImBat_BatchExtract; % Wrapper for all pre-processing. Contains ImBat_Start.m. run in parent directory of data folders ( i.e. contains: za20190530, za20190529, za20190528 )

>> ImBat_Start; % Wrapper for motion correction, and automated ROI extraction

>> ImBat_FTP_Process; % use FTP to load one folder at a time. Must set RAID address
```


***
Individual function reference
***



## Initial Extraction

```
>> FS_AV_Parse_batch; % converting .mov files to tifs 
```


## Pre-Processing

data that is currently contained in folder with the structure

[animal prefix][date of recording]

for example: 

za201003

to aggregate data for specific animals, run:

```
[ROI_Data] = ImBat_MultiDayAnalysis([animal prefix]); % animal prefix could be: 'za'
```
This will create a folder called 'Processed' on your desktop. 


Next, Open the 'Processed' folder. Load in the following data:
```
% 1. ROI_Data
% 2. master_track_file
% 3. cell_registered_struct
% 4. aligned_data_struct
```

Run the Following functions to aggregate data across days:
```
% Concatonate/Cluster data across days
[CombinedROI,ROI_Data] = ImBat_GroupCalcium(ROI_Data,cell_registered_struct,aligned_data_struct);

% repair bat flight data ( important for z bats with bad tracking) :
ROI_Data = ImBat_RepairFlightData(ROI_Data);

% now, we have a restricted set for ROI_Data, now cluster the flights:
flightPaths = ImBat_GroupFlights(ROI_Data,'mtf',master_track_file,'dist',1.2);         % just the flights

```

### Within-day Analysis 