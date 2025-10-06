This page explains how to install Python and an editor for 'jupyter notebooks'
- Where a notebook is a collection of code and presentation material

You have four options:

0. Do not install anything, and you Google colab
1. __Install the open source free and standalone desktop application by Microsoft: Visual Studio Code [SUGGESTED]__
2. Install the open source free and standalone desktop application for JupyterLab Desktop that already includes a Python environment:
2. Manually install Python and Jupyterlab __[DEPRECATED]__. 

## Do not install anything, use Google Colab (Option 0)
> You don't need any installation if you only use Colab<br/>
> Used Jupyter notebooks will be made available with suitable links 
> - [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/notebooks/intro.ipynb)

## Install Visual Studio Code (Option 1 - SUGGESTED)
1. Visit the download page of Visual Studio Code https://code.visualstudio.com/Download
1. Download and install the right distribution
1. Open Visual Studio Code, 
   1. Click on Extensions (the for squares in the picture), write `@recommended:languages` (with no spaces before and after) 
      - ![Install python and jupyter support](https://github.com/EMbeDS-education/IProML-GSSI-20232024/raw/main/InstallVisualStudioCode.png)
   1. Install both Python and Jupyter
   1. You should now be good to go
   1. You may also want to install
      - GitHub Copilot
      - GitHub Copilot chat
      - This will make your editor integrated with Microsoft Copilot to
        - Generate code based on comments
        - Explain code
        - Debug and clean code, etc
        - __[Read here for further details](https://code.visualstudio.com/docs/copilot/overview)__

   1. _[Optional] It is convenient to install ipykernel and to add a new _kernel_ for this course. This will help you maintaining a clean Python installation_ _You can do it in an easier way, or in a more complex/advanced way_
      - _EASIER WAY_
         - Click on Select Kernel in the top right of Visual Studio Code. Pick Select Another Kernel, Python Environments, Create Python Environment, Venv .... 
         - Now pick the suggested Python installation. A virtual environment .venv should be installed. Now you can select it by clicking again in Select Another Kernel, Select a Python Environment, and pick .venv
      - _ADVANCED more complex WAY_ 
         - _At the bottom of Visual Studio Code you should find a menu with POBLEMS, OUTPUT, DEBUG CONSOL, TERMINAL..._ 
         - _Click on the tab terminal. Navigate to a directory where you want to store configurations for this course (__not the code__, but any library installed): `cd the/directory/path`_
         - _Create a new virtual environment: `python -m venv  env_py4fin_2025`_
         - _Then activate it:_
            -	_Linux/Mac: `source env_py4fin_2025/bin/activate`_
            -	_Windows: `env_py4fin_2025\Scripts\activate`_
         - _Install ipykernel: `python -m pip install ipykernel`_
         - _Install a new kernel `python -m ipykernel install --user --name=env_py4fin_2025`_
         - _Deactivate the virtual environment:_
            -	_Linux/Mac: `deactivate`_
            -	_Windows: `env_py4fin_2025\Scripts\deactivate.bat`_ 
         - _Now, click on Select Kernel in the top right of Visual Studio Code. Pick Select Another Kernel, Jupyter Kernel. Click on the refersh arrow, and the newly created kernel should appear_


### Test your system - Case Visual Studio Code
1. Open Visual Studio Code, 
2. Click on `New File`, and select `Jupyter Notebook`. This will create a new file `.ipynb`
   - ![A screenshot of VSC](https://raw.githubusercontent.com/EMbeDS-education/OCP_Python4Finance2025/main/vsc.png)

2. Write `print('Hello, World!')` in the first cell of the notebook as shown in the screenshot below.
3. Click on the _play_ triangle on the left of the cell, and select `Select Another Kernel`, and then `Python environments` and pick one from the obtained list (e.g., Python 3.x.yy)
4. The python command will be executed printing `Hello, World` after the cell  
   - ![A screenshot of VSC after execution](https://raw.githubusercontent.com/EMbeDS-education/OCP_Python4Finance2025/main/vscExecuted2.png)


---
---

## Install JupyterLab Desktop (Option 2)
1. Visit the [JupyterLab Desktop](https://github.com/jupyterlab/jupyterlab-desktop)
2. Download the version for your machine
3. Install the downloaded package
4. JupyterLab Desktop can be launched from the GUI of your operating system by clicking the application's icon, or by double clicking on a .ipynb file!

---
---

## Install Python (Option 3.1)
1. Visit the [download page of Python](https://www.python.org/downloads/release/python-3910/)
2. Download the latest stable version of Python for your machine
3. Install the downloaded package
    1. If requested, select 'Add Python to PATH'
    2. If requested, disable path length limit
4. Test your Python installation
   1. Open a terminal (Unix, Mac OS) or command prompt (Windows - just search for cmd)
   2. Type `python3 --version`. You should get: `Python 3.x.yy` _(depending on the installed version)_
   3. Otherwise type `python --version`. You should get: `Python 3.x.yy`
      * _NOTE: In the rest of this page we will refer as `python3` to either `python` or `python3` as used in these steps_
   4. Restart your machine


## Install JupyterLab (Option 3.2)
1. Open a terminal/command prompt 
2. Install jupyter typing `python3 -m pip install jupyterlab`
   * [Optional] Update pip if a warning is provided typing `python3 -m pip install --upgrade pip`
3. [Optional] It is convenient to install ipykernel and to add a new _kernel_ for this course. This will help you maintaining a clean Python installation
   - Follow the instructions given in the Visual Studio Code part of this page
4. [Optional] Install additional useful jupyter-lab extension
   1. Install a spell-checker for Markdown cells
      - `python3 -m pip install jupyter_contrib_nbextensions`
      - `pip install jupyterlab-spellchecker`
      - `jupyter contrib nbextension install --user`
      - `jupyter nbextension enable spellchecker/main`
   2. Install a debugger (only for jupyter-lab 3 or superior)
      - `python3 -m pip install xeus-python notebook`
  

At this point, you can start jupyter-lab in __any directory of your choice__, create a new notebook and select the kernel
- It might happen that the spell-checker does not get correctly installed. 
- Please click on the 'puzzle' icon shown below, enable extensions if asked, and search and the jupyter_lab_spellchecker plugin shown in the picture

> ![Install the spell-checker](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20232024/raw/main/PDAI/jupyterlab_spell_checker.png)

### Test your system - Case jupyter lab
1. Open a terminal/command prompt
2. Launch jupyter typing `jupyter-lab` or `python -m jupyterlab` or  `python3 -m jupyterlab`
3. A web browser should open showing something like
![A screenshot of jupyter](https://raw.githubusercontent.com/EMbeDS-education/IProML-GSSI-20232024/main/jupyterlab.png)
4. Click on the Python logo with name env_py4fin_2025 (or on the one named Python3). This will create a file .ipynb
5. Next to '[ ]:' type `print('Hello, world!')`
![Hello, world!](https://github.com/EMbeDS-education/SNS-IProML2021/raw/main/HelloWorldBefore.png)
6. Click on the Run icon (the gray triangle above the editor). You should get:
![Hello, world!](https://github.com/EMbeDS-education/SNS-IProML2021/raw/main/HelloWorldAfter.png)











