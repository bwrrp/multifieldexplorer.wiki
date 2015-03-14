# Prerequisites #

Multi-field explorer was developed on Windows, but uses only cross-platform libraries and tools. It should therefore run on Windows, Linux and Mac. Because Multi-field explorer uses some advanced GPU functionality, a relatively recent graphics card may be required to run the software.

Multi-field explorer makes use of a number of software libraries, which will need to be installed and/or compiled before the application can be built. Please refer to the documentation provided with these libraries for details on how to do this.

  * [VTK](http://www.vtk.org/)
  * [Qt](http://www.qt.io/)
  * [NQVTK](http://github.com/bwrrp/nqvtk) and the [NQVTK-gui-qt](http://github.com/bwrrp/nqvtk-qt) support library.

# Getting the source #

We use the Git source control system for the ShapeSpace explorer source code. This means you can easily get a local copy of not only the current source code, but also the complete history of the project.

# Configuration #

Like VTK and NQVTK, Multi-field explorer uses [CMake](http://www.cmake.org/) in order to generate project and/or makefiles for compiling the project with your preferred toolset. First download and install CMake, then point its source path at the directory where you checked out the source code. It is best to create an empty directory for the build path, which is where the generated project files and binaries will be placed.

After clicking Configure, CMake will likely prompt for the locations of some or all of the required libraries. The following table details some of the locations that should be provided.

| **CMake variable**    | **Set this to** |
|:----------------------|:----------------|
| NQVTK\_DIR           | The CMake build path for NQVTK |
| NQVTKGui\_DIR        | The CMake build path for NQVTK-gui-qt |
| QT\_QMAKE\_EXECUTABLE | Full path and filename of the Qt qmake executable |
| VTK\_DIR             | Either the CMake build path or the installation path for VTK |

# Compiling #

After the Generate option is available in CMake, select it to generate project files for your preferred toolset (e.g., a Visual Studio project, GNU makefile, ...) in the build directory specified earlier. Finally, simply use these files to compile the application.

# Building the pre-processing utility #

A pre-processing utility is used in PreparingData for use in Multi-field explorer.

When building this utility, the instructions above largely apply, with the following extra notes:

  * The source code for the utility can be found in the separate [pre repository](http://code.google.com/p/multifieldexplorer/source/checkout?repo=pre).
  * The pre-processing utility uses the [IT++ library](http://itpp.sourceforge.net/). This should be downloaded and installed for your platform.
  * CMake may require several additional variables to be set in order to find IT++ and its dependencies:

| **CMake variable**    | **Set this to** |
|:----------------------|:----------------|
| ACML\_lib            | Path and filename of the AMD Core Math library (used by IT++)                         |
| ITpp\_PATH           | Path to the IT++ headers (containing the itpp directory) |
| ITPP\_debug/release  | Paths and filenames of the IT++ libraries for debug and release builds, respectively |

Because IT++ is licensed under the terms of the [GPL license](http://www.gnu.org/licenses/old-licenses/gpl-2.0.html), the pre-processing tool has to use this license as well. Feel free to replace IT++ with a less restrictive library if this is an issue.