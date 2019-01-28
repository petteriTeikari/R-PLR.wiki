# Clone the Repository

**Do not** just download single files and expect that the code will work

See main repo for [instructions](https://github.com/petteriTeikari/R-PLR)

# How-to-use

In theory the PLR files could be analyzed end-to-end from you putting the _"_BR"_ to the Dropbox folder and then running that script:

[https://github.com/petteriTeikari/R-PLR/blob/master/clean_and_reconstruct_all_PLR.R](https://github.com/petteriTeikari/R-PLR/blob/master/clean_and_reconstruct_all_PLR.R)

**R-PLR/clean_and_reconstruct_all_PLR.R** (on your local computer)

You can go line-by-line with `Run Selected Line(s) Ctrl+Enter`, you might end up having problems with `line 18`: `import.and.install.libraries(paths)` which tries to check if you have all the libraries installed and auto-install them. 

You need to tweak your path locations, to point the code to your data ([/config/paths.csv](https://github.com/petteriTeikari/R-PLR/blob/master/config/paths.csv)). At the moment it supports one path pair for Unix (e.g. Ubuntu, Mac, etc.) systems and one pair of Windows paths. You could add a third column there and tweak the code if you a lot of different users with different paths.

## Use the TEST DATA

If you do not access to full "database" (folder containing all the recording folders), extract the `test_PLR_data_180815.zip` from the folder `test_data` for example to folder `../TEST_IN` (can be whatever location, but now the initial path is set to this making your life slightly easier)

![Location](https://github.com/petteriTeikari/R-PLR/blob/master/test_data/test_data.png "Location")

Your data folders can then be made relative to the base folder (only need to change one directory)

```R
paths[['data_in']][['base']] = file.path(paths[['RPLR']][['base']], '..', 'TEST_IN', fsep = .Platform$file.sep)
paths[['data_out']][['base']] = file.path(paths[['RPLR']][['base']], '..', 'TEST_OUT', fsep = .Platform$file.sep) 
```

And make sure that the file `Master_File_De-Identified_Copy_For_Petteri.xlsx` is found from the `../` (one folder down) in relation to the `TEST_IN`.

*If you are debugging* this repository, might be a good practice to delete the `TEST_OUT` before you start again to make sure that the glitches are not coming from old files.

### How to contribute to the development

The required packages are not at the moment collected under one subfunction (i.e. `import.and.install.libraries = function()` in https://github.com/petteriTeikari/R-PLR/blob/master/clean_and_reconstruct_all_PLR.R) so you could collect the packages that you needed to install to make this repo work and provide that?


## 1) Import the traces

Basically just reads in the results and get rid of bunch of redundant R,G,B columns
`batch.PLR.videos()`

## 2) Reduce artifacts

Not the most intelligent algorithm at the moment
`batch.PLR.artifacts()`

### 2b) Check the quality of the artifact removal

**Make sure that the machine learning classifier gets only the good quality "ground truth" traces** The crappy ones without cleaning are easy to mix later on 

**TODO!** You could try to read all the paths from some config file as now you need to again define the path manually (line 17):

```R
path = '/home/petteri/Dropbox/manuscriptDrafts/pupilArtifactsConditioning/PLR_CODE/TEST_OUT/outlier_free'
```

Run `R-PLR/apps_Shiny/inspect_outliers/server.R` and remember the set the **mode** manually to **'outlier'** at this point instead of **'imputation'**

![outlier mode](https://github.com/petteriTeikari/R-PLR/blob/master/documentation/images/outlier_mode.PNG "outlier mode")

_Note!_ if the Shiny App crashes, you need to STOP it before trying to run again

#### Example walk-throughs

Have a look of the videos.

* SERI 2018 paradigm: https://youtu.be/okPJ8fn_17Q
* SERI 2017 dataset and paradigm: https://youtu.be/yVGh8p-3Ko0

1st column sets the ROI Zoom, 2nd column either includes red points, or excludes blue points, 3rd column could be updated dynamically with the line connection the points (TODO!)

Basically do your corrections, or push directly `Save to Disk` if there are no errors, and then push the "Save to disk" and `Reload` (upper panel). The disk saving automatically moves the processed away from input, and the Reload just reads in the next undone file.  

When you have done all the files in the "Review" folder, some lazy programmer did not handle the situation with no incomng files left that well, and you will get this which is OK. 

![Shiny App Crash](https://github.com/petteriTeikari/R-PLR/blob/master/documentation/images/shiny_app_crash.PNG "Shiny App crash")

*Note!* The Shiny Apps in general do not crash very well, and you have to hit the **Red Stop** button manually now (see upper right corner above), to run your next part. If you do not manually stop this, and you try to do the `batch.PLR.resample()`, it seems that the processing takes very long time while in reality it does not go anywhere.

## 3) Resample to the same time vector

Not actually interpolating/resampling, just re-arranging the samples to common time vector with bunch of NAs still here

`batch.PLR.resample()`

## 4) Imputes the missing values (NAs)

Imputes the missing values with [missForest](https://www.rdocumentation.org/packages/missForest/versions/1.4). Takes some time for many files, and this method uses Random Forest machine learning approach to "guess" what the missing values should be doing a better job than simple Kalman filtering or mean-based imputation. *Note!* This should be improved at some point as well, as there is no one-size fits all imputation method.

![missForest Example](https://github.com/petteriTeikari/R-PLR/blob/master/documentation/images/missForest.jpg "missForest")

Akbar K Waljee *et al.* (2013), [http://dx.doi.org/10.1136/bmjopen-2013-002847](http://dx.doi.org/10.1136/bmjopen-2013-002847)

`batch.AnalyzeAndReImpute()`

### 4b) Check the quality of the imputation

Again if the imputation have hallucinated weird stuff especially for long durations of missing data, the machine learning will have harder time coping with this, so **please check again**

We are using the traces eventually for modelling with machine learning, so it is important that the traces are good quality especially considering that sample sizes are quite small.

Run `R-PLR/apps_Shiny/inspect_outliers/server.R` with the **`mode`** set to **`imputation`**

![outlier mode](https://github.com/petteriTeikari/R-PLR/blob/master/documentation/images/imputation_mode.PNG "imputation mode")

#### IDEA

Exactly the same as before with the outlier inspection. Now again, you need to check the path, **line 22**

```R
} else if (identical(mode, 'imputation')) {
path = '/home/petteri/Dropbox/manuscriptDrafts/pupilArtifactsConditioning/PLR_CODE/TEST_OUT/outlier_free/imputation_final'
```

, and **uncomment** the following line

```R
mode = 'imputation'
```
Basically do your corrections, or push directly `Save to Disk` if there are no errors, and then push the `Reload` (upper panel). The disk saving automatically moves the processed away from input, and the Reload just reads in the next undone file.  

Again, **stop the app manually** after last file (until someone fixes this :p )

## 4c) Re-impute the values after manual check

`batch.AnalyzeAndReImpute()`

## 5) Decompose the traces with EMD 

This decomposition is good for denoising, and then the loFreq / hiFreq decomposition is useful for data augmentation later on as well 

`batch.EMD.decomposition()`

**NOTE!** This is quite heavy computation and requires some time. Each file can be computed using individual core/thread so you save some time if you process multiple files. For example using one thread (of Intel i7-7700K) on Windows 10 for the 3 test files takes around 6 minutes 12 second [~2 minutes per file] (so you might want to go toilet or for a coffee here, and when doing serious processing, leave this for overnight number crunching).

With more cores, you get the job done slightly faster:

![EMD multicore](https://github.com/petteriTeikari/R-PLR/blob/master/documentation/images/CEEMD_40threads.png "EMD multicore")

*with Dual-CPU ([E5-2630 v4](https://www.cpubenchmark.net/cpu.php?cpu=Intel+Xeon+E5-2630+v4+%40+2.20GHz&id=2758)) motherboard ([Asus Z10PE-D16 WS](https://www.tweaktown.com/reviews/6866/asus-z10pe-d8-ws-dual-cpu-intel-c612-workstation-motherboard-review/index.html))* it took 21 minutes for 40 files (~31.5 seconds per file, 4x speedup only over single file on i7-7700K). 

![Linux System](https://github.com/petteriTeikari/R-PLR/blob/master/documentation/images/linux_system.png " Linux System")

**Note 1!** That the each core/thread takes one file, so if you only have one file to process, there is no speedup from multiple cores. 

**Note 2!** The [CEEMD](https://www.rdocumentation.org/packages/hht/versions/2.1.3/topics/CEEMD) algorithm itself (we used from [hht package](https://cran.r-project.org/web/packages/hht/index.html) can be "parallelized" as it is an ensemble method running multiple independent `trials` for the decomposition and averaging those runs. But you would need to tweak the package itself, or ask the author to do it if I understood the implementation correctly.

**Update possible, January 2019** You could update the "backend CEEMD" to the efficient C `libeemb` implementation (with R and Python interfaces) that can split the CEEMD to multiple cores, and shorten your coffee break per each file.

![CEEMD optimization](https://github.com/petteriTeikari/R-PLR/blob/master/documentation/images/CEEMD_improvement.png " CEEMD optimization")

Conveniently we have 1981 data samples per file, so in the benchmark above, the hht CEEMD took 500 seconds for 2,000 samples whereas the one-thread `Rlibeemd` was done already in 1 second and the parallel `Rlibeemd` in 300 milliseconds (~1667x speedup) [Intel Quad-Core [i7-4770](https://www.cpubenchmark.net/cpu.php?cpu=Intel+Core+i7-4770+%40+3.40GHz&id=1907) 3.40 GHz CPU]

*Introducing libeemd: A program package for performing the ensemble empirical mode decomposition* https://arxiv.org/abs/1707.00487 - [cited by 18 articles](https://scholar.google.com/scholar?um=1&ie=UTF-8&lr&cites=14316609957636222288) P. J. J. Luukko · J. Helske · E. Räsänen (2017)

## 5b) Again check for how to combine the IMFs

TODO! This should be automagicated (do a simple Random Forest classifier or something), should be rather simple, rather than wasting someone's time for this.

Run `R-PLR/apps_Shiny/inspect_EMD/server.R`

**Note** that now the decomposition label selection is quite arbitrary, see for example:

![EMD Example](https://github.com/petteriTeikari/R-PLR/blob/master/documentation/images/example_EMD.png "EMD Example")

**NOTE2** The signals on the right do not get updated dynamically (TODO!), And the normally distributed and non-normally distributed noise separation is done automatically. And in practice the denoised signal is the input signal - (all the noise components), and the low frequency, high frequency and base are used for data augmentation purposes with machine learning.

## 6) Combine different files together

Now the results are scattered to different folders and we combine them to have only one trace file per subject code

`combine.data.from.multiple.folders()`

## 7) Augment data for machine learning and compute 1st/2nd derivatives of trace

"Intelligently" guess how we could distort the signal in other words to have the machine learning be a bit more robust. And as we smooth the signal slightly more, the 1st (velocity) and 2nd order derivatives (differences) become a bit more robust to compute

`batch.data.decompose.for.augmentation()`

## 8) Compute the hand-crafted features from the outlier-free and denoised traces

Finally compute the hand-crafted features such as max constriction, slope, PIPR along with the Hilbert spectrum (time-frequency from EMD) and the fractal features.

`batch.PLR.analyze.reconstructions()`

### Possible problem! You need to get the `rgl` package working

#### Linux

`Configure: error: missing required header GL/gl.h`
`ERROR: configuration failed for package ‘rgl’ `

Solution:

`sudo apt-get install libglu1-mesa-dev`

#### Mac

Solution: https://stackoverflow.com/questions/33634871/installing-rgl-package-in-r-mac-osx-el-captian

Needs the `XQuartz` (on OSX), https://cran.r-project.org/web/packages/rgl/index.html

#### Windows

?

## THE END

You should get the following output folders from intermediate steps (as `.csv` files)

![OUTPUT Example](https://github.com/petteriTeikari/R-PLR/blob/master/test_data/test_data_OUT.png "OUTPUT Example")

And you can check out the contents of the `TEST_OUT_180815.zip`

**NOTE!** Now you can probably notice that the `AD01` was not processed at all as the `PLR_video` part had an input pattern for `PLRxxxx`, so you either has to rename the input folders (EASIER) or modify the code to accommodate all these variations in input files (MORE TIME-CONSUMING)

**NOTE2** You probably noticed that there are a lot of steps that could have been optimized more to make your life less annoying, like not having to change all the paths each time you run the script on another computer.

## UPGRADE

Also there are additional pains involved in making this cross-platform (Windows/Linux/Mac) and forcing clinicians to install packages that can be a bit tricky to get working (namely the Mac experience).

### 1) SSH Option
You could put this to one lab desktop and run everything over a SSH (https://cran.r-project.org/web/packages/ssh/vignettes/intro.html) 

### 2) Shiny Web App
or at some point even deploy this as web application (would be debugged a lot better than the current version, https://shiny.rstudio.com/articles/deployment-web.html)

## DATA OUTPUT

in the `.csv`

*time_onsetZero* zero when first light pulse is ON

*pupil* is the final denoised now

*pupil_raw* what comes out of the machine

*pupil_outlier_corrected* outliers removed, so NaN for the outliers

*missForest* the imputed the NaNs with missForest, this I used for denoising


### EMD Decomposition

*CEEMD_IMF_1-endIndex* the IMFs out from CEEMD

*residue* is essentially the trend, leftover from the decomposition

*hinstfreq* instantaneous frequency (Hilbert time-frequency done from these)

*hamp* instantaneous amp (Hilbert time-frequency done from these)


### manually defined "novel" signals from combining the IMFs

*noiseNorm* summing the noise IMFs that individually were normally distributed

*noiseNonNorm* summing the noise IMFs that individually were non-normally distributed

*hiFreq* some of the high frequencies combined (assumed to be physiological)

*loFreq* some of the low frequencies

*base* not exactly DC, name taken from image decomposition (base, detail for HDR tonemapping)

*denoised* is now the same as pupil


### LOWESS-based quick'n'dirty decomposition

*smooth_wo_hi*, *smooth_wo_hi_and_lo*, *smoothest_of_all*

### Derivatives of the size

*velocity* 1st derivate of the pupil size

*acceleration* 2nd derivate of the pupil size

### Errors

*TODO!* Ignore all the error columns at this point!


