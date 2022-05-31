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

Press "Reopen in container". This might take a few minutes, but VS Code will now set up the containers for you, and when it is done it will reopen with a similar view to before, but now in the bottom left it will say "Dev Container: uobtheatre-frontend" and a message of "Done. Press any ket to force close the terminal." at the bottom of the screen. You now have a functioning web server and all the required tools to get developing!

<img src="https://user-images.githubusercontent.com/17804618/171254873-b8666a9a-af46-446c-9a6b-e59e62f95027.png" style="max-width: 600px" />


# Part 2: Introduction to the code

> If you already understand fundemental concepts like APIs, Javascript, Vue and compiling, skip to [Part 3](#part-3-start-developing)

At this point, we have laid the foundation and infrastructure down that we need to be able to work on the UOB Theatre website. We're now going to explain some concepts and quickly walk through the important areas in the code we downloaded earlier.

## How the code works
For UOB Theatre, the frontend (the term given to the graphical part of a website - i.e. what the user sees) is split from the backend (the term given to the application that does all the computation and interacts with the database to fetch and save data). This is why we have two different repositories - one for the frontend (`uobtheatre-web`) and one for our backend (`uobtheatre-api`). 

In this way, our frontend is responsible for displaying data to users of our site in a human-friendly way, as well as facilitating the various functions of the site, such as being able to browse performances, book tickets for a show or scan tickets at the box office. To do this, it must communicate with the backend. It does this by making use of our backend, which takes the form API (Application Programming Interface). Unlike a pretty website like you see at uobtheatre.com, the API is designed for interaction using code. They work similarly to your browser - you supply a URL that you want to get, and the server responds with the HTML of the page. However, APIs allow you to pass much more detailed information than the regular browser, and they also return plain text in formats that can be used in code. 

### What are APIs?
As a simple example, there is an API (dogs.ceo) which allows you to get dog photos. The documentation from the website tells us all of the available _endpoints_ (read as URLs) that we are able to send a _request_ (in this case, a request to GET the data) to:
* `https://dog.ceo/api/breed/<breed>/images/random` Gives us a random image of a dog of bread `<bread>`
* `https://dog.ceo/api/breeds/list/all` Lists all of the avilable breads we can select from

In this way, we could now implement a dropdown that asks our user which bread dog they would like to see, using the list from the second endpoint. We would then send a request to the first endpoint to get a random image. For example, if we wanted to see a cockapoo, we'd send a GET request to https://dog.ceo/api/breed/cockpoo/images/random, and we'd receive the following data (which you can also see in your browser):
```
{"message":"https:\/\/images.dog.ceo\/breeds\/cockapoo\/george-bow-tie.jpeg","status":"success"}
```

This response from the API is given as a dictionary, which is a set of key-value pairs (i.e. the key of `status` has the value `success`). As you can see, it also returns a `message`, which here is the URL to our randomly chosen cockapoo George 🥰

<img src="https://user-images.githubusercontent.com/17804618/171232591-ed7adb9f-1064-4cb8-b93a-80099807c530.png" width="100" />

This is very similar to how we talk to our backend - the frontend code sends requests to our backend for bits of information, or sometimes to ask for the backend to do things, and information is returned to us to display or uses as we wish.

### How the frontend works
The frontend runs entirely in the user's browser using a combination of HTML, CSS and Javascript which is downloaded by the browser automatically when the user navigates to our website. The code in the repository that we downloaded earlier goes through a process called compiling that translates our source code (the stuff you downloaded) into pure HTML, CSS, and JS files which describe the format of the pages, the styling and the interactivity of the page. It is these compiled files that are then hosted on a server and used by browsers.

The reason we need to compile our code is because we use libraries and frameworks made by other people in our code that a) save us time b) make it nicer to develop. Notably, for this project we use a few big frameworks:
* [Nuxt JS](https://nuxtjs.org/)  
Nuxt is a javascript framework that gives us structure and tools, mainly ways to make distinct pages (like the homepage or production information pages), and is responsible for compiling everything together
* [Vue JS](https://vuejs.org/)  
Vue is a framework for the javascript language. It allows us to combine our javascript and HTML into a single file called a component - the idea being that a page is made up of multiple components which can all be reused and combined however we like.
* [Tailwindcss](https://tailwindcss.com/)  
Tailwind is a CSS (Cascading-Style-Sheet) framework which provides modular styling for HTML components. It allows us, for example, to apply style to things on the page through giving them classes. If we wanted a red square, it would be as simple as adding `<div class="bg-red w-5 h-5"></div>` - "background-red width-5 height-5".

The main framework you need to be aware of out of these is Vue - virtually all of our codebase is written in `.vue` files. **If you are unfamiliar with Vue or Javascript, head over to the Vue tutorial: https://vuejs.org/tutorial**

### Whistlestop tour

Our code consists of a few top level folders and files that are of most interest:
|     Folder         |        Description                                                                                                                                                                                 |
|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 📂 components | Contains reusable Vue components, such as buttons, displays and inputs                                                                                                                  |
| 📂 graphql    | Contains GraphQL schema, which are used to interact with the API                                                                                                                        |
| 📂 pages      | Contains the distinct pages of the website. Their location in the folder dictates their URL on the site (i.e. `pages/productions.vue` would put the page at uobtheatre.com/productions) |

# Part 3: Start Developing

Ok, that is most of the admin out of the way. Let's actually spin this puppy up.

You should have your VS Code open in the dev container (as shown in part 1). If you've closed it, you can search for VS Code, open it up and go to Recent and select `uobtheatre-web (Dev Container)` from the options.

In the VS Code window, press `F1` to open the command palette, and then type `Run build task` and select "Tasks: Run Build Task".

![image](https://user-images.githubusercontent.com/17804618/171252094-a37a87bd-8478-4c04-bddf-61296385427d.png)

You might see the key-combination next to this task - you can use this in the future as a short cut.

You'll see a terminal window open up at the bottom of your screen and see things whirring away. This is nuxt which is busy compiling the website for you and putting up a local web server. The nice part about this is that when you make changes in the code and save the file, the changes will automatically be pushed live to your browser!

Once you see something like the below, you can open up your browser of choice (we recommend a Chromium browser, like Chrome, Edge or Firefox) and go to `http://localhost:3000`. You should hopefully see the familiar UOB Theatre website!

![image](https://user-images.githubusercontent.com/17804618/171255467-7ac1bd0b-9368-4b14-b491-b3065f77695f.png)


# Wrap up
So, you know now have a functioning satellite UOBTheatre.com on your own PC - lucky you! You can now freely go into the code, change anything you like, play around and explore - don't worry, everything you do is isolated on your computer, it won't affect us or anyone else.

## Useful Resources
* Available Tailwind classes - https://tailwindcss.com/ or http://localhost:3000/_tailwind/ (when you have run the Build command)
* Vue help - https://vuejs.org/guide/introduction.html

