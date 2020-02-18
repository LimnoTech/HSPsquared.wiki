# Welcome
Below are the steps required to install the HSP2 dependencies, and to install the HSP2 package. 

***
# Windows
## 1. Clone the repository 
Clone a local copy of the repository. 

## 2. Set up a local python environment
First we need to set up a local python 2.7 environment. We recommend using [Anaconda](https://www.anaconda.com/distribution/) for this. The repository contains a [environment.yml](https://github.com/LimnoTech/HSPsquared/blob/develop/environment.yml) file which contains the required dependencies. 

Start by opening the 'Anaconda Prompt' that was installed alongside of Anaconda, and execute the following commands. 

>`conda env create --file environment.yml`

## 3. Install the 'wmdtoolbox' package
We we're unable to get pip to install this package. Instead we manually installed this from the prep compiled package files available as [https://pypi.org/simple/wdmtoolbox/](https://pypi.org/simple/wdmtoolbox/). We recommend using ['10.10.7.7-cp27-cp27m-win_amd64 version'](https://files.pythonhosted.org/packages/63/c7/bd70b712023898d8e1bcbf486f5f0438a287e6e689e502c80373929f96a5/wdmtoolbox-10.10.7.7-cp27-cp27m-win_amd64.whl#sha256=c6ee3c88d622fb63bfeb540e55a0d04c63e497a3447996bd2a5e81e609d4a21b), which can downloaded by clicking the link

To install this package, first activate the hsp2_lti environment that you created in step 2. Next install it using pip by executing the following command (replacing 'pathway.whl' for the file location of the compiled package file you downloaded): 

>`conda activate hsp2_lti`

>`pip install pathway.whl`

## 4. Install HSP2 package
Next we'll install the HSP2 package. Using conda prompt, navigate to the directory where you cloned the repository in step 1. Next install the package by executing the following command. 

>`python.exe setup.py install`

## 5. Move the HSP2_data directory.
We may revise this for the furture, but presently the package installation completed under step 4 does not move the critical [HSP2Data](https://github.com/LimnoTech/HSPsquared/tree/develop/HSP2tools/HSP2Data) directory into the correct location within the virtual python environment we set up under step 2. We'll manually correct this by copying the [HSP2Data](https://github.com/LimnoTech/HSPsquared/tree/develop/HSP2tools/HSP2Data) from the repository to the correct location. The [HSP2Data](https://github.com/LimnoTech/HSPsquared/tree/develop/HSP2tools/HSP2Data) directory should be copied to the '.lib\site-packages\hspsquared-0.7.7-py2.7.egg\HSP2tools\' directory of environment. For an Anaconda installation using default settings this should be located at the directory below.
'C:\Users\username\AppData\Local\Continumm\anaconda3\envs\hsp2_lti\'

## 6. Test the installation
After completing step 5, we recommend you test the installation by working through some of the examples provided in the [HSP2notebooks](https://github.com/LimnoTech/HSPsquared/tree/develop/HSP2notebooks) directory.

## 7. Updating after installation
Our initial testing showed that we may need to make some minor tweaks to the HSP2 source code. If we do revise the code, you will need to reinstall the package for those changes to be reflected. This can be done by repeating step 4.

***
# Linux
This is also still in development.