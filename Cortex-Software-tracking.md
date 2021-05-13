Manual cortex software tracking 


step 1: run in directly containing subfolders for each session:

```
>> c3d_BatchExtract
```

Step 2: Plotting:

```
>> [L1, L2] = ImBat_formatTracking(Markers);
>> figure(); plot3(L2(:,1),L2(:,2),L2(:,3));