This guide will walk you through on how to add new commands to the Don't Be Koi bot. 

Short version: 
- fork the project
- make your changes
- submit a pull request

Long version: 
If the short version didn't make sense, this guide is for you. You aren't able to modify the project directly. Instead, you make a copy of this project, make your changes, then send me those changes. If I like it, I'll add your changes to the project.

# Prerequisites

These are the tools I use. Use whatever you want, but this guide references these.

- [Visual Studio Code](https://code.visualstudio.com/download)
- [PostgreSQL](https://www.postgresql.org/download/windows/)
- [Your own github account](https://github.com/signup)
- [Your own discord account; very strange you're here if you don't have one](https://discord.com/register)
- [Your own google account; do you really not have one?](https://accounts.google.com/signup)

# Fork

Since you can't modify the project directly, you need to make a copy of it. You can make all the changes you want without effecting the official project. After all, it's a copy, and it's yours to do whatever with.

That copy is called a fork.

To fork, first login to your github account https://github.com/login Then go to the project's github page https://github.com/snoojie/DontBeKoi and click Fork on the top right. 

[[images/gitFork.png]]

Congrats. You have forked the Dont Be Koi git repository.

Notice how the original repo had URL `https://github.com/snoojie/DontBeKoi`, and that your forked repo has URL `https://github.com/<YOUR USERNAME>/DontBeKoi`. Same project name, but you own this forked repo it will have your username.

# Clone

You made a copy of the git repository. Now you need the code from that copy so you can actually write some code. You do this by "cloning".

## Open new folder in VS Code

Before we clone, let's set up Visual Studio Code. It's an IDE (integrated development environment). It's like MS Word or Notepad for programmers.

Open VS code. When it does, click Open Folder...

[[images/vsCodeOpenFolder.png]]

Pick whatever folder you want on your computer to save the code to. This should be a new folder with nothing inside it. For the images in this project, I made a new folder called dontBeKoiFork, but you can name it whatever you want. Then, click Select Folder. VS Code will reload and show your folder and its files on the left. Of course, there are no files yet, this is just an empty folder, so there's no files to show.

## Open terminal in VS Code

You can execute git commands through a terminal, which you can open in VS Code. 

In VS Code, click Terminal in the top menu, then click New Terminal.

[[images/vsCodeNewTerminal.png]]

There will now be a terminal at the bottom of VS Code. I use Git Bash as my terminal. I don't recall if this is default or not for VS Code. In the image below I circled where VS Code tells me that this is "bash". Other common options are "cmd" for Command Prompt, and Powershell. Most, if not all, of the commands used in this guide will work in any terminal, however if it doesn't work for you check that you are using bash.

[[images/vsCodeOpenTerminal.png]]

If you aren't using bash and want to switch, click on the down arrow then select the terminal you want to use. Click Git Bash.

[[images/vsCodeChangeTerminal.png]]

## Git cloning 

Finally you can clone your repo. The command below will clone it into the new folder you made (dontBeKoiFork in the images). In the terminal, enter

```bash
git clone https://github.com/<YOUR USERNAME>/DontBeKoi.git .
```

In VS code, you should now see a bunch of folders and files on the left hand side. 

[[images/vsCodeGitClone.png]]

Congrats. You got the code onto your computer.

# Setup your local environment

[[Check out the wiki page on this.|Local-Environment]]

# Code your new command

## Install node libraries

You have the code. You have your environment variables set up. Just one more thing: Install libraries this project relies on. This is a node project, so there's a handy command to install everything. Type the following in VS Code's terminal.

```bash
npm install
```

Curious how it knows what to get? The project is a node project. So, it has file `package.json`. It lists both dependencies and devDependencies, both of which list the libraries needed for this project. Without those libraries, the project won't run.

## Create a new command

Finally! 

Let's take a quick look at the project structure. There's a directory `src` where all the code lives. 

[[images/src]]

[[images/npmInstall.png]]

todo

# Updating your fork

Your fork is only a copy of the official repo at a specific point in time. Eventually, the original repo will have updates that your fork won't have. Occasionally you will want to add these changes to your fork so your project is up to date.

Tell your git about the original repo. We will call it `upstream`. In VS Code terminal, enter the following command.

```bash
git remote add upstream https://github.com/snoojie/DontBeKoi.git
```

todo
```bash
git fetch upstream
git checkout main
git merge upstream/master
```


# Submit a pull request

TODO
