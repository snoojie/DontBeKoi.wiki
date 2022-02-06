This guide will walk you through on how to run the DontBeKoi program locally so you can develop on it and make changes. 

# Prerequisites

Install the following programs:

- [Visual Studio Code](https://code.visualstudio.com/download)
- [PostgreSQL](https://www.postgresql.org/download/windows/)

You will also need to have the following accounts:

- [GitHub](https://github.com/signup)
- [Discord](https://discord.com/register)
- [Google](https://accounts.google.com/signup)

If you're here and don't have a discord or google account, I'm amazed. Are you sure you want to be here?

# Setup Visual Studio Code

Visual Studio Code, or just VS Code, is an IDE (integrated development environment). It's like MS Word or Notepad, but for programmers.

## Create a new project in VS Code

Open VS code. Then click Open Folder...

[[images/vsCodeOpenFolder.png]]

Pick whatever folder you want on your computer to save the code to. This should be a new folder with nothing inside it. For the images in this project, I made a new folder called `dontBeKoiFork`, but you can name it whatever you want. 

Click Select Folder. VS Code will reload and show your folder and its files on the left. Of course, there are no files yet as this is just an empty folder. Eventually, all the code for the program will be here in this new folder.

[[images/vsCodeLoadedFolder.png]]

## Open terminal in VS Code

You will need a terminal to execute commands in. In VS Code, click Terminal in the top menu, then click New Terminal.

[[images/vsCodeNewTerminal.png]]

There will now be a terminal at the bottom of VS Code. 

Side note: I use Git Bash as my terminal. I don't recall if this is default or not for VS Code. In the image below I circled where VS Code tells me that this is "bash". Other common options are "cmd" for Command Prompt, and Powershell. Most of the commands in this guide will work in any terminal type, but if yours is not working, make sure you are using bash.

[[images/vsCodeOpenTerminal.png]]

If you aren't using bash and want to switch, click on the down arrow then select the terminal you want to use. Click Git Bash.

[[images/vsCodeChangeTerminal.png]]

# Get the code

You have an empty project in VS Code. Now you just need the code to add to it.

Fork this repo and clone it. No idea what I just said? I'll walk you through it.

## What is Git?

First, some quick background on what Git is. 

Say you're writing a document. At some point, you realize you messed up the formatting but don't know how. You curse and scream, fighting to fix it. Wouldn't it be nice if you could compare your now broken document to an earlier version that you know worked, so you can figure out how to fix it? Or, instead, just revert the doc to an earlier save that you know worked?

That's what Git does. It's a container, or "repository", for files with a "revision history". You "commit" file changes, and can "revert" back to previous commits if needed. You can also view all the changes you've made before committing a file.

Now let's say you want to work on those files together with someone else. One day, you open the shared file and realize your friend deleted some work you did. Oops. It would've been nice if you could share that revision history. That's what GitHub does. GitHub stores git repositories so people can collaborate on a collection of files.

## Fork

Imagine the madness if anyone and everyone could change the code in the DontBeKoi git repo. People would break it. So, only I can actually change it. You can make a copy though, change that to your heart's content, then submit the changes to me. If I like it, I'll save those changes to the project.

That copy is called a fork.

To fork, first login to your GitHub account https://github.com/login then go to this project's GitHub page https://github.com/snoojie/DontBeKoi and click Fork on the top right. 

[[images/gitFork.png]]

Congrats. You have forked the DontBeKoi git repository.

Notice how the original repo had URL `https://github.com/snoojie/DontBeKoi`, and that your forked repo has URL `https://github.com/<YOUR USERNAME>/DontBeKoi`. Same project name, but you own this forked repo so it will have your username instead of mine.

Don't worry about accidentally changing any files in the original repo. You can't. Do whatever you want with this fork. It's 100% yours.

## Clone

You have a fork on GitHub, but still need to get that code into VS Code. You do this by "cloning" the fork you made.

Go to the terminal in VS Code. Enter the command below. This will download, or "clone", the code to the folder you made earlier.

```bash
git clone https://github.com/<YOUR USERNAME>/DontBeKoi.git .
```

In VS code, you should now see a bunch of folders and files on the left hand side. 

[[images/vsCodeGitClone.png]]

Congrats. You got the code onto your computer.

# Install dependencies

Most projects depend on other projects. That is, us developers use code that other developers have already written. DontBeKoi is no different. 

Install the dependencies by entering the following command into the terminal.

```bash
npm install
```

This will take a while. Enjoy a coffee. Or don't, coffee is gross. Get some ice cream.

When it's done, you should see something like this:

[[images/npmInstall.png]]

Curious how it knows what to get? This project is a node project. All node projects have a file `package.json`. It lists both dependencies and devDependencies, both of which list the libraries needed for this project. Without those libraries, the project won't run. These libraries were downloaded to a new directory node_modules/.

# Environment variables

This program involves configuration that will be different for everyone. For example, you will be using your own discord server, not one of mine, to test your bot with.

In VS Code, there will be a file `.env.sample`. Open it. 

[[images/envSample]]

You need to provide values for each item there. The following sections in the guide will show you how to do that.

First though, you need to make a new env file. This file is, as the name implies, only a sample. The program doesn't even read it. The program instead looks for `.env` file which you need to make. Create a copy of `.env.sample` and save it as `.env`. You can do this in VS code by clicking on the file `.env.sample`, copying it via Ctrl+C, then pasting via Ctrl+V. This creates `.env copy.sample`. Right click the new `.env copy.sample` file then click Rename. Enter `.env`.

[[images/emptyEnv.png]]

# Create a discord server

You need a discord server for your bot to log into. 

# Create discord bot

# Invite your discord bot to your discord server

# Create Google API key

# Deploy

# Create Hello World command

# Add your changes to the official bot
