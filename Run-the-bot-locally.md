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

[[images/gitClone.png]]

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

You need a discord server for your bot to log into. I recommend creating a new one.

Go to https://discord.com/channels/@me and click the plus icon on the left. A dialog will open. Click Create My Own. Click For me and my friends. Enter a name for the server. It can be anything you want. I named mine BoogerBot Spam. Click Create. Your new server will open now.

[[images/discordServerNew.png]]

Every discord server has a unique ID. You need to get this server's ID and save it as an environment variable. But, by default, discord hides IDs since most people don't care. You need to tell discord to unhide it. Click on the gear icon near your username on the bottom left. This will open User Settings.

[[images/discordUserSettings.png]]

On the left, under App Settings, click Advanced. On the main page, make sure Developer Mode is turned on.

[[images/discordDeveloperMode.png]]

Exit the user settings by clicking the X on the top right.

Now, you can get server IDs. Find your new server on the left hand side. Right click on it, and at the bottom click Copy ID.

[[images/discordCopyId.png]]

Go back to your `.env` file in VS Code. Paste the ID to `GUILD_ID`. Generally, you'll see discord servers referred to as "guilds".

[[images/envGuildId.png]]

If you're wondering, yes, the ID in the above image is fake. You should keep all values you enter in this `.env` file secret.

# Create a discord bot

Each discord bot has its own ID and token. Think of them as a username and password. When you sign in to something like discord or your email, you have your own username and password. Similar idea here. If I shared the official Dont Be Koi bot's username and password (ID and token) with you, that would like sharing my email's password with you. Bad news. So, you'll need to make your own bot with its own ID and token.

Open the Discord Developer Portal. https://discord.com/developers/applications Click New Application top right. An application is like a container for the bot. A dialog will pop up asking for a name. Name it anything you want. For this guide, I named mine Booger Bot (thanks Whyte for the name).

[[images/boogerBot.png]]

Click Create. The page will reload to show information about your new discord application. 

Somewhere on the page will be the Application ID. Copy that. That's the bot's username, if you will. Go back to your `.env` file in VS Code and paste the application ID for `CLIENT_ID`. If you're wondering why the two names application ID and client ID, welcome to the world of programmers who are indecisive with names. Sometimes you'll see application ID, and other times client ID. Same thing.

[[images/envClientId.png]]

Back to the browser, click Bot on the left. Click Add Bot on the right. Discord will ask if you're sure, say Yes. The page will reload with your bot info. Here you'll see your Token. Click copy. Go back to your `.env` file and enter this token to `BOT_TOKEN`.

[[images/envBot.png]]

# Invite your discord bot to your discord server

Now it's time to invite your bot to your discord server. To do that, you need to generate an invite link.

Back in the browser, on the left side click OAuth2. This will expand that list. Underneath OAuth2, click URL Generator.

In the main area, under Scopes, check bot and application.commands.

[[images/discordBotInvite.png]]

Scroll down and you'll see the generated URL. Click the Copy button. The URL will be something like `https://discord.com/api/oauth2/authorize?client_id=12345678901234&permissions=0&scope=bot%20applications.commands` Paste the URL into the browser.

Discord will ask you which server to add the bot to. Select the discord server you made earlier.

[[images/discordBotAllow.png]]

Click Authorize.

Discord will show a captcha. Do that.

Discord will now tell you that your bot is authorized. 

If you go to your discord server, you'll see your bot in the member list. It will be offline, as expected.

[[images/discordBotOffline.png]]

# Database

DontBeKoi uses a database to store data about discord users and their Google spreadsheets, and also to store all the patterns and kois. The official database uses postgreSQL. You could use another type, but I don't guarantee it will work. Whether your database runs on your computer or elsewhere is up to you. Personally I develop with a database on my own computer, so I am writing this section on how to make a local postgreSQL database. I am assuming you installed postgreSQL with default options and a password of your choosing. If you customized it, or forgot your password, uh, have fun!

In a terminal, enter the following
```bash
psql -U postgres
```

It will ask you for your password. Enter whatever it is.

[[images/psqlLogin.png]]

Create a database. You can name it whatever you want. I named mine `dontbekoi`. Type

```bash
create database <whatever name you want>;
```

So, in my case, I did:

```bash
create database dontbekoi;
```

