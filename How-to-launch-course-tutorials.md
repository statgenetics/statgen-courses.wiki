Our course tutorials are available as docker images with pre-installed software and data. There are two interfaces you can launch and work with the exercises: JupyterLab or command terminal.

# Login to the cloud server

You will be provided with the username and address to connect to a cloud server for running the exercises. To get on the server, for example:

```
ssh student_1@course1.statgen.us
```

**Alternatively, you can also run the exercise on your Mac or Linux terminal if you use Mac or Linux laptops**. This is the preferred option if you can manage to configure your machine to do so, because you'll be able to save the exercise easily and reproduce it in the future, or even adapt them for your own data analysis as we have already configured the software environment. The only software you need to install to make it happen is `docker`. 

To install Docker on Linux,

- Run commands below:

```
curl -fsSL get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
```

- Log out and log back in (no need to reboot computer)

To install it on MacOS, visit https://www.docker.com/products/docker-desktop and download & install the Docker Desktop installer.

You will be able to run the exercises on this computer. 

# Option 1: Launch exercises in JupyterLab

This is the only option for exercises written in IPython Notebooks. JupyterLab also offers shell terminals that you can use to run command based exercise.

