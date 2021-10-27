Our course tutorials are available as docker images with pre-installed software and data. There are two interfaces you can launch and work with the exercises: JupyterLab or command terminal.

# Login to the cloud server

You will be provided with the username and address to connect to a cloud server for running the exercises. To get on the server, you need to open up a shell command terminal on your computer and use ssh to connect to the server.

On MacOS and Linux, this is done using the terminal program and running 

```
ssh student##@rock##.statgen.us
```
where the `##` are the numbers provided to you for your account.  After running this command, you'll be prompted for your password.

On Windows, using `putty`, connect to the host `rock##.statgen.us`, again where `##` have been provided; when you connect, you will then be prompted for your username and then your password.

You will then land in a shell environment ready to launch the exercises.

You can run the exercise either through JuptyerLab or through a command interface. Both options are discussed below. **We recommend Option 1 but you can use Option 2 as plan B if the JupyterLab interface does not work as expected** (typically happens when you have tight resource on your machine)

# Alternative to cloud server: use your own computer

If you use your own computer, e.g. a Mac or Linux desktop, you need to install [`docker`](https://docs.docker.com/get-docker/) and [`SoS`](https://vatlab.github.io/sos-docs/running.html#Local-installation) software. You will also need to obtain a copy of the `statgen-setup` script -- please download it from [here](https://raw.githubusercontent.com/statgenetics/statgen-courses/master/src/statgen-setup) and save it to your computer. 

A few notes for Mac users:

1. After Docker is installed, you will need to have an account on https://hub.docker.com and use that to login to your Docker service. To test if your Docker engine is installed properly and is active, please open up a terminal and type `docker run hello-world`. You should see greeting messages output on the screen, indicating successful installation.
2. Mac does not come with Python 3 by default, which is needed to install SoS. We suggest installing Python 3 through [the Bash version of `miniconda3`](https://docs.conda.io/en/latest/miniconda.html). After you download the installation package, please open up your command terminal, navigate to the folder the installer is located (via `cd` command), and run `bash Miniconda3-latest-MacOSX-x86_64.sh`. Follow the prompts to install. After installation is complete, you need to open up a new terminal window for the new miniconda environment to take effect.

# Option 1: Launch exercise in JupyterLab

This is the only option for exercises written in IPython Notebooks. JupyterLab also offers shell terminals that you can use to run command based exercise.

The available exercise names are `annovar`, `epistasis`, `fastlmm-gcta`, `finemap`, `nps`, `pleiotropy`, `plink`, `pseq`, `ldpred2`, and `vat`.

To launch, for example `finemap` exercise in JupyterLab, run from the command terminal:

```
statgen-setup launch --tutorial finemap
```

Or, `sos run ./statgen-setup launch --tutorial finemap` if `statgen-setup` script is not installed to the system's PATH but is available under current directory, i.e., `./`.

![launch](https://github.com/statgenetics/statgen-courses/wiki/images/launch_1.png)


When it's done, you should see a line printed on the screen that contains a URL:
![url](https://github.com/statgenetics/statgen-courses/wiki/images/launch_url.png)

In this example it is ` http://207.246.125.18/student_12/finemap`. Please copy that URL to your web browser. Your JupyterLab server should start like this:

![jupyter](https://github.com/statgenetics/statgen-courses/wiki/images/jupyter.png)

We will instruct you the tutorial to launch as we progress to the relevant tutorial during the course.

The left panel of the JupyterLab displays all files available. If you see IPython notebooks (`.ipynb` files) displayed, you can click on them to launch and run the tutorial directly from these notebooks. Otherwise, please click on the PDF documents (`.pdf` files) to show them in the browser, and follow the instructions to run them in the terminal console that you can launch from JupyterLab. **If the left panel is empty, please open a terminal console from JupyterLab and run `get-data` to download and deploy the tutorial material**.

**How to launch terminal console from JupyterLab:**

Click on `File`--> `New` --> `Terminal`

![steps](https://github.com/statgenetics/statgen-courses/wiki/images/steps.png)

Then your Terminal console should be launched:

![terminal](https://github.com/statgenetics/statgen-courses/wiki/images/terminal_console.png)

## Convert & Save tutorials to MS Word format

We have the server configured to make it possible to export a notebook as `docx` file (MS Word format) 
to your local computer. To do this, simply click on `File` button as shown above, then `Export Notebook As -> Export Notebook to Docx`. Notice that PDF format export is
currently not supported (requires `xelatex` which we don't install in our server).

# Option 2: Launch from command shell

To launch, for example `finemap` exercise in JupyterLab, run from the command terminal:

```
statgen-setup login --tutorial finemap
```
You will be in a command environment. Please navigate to `work` directory by typing

```
cd work
```

![terminal_shell](https://github.com/statgenetics/statgen-courses/wiki/images/shell.png)

You should see data files under this directory. You can start working on the tutorials now.

When you are done with the tutorial just type `exit` to exit. If you log in again, your session should resume unless the container has been terminated externally. If you want to fresh restart the container you can add `--restart` switch to the command above.

**Note: the container may be killed periodically to maintain the server at a reasonable load. Any changes you make outside this folder will be lost.**

# For shared Linux account

If you share a Linux account with other students, you need to add `--my-name` to the launch commands:

```
statgen-setup launch --tutorial <tutorial> --my-name <my-name>
statgen-setup login --tutorial <tutorial> --my-name <my-name>
```

where `<tutorial>` is one of the available tutorials. `<my-name>` is any (unique) identification of your choice that should not conflict with the choice of another user if you share a computer. If you have your unique Linux user accounts, you can leave it unspecified. 