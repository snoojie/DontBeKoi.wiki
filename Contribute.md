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
git clone https://github.com/<YOUR USERNAME>/DontBeKoi .
```

In VS code, you should now see a bunch of folders and files on the left hand side. 

[[images/vsCodeGitClone.png]]

Congrats. You got the code onto your computer.

# Setup your local environment

For many development projects, there's configuration you'll need to set that's custom just to you. To see everything you need to configure, open the file `.env.sample`. This is a sample environment file. All these values need to be set in order for the bot to work.

[[images/vsCodeEnvSample.png]]

The program doesn't actually look at `.env.sample`. Instead, it looks for the file `.env`, which doesn't exist. Since it's custom, you'll need to make it. Make a copy of the `.env.sample` file and rename it to `.env`. You can do this in VS Code. In the left panel with the list of all files, click on `.env.sample`. Copy it by pressing Ctrl+C. Then paste it via Ctrl+V. This creates `.env copy.sample`. Right click the new `.env copy.sample` file then click Rename. Enter `.env'.

[[images/emptyEnv.png]]

Let's go through each config item below.

## Create a bot.

Each discord bot has its own ID and token. Think of them as a username and password. When you sign in to something like discord or your email, you have your own username and password. Similar idea here. If I shared the official Dont Be Koi bot's username and password (ID and token) with you, that would like sharing my email's password with you. Bad news. So, you'll need to make your own bot with its own ID and token.

Open the Discord Developer Portal. https://discord.com/developers/applications Click New Application top right. An application is like a container for the bot. A dialog will pop up asking for a name. Name it anything you want! For this guide, I named mine Booger Bot.

[[images/boogerBot.png]]

Click Create. The page will reload to show information about your new discord application. 

Somewhere on the page will be the Application ID. Copy that. That's the bot's username, if you will. Go back to your `.env` file and paste the application ID for `CLIENT_ID`. If you're wondering why the two names, application ID and client ID, welcome to the world of programmers who are indecisive with names. Sometimes you'll see application ID, and other times client ID.

Back to the browser, click Bot on the left. Click Add Bot on the right. Discord will ask if you're sure, say Yes. The page will reload with your bot info. Here you'll see your Token. Click copy. Go back to your `.env` file and enter this token to `BOT_TOKEN`. Your `.env` file should now look something like this. Note, I used fake ID and token, I see you troublemaker.

[[images/envBot.png]]

## Create a discord server

You'll need a discord server to test your bot in. I recommend creating a new one.

Go to https://discord.com/channels/@me and click the plus icon on the left. A `Create a server` dialog will open. Click `Create My Own`. Click `For me and my friends`. Enter a name for the server. It can be anything you want. I named mine BoogerBot Spam. Your new server should be open now.

[[images/discordServerNew.png]]

Every discord server has a unique ID. You'll need this new server's ID. But, by default, discord hides IDs since most people don't care. You need to tell discord to unhide it. Click on the gear icon near your username on the bottom left. This will open User Settings.

[[images/discordUserSettings.png]]

On the left, under App Settings, click Advanced. On the main page, make sure Developer Mode is turned on.

[[images/discordDeveloperMode.png]]

Exit the user settings by clicking the X on the top right.

Now, you can get server IDs. Find your new server on the left hand side. Right click on it, and at the bottom click Copy ID.

[[images/discordCopyId.png]]

Go back to your `.env` file. Paste the ID to `GUILD_ID`. Generally, you'll see discord servers referred to as "guilds".

[[images/envGuildId.png]]

## Database

Dont Be Koi uses a database to store data about discord users and their Google spreadsheets, and also to store all the patterns and kois. The official database uses postgreSQL. You could use another type, but I don't guarantee it will work. Whether this database runs on your computer or elsewhere is up to you. Personally I develop with a database on my own computer, so I am writing this section on how to make a local postgreSQL database. I am assuming you installed postgreSQL with default options and a password of your choosing. If you customized it, or forgot your password, uh, have fun!

In VS Code, in a terminal, enter the following
```bash
psql -U postgres
```

It will ask you for your password. Enter whatever it is.

[[images/psqlLogin.png]]

Create a database. You can name it whatever you want. I'll name mine `dontbekoi`. Enter
```bash
create database <whatever name you want>;
```

So, in my case, I did:
```bash
create database dontbekoi;
```

[[images/psqlCreateDatabase.png]]

While here, create a second database for testing. You can name it whatever, but I named mine dontbekoitest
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

Your `.env` file should look something like this now:

[[images/envDatabase.png]]

## Google API Key

Finally the last config step! In order to read google spreadsheets, you will need an API key from Google.

Open the Google API Console. https://console.developers.google.com/

If this is your first time using the Console, you'll get a dialog welcoming you. Agree to the terms and click Agree and Continue. Everywhere you'll see suggestions of paid for services, credit cards, trails, etc. Don't worry. What we are doing is free. You don't need a credit card. You don't need a free trial. This is permanently free.  

[[images/googleConsoleWelcome.png]]

At the top of the page, click Select a project.

[[images/googleSelectProject.png]]

This will open a dialog box with a list of projects. Make a new project by clicking Add Project on the top right. 

Enter any name you want for the bot. I named mine Booger Bot. If this is your first time in the console, leave the organization as the default. Click Create.

The page will reload. You'll have a notification dialog pop up on the top right. When the new project is ready, you can click Select project.

[[images/googleNewProject.png]]

You should now see the project select at the top.

[[images/googleCreatedProject.png]]

On the left hand side, hover over Api & Services, then click Credentials.

[[images/googleCreds.png]]

At the top, click +Create Credentials, then API key.

[[images/googleCreateCreds.png]]

A dialog will open with your new Google API key. Copy this value. Go back to your `.env` file. Paste this value to `GOOGLE_API_KEY`. Your `.env` file should now be completely filled out.

[[images/envDone.png]]

# Code your new command

TODO

# Submit a pull request

TODO
