# Common issues and fixes

Page outlines some common issues that may be encountered due to MATLAB, Fiji, or other quirks specific to the computing environment of `calciumImagingAnalysis`.

## Out of memory using `Miji`

-  If you get a `java.lang.OutOfMemoryError: GC overhead limit exceeded` style error (see below) when trying to open a movie with `Miji`, make sure that you initialize MATLAB in the `calciumImagingAnalysis` path or place the `java.opts` file in your MATLAB start-up folder. 
- This increases the amount of memory allocated so that Java doesn't run out when using Miji to load movies.

```Matlab
java.lang.OutOfMemoryError: GC overhead limit exceeded
	at java.lang.AbstractStringBuilder.<init>(Unknown Source)
	at java.lang.StringBuilder.<init>(Unknown Source)
```

## Fiji won't start using `Miji` or `MIJ.start`

- If calling `Miji` or `MIJ.start` does not lead to a Fiji GUI appearing (e.g. the below output is seen in the command window), this is likely because the last Fiji/ImageJ instance was closed improperly (e.g. by closing ImageJ with `File->Quit` or pressing the close button instead of `MIJ.exit` in the Matlab command window), leading to a headless Fiji that cannot be properly closed by Miji/Matlab. 
```Matlab
--------------------------------------------------------------
Status> ImageJ is already started.
--------------------------------------------------------------
```

If this occurs, run the following commands one at a time:
```Matlab
resetMiji
% An instance of Miji should appear.
currP=pwd;Miji;cd(currP);
MIJ.exit
```

## `downloadCnmfGithubRepositories.m` not downloading correctly

- If when trying to download using `downloadCnmfGithubRepositories.m` the below error is encountered, try to run `downloadCnmfGithubRepositories` several more times as `websave` (MATLAB built-in function) sometimes momentarily does not obtain the correct write permissions and fails.
```Matlab
@@@@@@@
Error using websave (line 104)
Unable to open output file: 'signal_extraction\cnmfe.zip' for writing. Common reasons include that the file exists and does not have write permission or the folder does not have write permissions.
```

## `modelPreprocessMovie` analysis options list not showing

- MATLAB changed `uitables` internal implementation, hence `findjobj` (File Exchange function) broke causing `reorderableListbox` (File Exchange function) to also break. An updated `findjobj` has been added to the `calciumImagingAnalysis` repository and this error (see below) should no longer occur.

```Matlab
Error in reorderableListbox (line 127)
jScrollPane = jScrollPane(1);
```

## `Miji` not loading correctly

- The below error occurs when the wrong version of `Fiji` is downloaded. Please __2015 December 22__ version download from https://imagej.net/Fiji/Downloads as that implementation of `Miji.m` appears to work correctly with MATLAB.

```Matlab
@@@@@@@
Error using javaObject
No class MIJ can be located on the Java class path
```

## `viewMovie` or other functions where movies need to be loaded end without executing

- It is likely that the regular expression given to `calciumImagingAnalysis` does not match any of the files in the folder being analyzed. 
- For example, in `viewMovie`, the below `Image movie regexp` setting should be changed to `concat` correspond to the demo raw imaging data's name.

![image](https://user-images.githubusercontent.com/5241605/51725501-63ab0600-2017-11e9-94e3-182fcd55fa22.png)

## Contrast is low on cell transient ΔF/F movies using `computeManualSortSignals`

- The contrast (e.g. min/max) are estimated automatically from movie data, but will not always be the optimal display for manual human sorting of data. To improve the contrast, press `q` while in the interface and adjust the min/max values until you are in a satisfactory range. See below.

Default contrast:

![image](https://user-images.githubusercontent.com/5241605/51729221-9e1c9f00-2027-11e9-9b78-1a49420b717a.png)

Contrast after user editing:

![image](https://user-images.githubusercontent.com/5241605/51729256-c0162180-2027-11e9-9966-605d114591d0.png)

## Blank frames or entire frames have baseline shifted after motion correction in `modelPreprocessMovie`

- This normally occurs when `transfturboreg` is selected as the `registrationFxn`, in some Windows editions and OSX versions this leads to random baseline shifts. If this occurs change `registrationFxn` to `imtransform`. See below (green selected option).

![image](https://user-images.githubusercontent.com/5241605/51861116-3f3d7b00-22f0-11e9-8998-3a3224152214.png)
