## Contents

* [Installation (conda/mamba)](#installation-condamamba)
* [Installation (pip)](#installation-pip)
* [Installation (Pre-Built Packages)](#installation-pre-built-packages)

## Installation (pre-built packages)

The fastest way to get started with CQ-editor is to download a pre-built package from the latest release. Below are links for each of the supported platforms. MacOS support is experimental, and has not been tested.

* [Linux](https://github.com/CadQuery/CQ-editor/releases/download/0.7.0/CQ-editor-linux-x86_64.zip)
* [Windows](https://github.com/CadQuery/CQ-editor/releases/download/0.7.0/CQ-editor-windows-x86_64.exe.zip)
* [MacOS](https://github.com/CadQuery/CQ-editor/releases/download/0.7.0/CQ-editor-macos-arm64.zip)

Extract the archive and double-click the binary to start CQ-editor. It can take several seconds for the application to start, especially on the first run.

## Installation (conda/mamba)

Use conda or mamba to install:
```
mamba install -c cadquery -c conda-forge cq-editor=master
```
and then simply type `cq-editor` to run it. This installs the latest version built directly from the HEAD of this repository.

Alternatively clone this git repository and set up the following conda environment:
```
mamba env create -f cqgui_env.yml -n cqgui
mamba activate cqgui
python run.py
```

If you are concerned about mamba/conda modifying your shell settings, you can use [micromamba](https://mamba.readthedocs.io/en/latest/user_guide/micromamba.html):
```
micromamba install -n base -c cadquery cq-editor
micromamba run -n base cq-editor
```

On some linux distributions (e.g. `Ubuntu 18.04`+) it might be necessary to install additonal packages:
```
sudo apt install libglu1-mesa libgl1-mesa-dri mesa-common-dev libglu1-mesa-dev
```
On Fedora 29 the packages can be installed as follows:
```
dnf install -y mesa-libGLU mesa-libGL mesa-libGLU-devel
```

## Installation (pip)

A newer installation option (starting with 0.3.0) is to install via pip. Being a newer option, there may be issues that are not present with the conda installation method. It has worked well in testing so far though.

```
pip install CQ-editor
```

## Installation (Conda Constructor)

### Development Packages

Development builds are also available, but can be unstable and should be used at your own risk. You can download the newest build [here](https://github.com/CadQuery/CQ-editor/releases/tag/nightly). Install and run the `run.sh` (Linux/MacOS) or `run.bat` (Windows) script in the root CQ-editor directory. The CQ-editor window should launch.

### MacOS workarounds

On later MacOS versions you may also need `xattr -r -d com.apple.quarantine path/to/CQ-editor-MacOS`.