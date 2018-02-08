## Build OpenCV using CMake on Windows

To configure CMake for building Open Source Computer Vision Library, please follow the below steps:

* At first download the desired release version of OpenCV from [here](https://opencv.org/releases.html) and unzip it in **C:\\** or any other drives. In this tutorial, we will show the CMake configuration process for the latest release of the OpenCV library (**Release version 3.4.0**).

* Download _opencv_contrib_ from [here](https://github.com/opencv/opencv_contrib/releases). We will need it to build the extra modules.

* Download CMake from [here](https://cmake.org/download/). Install the CMake.

* Start the GUI version of CMake (**cmake-gui**).

* Select the folder **C:\opencv-3.4.0\Sources** as the source directory.

* Create a folder named _build_ under _opencv-3.4.0_ folder and Select the folder **C:\opencv-3.4.0\build** as the build directory.

* Enable the **Grouped** and **Advanced** checkboxes just below the build directory name. The CMake GUI will show the advanced information of OpenCV packages in details.

<kbd><img src="https://raw.githubusercontent.com/tum-i22/Pairika/master/Assets/WiKi%20Page/enable_group_advanced.PNG"></kbd>

* Press the _Configure_ button. After pressing that, a window shows up, letting you specify the compiler and IDE you want to use. Pick Visual Studio 14, 32-bit or 64-bit according to your Matlab version. Select also _Use default native compilers_ and click Finish.

<table>
<tr>
<td>
<img style="display:block" width="100%" height="100%" src="https://raw.githubusercontent.com/tum-i22/Pairika/master/Assets/WiKi%20Page/default_compiler.JPG"/>
</td>

<td>
<img style="display:block" width="100%" height="100%" src="https://raw.githubusercontent.com/tum-i22/Pairika/master/Assets/WiKi%20Page/vs_compiler_list.JPG"/>
</td>
</tr>
</table>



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

### ENABLE and INSTALL Group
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