Note you can see the list of databases you have so far with the following command.

```bash
\l
```

[[images/psqlCreateDatabase.png]]

While here, create a second database to be used for unit testing. You could technically use the same database, but running tests will clear all data so you'll lose data like your users. If you decide to make a second database (you should), you can name it whatever. I named mine dontbekoitest.

```bash
create database dontbekoi;
```

We're done using psql. Type the following command to exit.

```bash
\q
```

Go back to your `.env` file. If you installed postgreSQL with defaults and used the same names I did, you can set your database URLs to the following: 

```
DATABASE_URL=postgres://postgres:<YOUR PASSWORD>@localhost:5432/dontbekoi
TEST_DATABASE_URL=postgres://postgres:<YOUR PASSWORD>@localhost:5432/dontbekoitest
```

Change the port, database names, etc, if you used something different.

Your `.env` file should look something like this now:

[[images/envDatabase.png]]

# Create Google API key

In order to read google spreadsheets, you will need an API key from Google.

Open the Google API Console. https://console.developers.google.com/

If this is your first time using the Console, you'll get a dialog welcoming you. Agree to the terms and click Agree and Continue. 

Everywhere you'll see suggestions of paid for services, credit cards, trials, etc. Don't worry. What we are doing is free. You don't need a credit card. You don't need a free trial. This is permanently free.  

[[images/googleConsoleWelcome.png]]

At the top of the page, click Select a project.

[[images/googleSelectProject.png]]

This will open a dialog box with a list of projects. Make a new project by clicking Add Project on the top right. 

Enter any name you want for the project. I named mine Booger Bot. If this is your first time in the console, leave the organization as the default. Click Create.

[[images/googleNewProject.png]]

The page will reload. You'll have a notification dialog pop up on the top right. When the new project is ready, you can click Select project.

[[images/googleNotification.png]]

You should now see the project select at the top.

[[images/googleCreatedProject.png]]

On the left hand side, hover over Api & Services, then click Credentials.

[[images/googleCreds.png]]

At the top, click +Create Credentials, then API key.

[[images/googleCreateCreds.png]]

A dialog will open with your new Google API key. Copy this value. Go back to your `.env` file. Paste this value to `GOOGLE_API_KEY`. Your `.env` file should now be completely filled out if you've been following this guide in order.

[[images/envDone.png]]

One last thing though, you need to enable Google Sheets API for the Google project. On the left side, click Enabled APIs & services. At the top, click + Enable APIs and Services.

[[images/googleEnableApi.png]]

In the search box, type `Sheets` and enter. You should see a result for Google Sheets API.

[[images/googleSheetsApi.png]]

Click on the Google Sheets API result. Click the Enable button.

# Deploy

There's two ways to deploy. A developer friendly type of deployment, and a production level of deployment. 

## Prod deployment

In VS Code terminal, run the following command

```bash
npm run prod
```

This may take a while. Your terminal may look like this image below. Wait. Patience.

[[images/npmRunProdWait.png]]

Finally you should see messages about the program running. When you see the message `Bot is ready!`, it's running!

[[images/npmRunProdSuccess.png]]

If you make any changes to your code, you will need to stop the program and restart it. In VS Code terminal, you can stop the program with Ctrl+C. You will now be able to enter commands in terminal again.

[[images/npmRunProdStop.png]]

Now you can start the program again, with the same `npm run prod` command as before. The program will now have your changes.

## Dev deployment

Some developers, like me, get annoyed having to constantly stop and start and stop and start programs. We prefer having the program restart whenever any file changes. Instead of the prod command above, try this command instead:

```bash
npm run dev
```

Like the prod version, this will take a while. Just like before, once you see the `Bot is ready!` message, it's ready.

[[images/npmRunDev.png]]

When you make a change to a file and save it, you'll see the program auto detecting that change and restarting. No need to stop the program yourself. 

[[images/npmRunDevRestart.png]]

Note, this will only detect changes to file, not new files. If you add a new file, you will need to manually stop the program and start it.

# Interact with the bot

The program is running, so your bot should be online.

Go to your discord server. Type the slash key `/`. You should see the commands you're familar with, like /who. Congrats! Your bot is running!

[[images/botCommands.png]]

# Create Hello World command

# Add your changes to the official bot
