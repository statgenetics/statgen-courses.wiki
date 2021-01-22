Our course tutorials are available as docker images with pre-installed software and data. There are two interfaces you can launch and work with the exercises: JupyterLab or command terminal.

# Login to the cloud server

You will be provided with the username and address to connect to a cloud server for running the exercises. To get on the server, you need to open up a shell command terminal on your computer and 

**Carl: FIXME ....**

You will then land in a shell environment ready to launch the exercises.

# Option 1: Launch in JupyterLab

This is the only option for exercises written in IPython Notebooks. JupyterLab also offers shell terminals that you can use to run command based exercise.

To launch, for example `finemap` exercise in JupyterLab, run from the command terminal:

```
statgen-setup launch --tutorial finemap
```

**FIXME: add screenshot**

You should see a line printed on the screen that contains a URL. In this example it is `FIXME`. Please copy that URL to your web browser. Your JupyterLab server should start:

**FIXME: add screenshot**

We will instruct you the tutorial to launch as we progress to the relevant tutorial during the course.

After you first launch to the JupyterLab server, please start a terminal window and download the tutorial exercise and data by typing `pull-tutorial` in the command window:

**FIXME: add screenshot**

The left panel of the JupyterLab displays all files available. You should see some files added.

**FIXME: add screenshot**

If you see IPython notebooks (`.ipynb` files) displayed, you can click on them to launch and run the tutorial directly from these notebooks. Otherwise, please click on the PDF documents (`.pdf` files) to show them in the browser, and follow the instructions to run them in the terminal console that you can launch from JupyterLab.

**Note: the JupyterLab server you launched may be killed at the end of the day to free the computing resource for exercises of next day.**
**It therefore strongly encouraged that you save your work after you complete the tutorial.**
There are two ways to do this: 
- Save to your computer: to do this, simply right click on the notebook to bring up the dropdown menu, and click `Download` to download the notebook to your computer to save your own copy.
- Save on the cloud server: copy the notebook (or other files) you want to save to `work` folder found in the left panel showing the directory tree. You can feel free to organize contents in `work` folder, eg, create sub-folders for each exercise. Contents saved to this folder will be available throughout the entire course, and can be accessed when you launch a new JupyterLab server for a tutorial.

## Convert & Save tutorials to MS Word format

We have the server configured to make it possible to export a notebook as `docx` file (MS Word format) 
to your local computer. To do this, simply click on `File` botton in the menu bar at the top left of the
notebook interface, then `Export Notebook As -> Export Notebook to Docx`. Notice that PDF format export is
currently not supported in our setup (requires `xelatex` which we don't install in our server).


# Option 2: Launch from command shell

To launch, for example `finemap` exercise in JupyterLab, run from the command terminal:

```
statgen-setup login --tutorial finemap
```
You will be in a command environment to run the tutorials.

**FIXME: screenshot**

When you are done with the tutorial just type `exit` to exit. If you log in again, your session should resume unless the container has been terminated externally. If you want to fresh restart the container you can add `--restart` switch to the command above.

**Note: the container may be killed periodically to maintain the server at a reasonable load.** To save your work:

- Transfer output generated during the tutorial to the cloud server: move or copy results to `~/work` folder. This will save them to the cloud server under your home directory. 

Example after you log in to the container: 

```bash
cd # this will change your directory to $HOME
cp *.* ~/work # this will copy all files from $HOME to $HOME/work. You can also replace `cp` with `mv` if you want to move the files instead of copy them over
```
