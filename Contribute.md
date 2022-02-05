# Contribute to Don't Be Koi bot

This guide will walk you through on how to add new commands to the Don't Be Koi bot. 

Short version: 
- fork the project
- make your changes
- submit a pull request

Long version: 
If the short version didn't make sense, this guide is for you. You aren't able to modify the project directly. Instead, you make a copy of this project, make your changes, then send me those changes. If I like it, I'll add your changes to the project.

## Prerequisites

These are the tools I use. But, use whatever you want. The guide however references these tools.

- [Visual Studio Code](https://code.visualstudio.com/download)
- [Your own github account](https://github.com/signup)

## Fork

Since you can't modify the project directly, you need to make a copy of it. You can make all the changes you want without effecting the official project. After all, it's a copy, and it's yours. Do whatever.

That copy is called a fork.

To fork: 

- Login to your github account https://github.com/login 
- Go to the project's github page https://github.com/snoojie/DontBeKoi and click Fork on the top right. 

[[images/gitFork.png]]

Congrats. You have forked the Dont Be Koi repo.

Notice how the original project had URL https://github.com/snoojie/DontBeKoi, and that your forked repo has URL https://github.com/<YOUR USERNAME>/DontBeKoi. Same project name, but you own this forked project!

## Setup your local environment
Open Visual Studio Code. This is an IDE (integrated development environment). It's like MS Word or Notepad for programmers.

When VSCode opens, click Open Folder...
[[images/vsCodeOpenFolder]]

Pick whatever folder you want on your computer to save the code to. This should be a new folder with nothing else inside it. Then click Select Folder. VS Code will reload and show your folder and its files on the left. Of course, there are no files yet, this is just an empty folder, so there's no files to show. In the sample image below, I named my new folder dontBeKoiFork.
[[images/vsCodeLoadedFolder]]

Now we need to get the code from the forked repo to this new folder you made. You can do this by "cloning" that git repo. We will do this through a terminal.

In VS Code, click Terminal in the top menu, then click New Terminal.
[[images/vsCodeNewTerminal]]

There will now be a terminal at the bottom of VS Code. I use Git Bash as my terminal. I don't recall if this is default or not for VS Code. In the image below I circled where VS Code tells me that this is "bash". Other common options are "cmd" for Command Prompt, and Powershell. Most, if not all, of the commands used in this guide will work in any terminal, however if it doesn't work for you check that you are using bash.
[[images/vsCodeOpenTerminal]]

If you aren't using bash and want to switch, click on the down arrow then select the terminal you want to use. Click Git Bash.
[[images/vsCodeChangeTerminal]]

Back to git cloning. We want to clone the forked git repo into the new folder we made. In the terminal, enter
```bash
git clone https://github.com/<YOUR USERNAME>/DontBeKoi .
```

In VS code, you should now see a bunch of folders and files on the left hand side. 
[[images/vsCodeGitClone]]

## Code your new command
TODO

## Submit a pull request
TODO
