# Cross-day or -session cell alignment alignment

Find the main function at https://github.com/bahanonu/calciumImagingAnalysis/blob/master/classification/matchObjBtwnTrials.m.

## Usage

The below commands in MATLAB can be used to align sessions across days.

```Matlab
% Create input images, cell array of [x y nCells] matrices
inputImages = {day1Images,day2Images,day3Images};

% options to change
opts.maxDistance = 5; % distance in pixels between centroids for them to be grouped
opts.trialToAlign = 1; % which session to start alignment on
opts.nCorrections = 1; %number of rounds to register session cell maps.
opts.RegisTypeFinal = 2 % 3 = rotation/translation and iso scaling; 2 = rotation/translation, no iso scaling

% Run alignment code
[alignmentStruct] = matchObjBtwnTrials(inputImages,'options',opts);

% Global IDs is a matrix of [globalID sessionID]
% Each (globalID, sessionID) pair gives the within session ID for that particular global ID
globalIDs = alignmentStruct.globalIDs;
```

In certain cases, you want to run analysis on the registered images, see below.
```Matlab
% Get registered images, cell array of [x y nCells] matrices
registeredImagesCell = alignmentStruct.inputImages;
% Get registered cell maps, cell array of [x y] matrices
registeredCellmaps = alignmentStruct.objectMapTurboreg;

% OR another method below.

% Get the registration coordinates
globalRegCoords = alignmentStruct.registrationCoords;
globalRegCoords = globalRegCoords{folderNo};

% Re-register input images for particular imaging session for later analysis.
for iterationNo = 1:length(globalRegCoords)
	fn=fieldnames(globalRegCoords{iterationNo});
	for i=1:length(fn)
		localCoords = globalRegCoords{iterationNo}.(fn{i});
		[inputImages, localCoords] = turboregMovie(inputImages,'precomputedRegistrationCooords',localCoords);
	end
end
```

# Example output
## Original, no correction
![2017_05_02_p545_m121_p215_raw](https://cloud.githubusercontent.com/assets/5241605/25643108/9bcfccda-2f52-11e7-8514-31968752bd95.gif)

## Biafra's registration algorithm
I use color as an indication here of the cell's global ID, so same color = same cell under the quick iteration parameters used in the below run.

![2017_05_02_p545_m121_p215_corrected_biafraalgorithm2](https://cloud.githubusercontent.com/assets/5241605/25643473/dd7b11ce-2f54-11e7-8d84-eb98c5ef801c.gif)

## CellReg registration algorithm
Using older code at https://github.com/zivlab/CellReg.

![2017_05_02_p545_m121_p215_corrected](https://cloud.githubusercontent.com/assets/5241605/25643113/a4445584-2f52-11e7-9ce8-5c5554ec9a5f.gif)


