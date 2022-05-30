# Introduction
This guide details how to get started developing with this repository. It specifies all of the necessary prerequisites required to be able to get up and running in no time! You can use MacOS, Windows or Linux!

This guide is intended for first-time users of the repository / new developers. It may not use the tooling or software that you want to use, instead using software and tooling that is simple and easy to get started with.

# Prerequisites
1. **Visual Studio Code**  
_What is it?:_ A text editor designed for programming and development that is cross-platform and free  
_Where to get it?:_ https://code.visualstudio.com/download  
_How to install?:_ Download and run the executable, and follow the installer's instructions

2. **Docker Desktop**  
_What is it?:_ A way to run applications (like this one) in isolated environments - no need to install Python on your computer!  
_Where to get it?:_ https://www.docker.com/products/docker-desktop/  
_Limitations?:_ If you are on linux or mac, you are good to go. If you are on windows, you should make sure you have Window Subsystem Linux 2 (WSL 2) installed -> https://docs.microsoft.com/en-us/windows/wsl/install  
_How to install?:_ Download and run the executable, and follow the installer's instructions

2. **GitHub Account**  
_What is it?:_ GitHub is a site that hosts code (called repositories) and supports Git version control (similar to how you see version history in files in word, Git allows us to do this for code). [Here is a 3-minute video that explains what Git does](https://www.youtube.com/watch?v=2ReR1YJrNOM).  
_Where to make an account?:_ https://github.com/signup

# Part 1: Getting the project
## Familiarising yourself with the terminal
Each operating system comes with its own terminal. Linux and MacOS come pre-installed with a "Terminal" program, whereas Windows has Command Prompt and Powershell. For Linux and MacOS, you are fine to use the default Terminal app, or any other you wish, but for Windows we recommend you download Windows Terminal (https://apps.microsoft.com/store/detail/windows-terminal/9N0DX20HK701?hl=en-gb&gl=GB). This provides an experience similar to the Linux/MacOS equivilant that is much nicer that Command Prompt. You can install it from the Microsoft Store on your PC. Once downloaded, create a new tab at the top for your WSL2 install:

![image](https://user-images.githubusercontent.com/17804618/170998195-2aeaf356-e72f-409e-a816-30511ae0637d.png)


Terminals allow you to interact with your computer by issuing text-based commands, instead of a graphical interface. These could be anything from navigating around your files, running a script or downloading a file. Here are some commands to try out if you haven't used it before:
* `cd ~` - Navigates (`cd`) to your "home" folder (`~`) - this is a bit like your "My Documents" folder on windows
* `mkdir <name>` - Creates a folder (a "directory") given by `<name>`. e.g. `mkdir Develop` would make a folder called `Develop` at your current location
* `ls` - Lists all the files in the current directory 

## Finding a home for the code
The first step is to find somewhere on your PC to put the code. This can be wherever you want, but we recommend making a folder in your home directory called `Develop`. Run (line-by-line):
```bash
mkdir ~/Develop
cd ~/Develop
```

You should now be in your new `Develop` folder!

## Downloading the code
Now that we have a folder to put our code in, we are going to download it from GitHub using Git in our terminal.

From inside our `~/Develop` folder run `git clone https://github.com/BristolSTA/uobtheatre-web.git`. You should see some output in the command line, saying that it has be unpacked successfully. Run `ls` and you should see a new folder called `uobtheatre-web`. You have now downloaded the Git repository onto your computer.

## Opening and configuring VS Code
We're now going to open the downloaded code with VS Code to allow you to explore the contents. We're then going to configure VS Code to allow you to launch the Docker containers for the code - these create environments using Docker (which you installed earlier) which put up the webserver, database, etc. 

1. Run `cd ~/Develop/uobtheatre-web` to get into the downloaded folder.
2. Run `code .`. This instructs VS Code to open the folder you are currently in.

You might see some console output as VS Code opens the folder,  followed by the VS Code interface opening. On the far left-hand side of the program, you'll see different tabs: One for file explorer, one for search, one for git and others. By default, the explorer should be open, showing the files in the folder.

Click the <img src="https://user-images.githubusercontent.com/17804618/171004422-fc860207-e579-46c4-9e90-db7e02d43a30.png" style="display:inline" /> the button on the left panel to open up the Extensions window. In the search bar, type "Remote - Containers" and click install if not already installed:
![image](https://user-images.githubusercontent.com/17804618/171004812-2ba65922-0e9f-4c61-b1f8-e4bf979e6650.png)

This extension allows VS Code to automatically put up the aforementioned containers when it starts, so you don't have to.

Now, press the `F1` key to open the VS Code Command Pallete, and search for "Reload Window". Click on it / press enter.

When the window reopens, you should now see a notification like this at the bottom right of the screen:

![image](https://user-images.githubusercontent.com/17804618/171005271-01c9f2ea-c053-46b3-ac42-0b37eff06915.png)

Press "Reopen in container". This might take a few minutes, but VS Code will now set up the containers for you, and when it is done it will reopen with a similar view to before, but now in the bottom left it will say "Dev Container: uobtheatre-frontend". You now have a functioning web server and all the required tools to get developing!
