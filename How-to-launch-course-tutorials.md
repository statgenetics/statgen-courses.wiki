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

The left panel of the JupyterLab displays all files available. You should see some files added. If you don't see them, you can try to click on the "refresh" button on the top right of the left panel.

**FIXME: add screenshot**

If you see IPython notebooks (`.ipynb` files) displayed, you can click on them to launch and run the tutorial directly from these notebooks. Otherwise, please click on the PDF documents (`.pdf` files) to show them in the browser, and follow the instructions to run them in the terminal console that you can launch from JupyterLab.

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

To download the tutorial material, type in the terminal

```
cd work
pull-tutorial
```
You can start working on the tutorials now.

When you are done with the tutorial just type `exit` to exit. If you log in again, your session should resume unless the container has been terminated externally. If you want to fresh restart the container you can add `--restart` switch to the command above.


**Note: the container may be killed periodically to maintain the server at a reasonable load. Any changes you make outside this folder will be lost.**

# For shared Linux account

If you share a Linux account with other students, you need to add `--my-name` to the launch commands:

```
statgen-setup launch --tutorial <tutorial> --my-name <my-name>
statgen-setup login --tutorial <tutorial> --my-name <my-name>
```

where `<tutorial>` is one of the available tutorials. `<my-name>` is any (unique) identification of your choice that should not conflict with the choice of another user if you share a computer. If you have your unique Linux user accounts, you can leave it unspecified. 