The key is your ability to open, edit and run jupyter notebooks. Thonny is an IDE (integrated development environment) designed for beginners and not adapted to jupyter notebook, an advanced IDE for data scientists, code developers, engineers, ... Technically you could install jupyter with thonny but it is not recommended.

# Existing Python Installations

If you have thonny, you should first remove it, from the app management menu. If you run and like VSCode, scroll below. In general, if you are not using python regularly, it is recommended to uninstall your existing python environment and restart
# Miniforge/Miniconda

## Windows Users (copied from [miniforge](https://github.com/conda-forge/miniforge?tab=readme-ov-file))

Download and execute the [window installer](https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Windows-x86_64.exe). 
Follow the prompts, taking note of the option to "Create start menu shortcuts". The most convenient and tested way to use the installed software (such as commands conda and mamba) is via the "Miniforge Prompt" installed to the start menu.

If you require conda to be accessible to other software, you may consider the option to "Add Miniforge3 to my PATH environment variable". The latter is not selected by default due to the potential of serious conflicts with other software. If miniforge is the only python you will operate on your laptop, you should add Miniforge3 to your PATH environment variable.

## Mac Users

Open `Terminal` in `Applications > Utilities`. In the terminal, copy and execute
```
wget "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
```
Followed by 
```
bash Miniforge3-$(uname)-$(uname -m).sh
```

## VS Code users

Instructions to open jupyter notebook from VS code can be found [here](https://code.visualstudio.com/docs/datascience/jupyter-notebooks).


# Post Installation

## Windows

Search and launch the app called `Miniforge prompt`. 

## Mac OS

Open or use the terminal where you install miniforge

## Module Installation
In your terminal, paste and execute
```
pip install numpy matplotlib pandas jupyter scipy pandas schemdraw pyfluids nbconvert[webpdf]
```

You may want to keep your `Miniforge prompt` or `Terminal` in your dock (see below).

# Launching jupyter

In your terminal or prompt, execute

```
jupyter lab
```
or 

```
jupyter-lab
```
