## Table of Contents
- [Build OpenCV using CMake](#build-opencv-using-cmake-on-windows)
  - [Configuration and Generation](#configuration-and-generation)
  - [Build Group Details](#build-group-details)
  - [ENABLE and INSTALL Group Details](#enable-and-install-group-details)
  - [OPENCV Group Details](#opencv-group-details)
  - [WITH Group Details](#with-group-details)
  - [Adding opencv_extra module for additional test data](#Adding-opencv_extra)
- [Failure Diagnosis In a Nutshell](#failure-diagnosis-in-a-nutshell)
  - [Requirements](#requirements)
  - [Generate Hit Spectra](#generate-hit-spectra)
  - [Clustering And Fault Localization](#clustering-and-fault-localization)

## Build OpenCV using CMake on Windows

To configure CMake for building Open Source Computer Vision Library, please follow the below steps:

### Configuration and Generation

* At first download the desired release version of OpenCV from [here](https://opencv.org/releases.html) and unzip it in **C:\\** or any other drives. In this tutorial, we will show the CMake configuration process for the latest release of the OpenCV library (**Release version 3.4.0**).

* Download _opencv_contrib_ from [here](https://github.com/opencv/opencv_contrib/releases). We will need it to build the extra modules.

* Download CMake from [here](https://cmake.org/download/). Install the CMake.

* Start the GUI version of CMake (**cmake-gui**).

* Select the folder **C:\opencv-3.4.0\Sources** as the source directory.

* Create a folder named _build_ under _opencv-3.4.0_ folder and Select the folder **C:\opencv-3.4.0\build** as the build directory.

* Enable the **Grouped** and **Advanced** checkboxes just below the build directory name. The CMake GUI will show the advanced information of OpenCV packages in details.

<kbd><img src="https://raw.githubusercontent.com/tum-i22/Pairika/master/Assets/WiKi%20Page/enable_group_advanced.PNG"></kbd>

* Press the _Configure_ button. After pressing that, a window shows up, letting you specify the compiler and IDE you want to use. Pick Visual Studio 14, 32-bit or 64-bit according to your Matlab version. Select also _Use default native compilers_ and click Finish.

<img src="https://raw.githubusercontent.com/tum-i22/Pairika/master/Assets/WiKi%20Page/vs_compiler_list.JPG">

* CMake will begin to run and based on the system variables it will try to accordingly locate as many packages as possible.

* Configure CMake until all the elements are found. Follow the instructions below.

* Once the CMake configuration has been made, press Generate and close CMake.

### Build Group Details
Check everything except : 
* BUILD_CUDA_STUBS
* BUILD_DOCS
* BUILD_OPENEXR
* BUILD_TBB
* BUILD_WITH_DYNAMIC_IPP
* BUILD_opencv_apps
* BUILD_opencv_world

N.B. [Doxygen](http://www.stack.nl/~dimitri/doxygen/) is needed for building the docs.

<kbd><img src="https://raw.githubusercontent.com/tum-i22/Pairika/master/Assets/WiKi%20Page/build_group.JPG"></kbd>

### ENABLE and INSTALL Group Details
1. Check ENABLE_SOLUTION_FOLDERS.
2. Check INSTALL_C_EXAMPLES and INSTALL_TESTS.

N.B. Both should be automatically checked. It's optional although.

### OPENCV Group Details
Set the OPENCV_EXTRA_MODULES_PATH variable value with the path to the extra modules: **C:/opencv-3.4.0/opencv_contrib/modules**

### WITH Group Details
Checked the following Items (15 in total):
* WITH_DIRECTX
* WITH_DSHOW
* WITH_EIGEN
* WITH_FFMPEG
* WITH_IPP
* WITH_JASPER
* WITH_JPEG
* WITH_OPENCL
* WITH_OPENCLAMDBLAS
* WITH_OPENCLAMDFFT
* WITH_PNG
* WITH_TBB
* WITH_TIFF
* WITH_VFW
* WITH_WIN32UI

### Adding opencv_extra
* Download [opencv_extra](https://github.com/opencv/opencv_extra) from GitHub. Unzip it in the required folder of OpenCV (e.g., **C:\opencv-3.4.0\opencv_extra**)
* In your system variable settings, create a new environment variable named as **OPENCV_TEST_DATA_PATH**
* Set the value of that environment variable to <path to opencv_extra/testdata> (e.g., **C:\opencv-3.4.0\opencv_extra\testdata**)
* Now additional test data from opencv_extra will be used for executing test suits. 😊 

## Failure Diagnosis In a Nutshell
In this research, We've used [Aletheia](https://github.com/tum-i22/Aletheia) framework for the failure diagnosis. 

### Requirements
- [Matlab Runtime 2016a](https://de.mathworks.com/products/compiler/matlab-runtime.html)
- [OpenCppCoverage Tool](https://github.com/OpenCppCoverage/OpenCppCoverage)

### Generate Hit Spectra

Aletheia provides with Data Generation by creating Hit Spectra for different modules of OpenCV. By default, the hit spectra files are stored in **C:\\** drive. The general command to generate Hit Spectra is given below: 

```bash
Aletheia.exe do=GenerateHitSpectra separator=; project_path=path_to*.vcxproj file source_directory=path_to_source degreeofparallelism=12 gtest_path=path_to_gtest.exe
```
For instance, the command for generating hitspectra for the opencv_core module will be : 

```bash
Aletheia.exe do=GenerateHitSpectra separator=, project_path=C:\opencv-3.4.0\opencv 3.4.0\build\modules\core\opencv_test_core.vcxproj source_directory=C:\opencv-3.4.0\opencv-3.4.0\modules\core gtest_path=C:\opencv-3.4.0\opencv-3.4.0\build\bin\Release\opencv_test_core.exe
```

### Clustering And Fault Localization

General command for clustering on a hit spectrum :

```bash
Aletheia.exe do=cluster separator=, input_path=path_to_your_data.csv clustering_method=maxclust linkage_method=average linkage_metric=euclidean
```
Sample command to do fault localization :

```bash
Aletheia.exe do=faultLocalization separator=; input_path=path_to_your_data.csv ranking_metric=Tarantula
```
Several ranking metrics can be used for fault localization. Aletheia framework allows the following ranking metrics: 

* Dstar1
* Dstar2
* Dstar3
* Dstar4
* Jaccard
* Tarantula
* Ochiai.

If you do not choose any ranking metric, Jaccard will be used as the default. 

[*Read more about Aletheia*](https://github.com/tum-i22/Aletheia).