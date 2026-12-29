# Getting Started

This describes the easiest way to install OpenCourant on your computer and launch a computation.

This will work on most Intel and AMD computers on Windows and Linux.

## Watch "Getting Started" video

Have a look at the [Getting Started video on Youtube](https://www.youtube.com/watch?v=_i-3GPSGxm4&t=11s)

## Steps

### Install Python 3

* On Windows Python can be found at : [python.org](https://www.python.org/)
* On Linux:
  * RL 8 or RL9:

        sudo dnf install python3

  * Ubuntu

        sudo apt-get install python3
        sudo apt-get install python-is-python3

### Install the Microsoft Visual C++ Redistributable (Windows only)

Install the latest supported [Microsoft Visual C++ v14 Redistributable (x64)](https://aka.ms/vc14/vc_redist.x64.exe) if it is not already installed.

### Download latest OpenCourant stable build

[https://github.com/OpenCourant/OpenCourant/releases](https://github.com/OpenCourant/OpenCourant/releases)

Choose the binaries according to the operating system:

* Windows (_win64)
* Linux (_linux64)

### Download one example model

Example models: the upstream model library went offline with openradioss.org; ask for (or share) models on the [community forum](https://github.com/orgs/OpenCourant/discussions)

One Tensile Test example in LS-DYNA format can be found here: [Tensile Test LS-Dyna format](https://openradioss.atlassian.net/wiki/download/attachments/21364914/zug_test3_RS.zip?api=v2)

### Unzip the packages in installation directory

#### OpenCourant package

* Windows: preferred Zip tool
* Linux: unzip OpenCourant_linux64.zip

![image](./openradioss_installation.png)

#### Model package in Execution directory

![image](./work_directory_model.png)

#### Launch the OpenCourant GUI

In OpenCourant installation :

* On Windows : launch openradioss_gui/OpenCourant_gui.vbs
* On Linux : launch openradioss_gui/OpenCourant_gui.bash

![image](./or_gui.png)

#### Browse to directory folder and select input deck

![image](./gui_browse.png)

* Apply selection with "Open"

#### Select "number of threads" and "Add Job"

* -nt field : Add 4 for 4 threads
* Select "Add Job"

![image](./gui_add.png)

#### Job is running!

![image](./gui_run.png)
