Our course tutorials are available as docker images with pre-installed software and data. There are two interfaces you can launch and work with the exercises: JupyterLab or command terminal.

# Login to the cloud server

You will be provided with the username and address to connect to a cloud server for running the exercises. To get on the server, you need to open up a shell command terminal on your computer and 

**Carl: FIXME ....**

You will then land in a shell environment ready to launch the exercises.

# Option 1: Launch exercises in JupyterLab

This is the only option for exercises written in IPython Notebooks. JupyterLab also offers shell terminals that you can use to run command based exercise.

To launch, for example `finemap` exercise in JupyterLab, run from the command terminal:

```
statgen-setup launch --tutorial finemap
```

**FIXME: add screenshot**

You should see a line printed on the screen that contains a URL. In this example it is `FIXME`. Please copy that URL to your web browser. Your JupyterLab server should start:

**FIXME: add screenshot**

After you first launch to the JupyterLab server, please start a terminal window and download the tutorial exercise and data by typing `pull-tutorial` in the command window:

**FIXME: add screenshot**

The left panel of the JupyterLab displays all files available. You should see some files added.

**FIXME: add screenshot**

If you see IPython notebooks (`.ipynb` files) displayed, you can click on them to launch and run the tutorial directly from these notebooks. Otherwise, please click on the PDF documents (`.pdf` files) to show them in the browser, and follow the instructions to run them in the terminal console that you can launch from JupyterLab.

**Note: the session will be there for you until it is killed explicitly, or until the server kills it periodically (currently configured to kill after 24hrs inactivity).**
**It therefore strongly encouraged that you save your work after you complete the tutorial.**
There are two ways to do this: 
- Save to your computer (recommended): to do this, simply right click on the notebook to bring up the dropdown menu, and click `Download` to download the notebook to your computer to save your own copy.
- Save on the cloud server: copy the notebook (or other files) you want to save to `work` folder found in the left panel showing the directory tree. **This is a shared folder for potentially exchange data among whoever has the link to the tutorial so if you want to store data here please create subfolders in it with your own name identifier, and save your stuff there**. e.g., `work/<your first name>-<your last name>`. Please ask the course teaching assistant if you are not sure how to create this folder.

Under the hood, `work` folder is mounted to the cloud server's `/root/<my-name>` folder where `<my-name>` is an identification used when the administrator created the JupyterHub server (default is `hub_user`). As a regular user you will not have direct access to `/root` folder but it won't matter because everything is accessible from the `work` folder of your Jupyter IDE.

We will instruct you the tutorial to launch as we progress to the relevant tutorial during the course. 


## Run tutorial from command terminal

The idea is to start your own docker container and log into it from commandline. To do this,

```
statgen-setup login --tutorial <tutorial> --my-name <my-name>
```

where `<tutorial>` is one of the available tutorials. Currently available options are:
- `igv`, `vat`, `pseq`, `annovar`, `regression`, `popgen`

`<my-name>` is any (unique) identification of your choice that should not conflict with the choice of another user if you share a computer. If you have your unique Linux user accounts, you can use `--my-name $USER`. When you are done with the tutorial just type `exit` to exit. If you log in again, your session should resume unless the container has been terminated externally.

If you want to fresh restart the container you can add `--restart` switch to the command above.

**Note: the container may be killed periodically to maintain the server at a reasonable load.** What you can do are:

- Transfer output generated during the tutorial to the cloud server: move or copy results to `~/work` folder. This will save them to the cloud server's `$HOME/<my-name>`
folder where `<my-name>` is an identification used to create the container.

Example after you log in to the container: 

```bash
cd # this will change your directory to $HOME
cp *.* ~/work # this will copy all files with any extestions from $HOME to $HOME/work. You can also replace `cp` with `mv` if you want to move the files instead of copy them over
```

- Transfer output to your computer: once they are saved to the cloud server as instructed above, you can use `scp` command from your local computer to copy the files, eg, `scp -r <username>@<cloud_IP>:./<my-name> ./` where `<my-name>` is an identification used to create the container.



# Convert & Save tutorials to MS Word format

We have the server configured to make it possible to export a notebook as `docx` file (MS Word format) 
to your local computer. To do this, simply click on `File` botton in the menu bar at the top left of the
notebook interface, then `Export Notebook As -> Export Notebook to Docx`. Notice that PDF format export is
currently not supported in our setup (requires `xelatex` which we don't install in our server).

