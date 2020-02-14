# Welcome
These steps are still in development. Please check back later

# Windows
## 1. Clone the repository 
Clone a local copy of the repository. 

## 2. Set up a local python environment
First we need to set up a local python 2.7 environment. We recommend using [Anaconda](https://www.anaconda.com/distribution/) for this. The repository contains a [LINK NEEDED]( Placeholder) file which contains the required dependencies. 

Start by opening the 'Anaconda Prompt' that was installed alongside of Anaconda, and execute the command below. 
`conda create -n --file environment.yml`

## 3. Install the 'wmdtoolbox' package
We we're unable to get pip to install this package. Instead we manually installed this from the prep compiled package files available as [https://pypi.org/simple/wdmtoolbox/](https://pypi.org/simple/wdmtoolbox/). We recommend using ['10.10.7.7-cp27-cp27m-win_amd64 version'](https://files.pythonhosted.org/packages/63/c7/bd70b712023898d8e1bcbf486f5f0438a287e6e689e502c80373929f96a5/wdmtoolbox-10.10.7.7-cp27-cp27m-win_amd64.whl#sha256=c6ee3c88d622fb63bfeb540e55a0d04c63e497a3447996bd2a5e81e609d4a21b)

## 3. Install extra accessories
Even after setting up the local environment, there are a few extra items that need to be installed 

*Fortran compiler
*Visual c++

## 4. Install package

The last step is to install the hsp2 package. However I'm going to recommend that we forgo this step for now. You can still import the package if the package is in the same directory and I'm finding there are a few issue that may require tweaks to the source code. 
`python.exe setup.py install`

# Linux
This is also still in development.