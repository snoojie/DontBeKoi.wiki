This guide will walk you through on how to run the DontBeKoi program locally so you can develop on it and make changes. 

The guide is written for new/junior devs. Note that although I do work as a software engineer, I only make discord bots as a hobby. There may be some bad practices here. Feel free to call them out.

# Prerequisites

## Programs

Install the following programs:

- [Git](https://git-scm.com/downloads)
- [NodeJS](https://nodejs.org)
- [Visual Studio Code](https://code.visualstudio.com/download)
- [PostgreSQL](https://www.postgresql.org/download/)

Choosing the default option on each program is fine.

### PostgreSQL

When you install PostgreSQL, you'll need to create a password. Don't forget it. 

After it is installed, you will need to add psql to your PATH.

These instructions assume you're using Windows. 

First, let's find where psql was installed on your computer. For me, it's `C:\Program Files\PostgreSQL\14\bin`. If the version of PostgreSQL you installed is not 14, change that number.

Note the PostgreSQL site told you what you installed. In the image below, if you installed this version, you got version 14. 

![install PostgreSQL](images/install/postgreSqlVersion.png)

Now that you know where psql was installed to, you need to add it to your path. Click on the search icon on the bottom left of your screen, then search "environment variables". You should see a result for editting system environment variables. 

![windows search for editting system environment variables](images/windows//searchEnvironmentVariables.png)

Click that. You'll get a popup called System Properties. At the bottom, click Environment Variables...

![system properties popup with environment variables button highlighted](images/windows/systemProperties.png)

A new popup, called Environment Variables, will open. The bottom half shows your system variables. In that list you'll see `Path` on the left. Double click on `Path`.

Yay more popups! On the right side, click New. Enter the directory your psql was installed to.

![windows path includes psql directory](images/windows/psqlInPath.png)

Click Ok. That popup will close. Click OK. All the popups should be gone now.

## Accounts

You will also need to have the following accounts:

- [GitHub](https://github.com/signup)
- [Discord](https://discord.com/register)
- [Google](https://accounts.google.com/signup)

If you didn't already have a discord or google account, are you sure you're in the right place?

# Setup

There's a ton of setup to do to get the program running. Patience.

## Setup Visual Studio Code

Visual Studio Code, or just VS Code, is an IDE (integrated development environment). It's like MS Word, but for programmers.

### Create a new project

Open VS code. Click Open Folder...

![highlighted the Open Folder button in VS Code](images/vsCode/openFolderButton.png)

Pick whatever folder you want on your computer to save the code to. This should be a new folder with nothing inside it. For the images in this project, I made a new folder called `dontBeKoiFork`, but you can name it whatever you want. 

Click Select Folder. VS Code will reload and show your folder and its files on the left. Of course, there are no files yet as this is just an empty folder. Eventually, all the code for the program will be here in this new folder.

![VS Code explorer](images/vsCode/explorer.png)

### Open terminal

You will need a terminal to execute commands in. In VS Code, click Terminal in the top menu, then click New Terminal.

![new Terminal button in VS Code](images/vsCode/newTerminalButton.png)

There will now be a terminal at the bottom of VS Code. 

Side note: I use Git Bash as my terminal. In the image below I highlighted where VS Code tells me that this is "bash". Other common options are "cmd" for Command Prompt, and "Powershell". Some of the commands shown in this guide may not work in cmd or Powershell. If your commands are not working, make sure you're using bash.

![highlighted the type of terminal open in VS Code](images/vsCode/terminalType.png)

If you aren't using bash and want to switch, click on the down arrow to select the terminal you want to use. Click Git Bash.

![change terminal in VS Code](images/vsCode/changeTerminal.png)

## Get the code

You now have an empty project in VS Code. You just need the code to add to it.

Fork this repo and clone it. No idea what I just said? I'll walk you through it.

### What is Git?

First, some quick background on what Git is. 

Say you're writing a document. At some point, you realize you messed up the formatting but don't know how. You curse and scream, fighting to fix it. Wouldn't it be nice if you could compare your now broken document to an earlier version that you know worked, so you can figure out how to fix it? Or, instead, just revert the doc to an earlier save that you know worked?

That's what Git does. It's a container, or "repository", for files with a "revision history". You "commit" file changes, and can "revert" back to previous commits if needed. You can also view all the changes you've made before committing a file.

Now let's say you want to work on those files together with someone else. One day, you open the shared file and realize your friend deleted some work you did. Oops. It would've been nice if you could share that revision history. That's what GitHub does. GitHub stores git repositories so people can collaborate on a collection of files.

### Fork

Imagine the madness if anyone and everyone could change the code in the DontBeKoi git repo. People would break it. So, only I can actually change it. You can make a copy though, change that to your heart's content, then submit the changes to me. If I like it, I'll save those changes to the DontBeKoi repo.

That copy is called a fork.

To fork, first login to your GitHub account https://github.com/login then go to this project's GitHub page https://github.com/snoojie/DontBeKoi and click Fork on the top right. 

![fork button on a git repo in GitHub](images/github/forkButton.png)

Congrats. You have forked the DontBeKoi git repository.

Notice how the original repo had URL `https://github.com/snoojie/DontBeKoi`, and that your forked repo has URL `https://github.com/<YOUR USERNAME>/DontBeKoi`. Same project name, but you own this forked repo so it will have your username instead of mine.

Don't worry about accidentally changing any files in the original repo. You can't. Do whatever you want with this fork. It's 100% yours.

### Clone

You have a fork on GitHub, but still need to get that code into VS Code. You do this by "cloning" the fork you made.

Go to the terminal in VS Code. Enter the command below. This will download, or "clone", the code to the folder you made earlier.

```bash
git clone https://github.com/<YOUR USERNAME>/DontBeKoi.git .
```

In VS code, you should now see a bunch of folders and files on the left hand side. 

![cloning a git repo](images/vsCode/gitClone.png)

Congrats. You got the code onto your computer.

## Install dependencies

Often, projects depend on other projects. That is, us developers use code that other developers have already written. DontBeKoi is no different. 

Install the dependencies by entering the following command into the terminal.

```bash
npm install
```

This will take a while. Enjoy a coffee. Or don't, coffee is gross. Get some ice cream.

When it's done, you should see something like this:

![Executing npm install](images/npm/install.png)

Curious how it knows what to get? This project is a node project. All node projects have a file `package.json`. It lists both dependencies and devDependencies, both of which list the libraries needed for this project. Without those libraries, the project won't run. These libraries were downloaded to a new directory `node_modules/`.

## Environment variables

This program involves configuration that will be different for everyone. For example, you will be using your own discord server to test your bot with.

In VS Code, there will be a file `.env.sample`. Open it. 

![sample env file](images/env/sample.png)

You need to provide values for each item there. The following sections in the guide will show you how to do that.

First though, you need to make a new env file. This file is, as the name implies, only a sample. The program doesn't even read it. The program instead looks for a file named `.env` which you need to make. Create a copy of `.env.sample` and save it as `.env`. You can do this in VS code by clicking on the file `.env.sample`, copying it via Ctrl+C, then pasting via Ctrl+V. This creates `.env copy.sample` file. Right click on the new file, click Rename, and enter `.env`.

![empty env file](images/env/empty.png)

## Discord

You can't use the DontBeKoi bot to develop with. Otherwise everyone who uses it would see your changes right away, even if it's broken. You will need to make a new bot. You will also need a discord server to invite your bot to. 

### Create a discord server

Go to https://discord.com/channels/@me and click the plus icon on the left. A dialog will open. Click Create My Own. Click For me and my friends. Enter a name for the server. It can be anything you want. I named mine BoogerBot Spam. Click Create. Your new server will open now.

![welcome message on a new discord server](images/discord/serverWelcome.png)

Every discord server has a unique ID. You need to get this server's ID and save it as an environment variable. But, by default, discord hides IDs since most people don't care. You need to tell discord to unhide it. Click on the gear icon near your username on the bottom left. This will open User Settings.

![discord user settings button](images/discord/userSettingsButton.png)

On the left, under App Settings, click Advanced. On the main page, make sure Developer Mode is turned on.

![enabling developer mode on discord user settings](images/discord/developerModeSetting.png)

Exit the user settings by clicking the X on the top right.

Now, you can get server IDs. Find your new server on the left hand side. Right click on it, and at the bottom click Copy ID.

![copy ID button on a discord server](images/discord/serverId.png)

Go back to your `.env` file in VS Code. Paste the ID to `GUILD_ID`. Generally, you'll see discord servers referred to as "guilds".

![setting GUILD_ID in env file](images/env/guildId.png)

If you're wondering, yes, the ID in the above image is fake.

### Create a discord bot

Each discord bot has its own ID and token. Think of them as a username and password. When you sign in to something like discord or your email, you have your own username and password. Similar idea here. If I shared the official DontBeKoi bot's ID and token with you, that would like sharing my email's password with you. Bad news. So, you'll need to make your own bot with its own ID and token.

Open the Discord Developer Portal. https://discord.com/developers/applications Click New Application at the top right. An application is like a container for a bot. A dialog will pop up asking for a name. Name it anything you want. For this guide, I named mine Booger Bot (thanks Whyte for the name).

![creating new discord application](images/discord/createNewApp.png)

Click Create. The page will reload to show information about your new discord application. 

Somewhere on the page will be the Application ID. Copy that. That's the bot's username, if you will. Go back to your `.env` file in VS Code and paste the application ID for `CLIENT_ID`. If you're wondering why the two names, application ID and client ID, welcome to the world of programmers who are indecisive with names. Sometimes you'll see application ID, and other times client ID. Same thing.

![setting CLIENT_ID in env file](images/env/clientId.png)

Back to the browser, click Bot on the left. Click Add Bot on the right. Discord will ask if you're sure. Click Yes. The page will reload with your bot info. Here you'll see your Token. Click Copy. Go back to your `.env` file and enter this token to `BOT_TOKEN`.

![setting BOT_TOKEN in env file](images/env/botToken.png)

And yes, all these values shown in the images are fake. You should keep your `.env` file a secret. You wouldn't share your email password with anyone, right? 

### Invite your discord bot to your discord server

You have both a discord server and a bot, so it's time to invite your bot to your server. To do that, you need to generate an invite link.

Back in the browser, on the left side click OAuth2. This will expand that list. Underneath OAuth2, click URL Generator.

In the main area, under Scopes, check bot and application.commands.

![discord app url generator](images/discord/urlGenerator.png)

Scroll down and you'll see the generated URL. Click the Copy button. The URL will be something like `https://discord.com/api/oauth2/authorize?client_id=12345678901234&permissions=0&scope=bot%20applications.commands` Paste the URL into the browser.

Discord will ask you which server to add the bot to. Select the discord server you made earlier.

![discord requesting permission to invite a bot to a server](images/discord/addBotToServer.png)

Click Authorize. Discord will show a captcha. Do that. Discord will now tell you that your bot is authorized. 

If you go to your discord server, you'll see your bot in the member list. It will be offline, as expected.

![discord server showing the bot is offline in the member list](images/bot/offline.png)

## Database

DontBeKoi uses a database to store data about discord users and their Google spreadsheets, and also to store all the patterns and kois. The official database uses postgreSQL. You could use another type, but I don't guarantee it will work. Whether your database runs on your computer or elsewhere is up to you. Personally I develop with a database on my own computer, so I am writing this section on how to make a local postgreSQL database. I am assuming you installed postgreSQL with default options and a password of your choosing. If you customized it, or forgot your password, uh, have fun!

In a terminal, enter the following
```bash
psql -U postgres
```

It will ask you for your password. Enter whatever it is.

![login to psql](images/psql/login.png)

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

![creating database in psql](images/psql/createDatabase.png)

While here, create a second database to be used for unit testing. You could technically use the same database, but running tests will clear all data so you'll lose data like your users. If you decide to make a second database (you should), you can name it whatever. I named mine dontbekoitest.

```bash
create database dontbekoitest;
```

You're done using psql. Type the following command to exit.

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

![env file with database URLs set](images/env/database.png)

## Google API key

In order to read google spreadsheets, you will need an API key from Google.

Open the Google API Console. https://console.developers.google.com/

If this is your first time using the Console, you'll get a dialog welcoming you. Agree to the terms and click Agree and Continue. 

Everywhere you'll see suggestions of paid for services, credit cards, trials, etc. Don't worry. What we are doing is free. You don't need a credit card. You don't need a free trial. This is permanently free.  

![welcome dialog in Google console](images/google/welcome.png)

At the top of the page, click Select a project.

![select project button in Google console](images/google/selectProjectButton.png)

This will open a dialog box with a list of projects. Make a new project by clicking Add Project on the top right. 

Enter any name you want for the project. I named mine Booger Bot. If this is your first time in the console, leave the organization as the default. Click Create.

![create new project screen in Google console](images/google/newProject.png)

The page will reload. You'll have a notification dialog pop up on the top right. When the new project is ready, click Select Project.

![notification of a project in Google console](images/google/notification.png)

You should now see the project selected at the top.

![selected project in Google console](images/google/selectedProject.png)

On the left hand side, hover over Api & Services, then click Credentials.

![Credentials navigation button in Google console](images/google/credentialsButton.png)

At the top, click +Create Credentials, then API key.

![create credentials button in Google console](images/google/createCredentialsButton.png)

A dialog will open with your new Google API key. Copy this value. Go back to your `.env` file. Paste this value to `GOOGLE_API_KEY`. Your `.env` file should now be completely filled out if you've been following this guide in order.

![setting Google API key in env file](images/env/complete.png)

One last thing though, you need to enable Google Sheets API for the Google project. Back in the browser, on the left side, click Enabled APIs & services (note it may say "Dashboard" instead). At the top, click +Enable APIs and Services.

![enable API and services button in Google console](images/google/enableApi.png)

In the search box, enter `Sheets`. You should see a result for Google Sheets API.

![search results found Sheets in the API library of Google console](images/google/sheetsSearchResult.png)

Click on the Google Sheets API result. Click the Enable button.

Finally the setup is done!

# Deploy

With the setup out of the way, you can finally run the code and use your bot.

## Start the bot

In a terminal in VS Code, enter the following command:

```bash
npm run dev
```

You terminal may look like the image below. Not very exciting. Patience, it's still chugging along.

![executing npm run dev](images/npm/runDevWait.png)

Eventually, you'll see messages indicating the program is running. Hopefully, eventually you'll get the message "Bot is ready!".

![successful execution of npm run dev](images/npm/runDev.png)

## Interact with the bot

The program is running, so your bot should be online.

Go to your discord server. Type the slash key `/`. You should see the commands you're familar with, like `/who` and `/google`.

![list of bot commands in discord server](images/bot/commandList.png)

Congrats! Your bot is working!

## Stop the bot

Go back to VS Code. You may notice that the terminal looks like it's "hanging". That is, the program never finishes, so you can't execute anymore commands in the terminal. Well, that's true. The program doesn't end. Your bot is only online for as long as your program runs. 

When you want to take your bot offline, click in your terminal and type Ctrl+C. Generally, if you have any command in a terminal that's just hanging, Ctrl+C will kill it.

![terminated execution of npm run dev](images/npm/runDevStop.png)

Alternatively, you could also close the terminal.

## Restart the bot

Handy thing about `npm run dev`: it knows when you make changes to the program. If you change a file, the bot will automatically restart.

Unfortunately, if you create a new file, the program won't restart. It only "watches" existing files for changes. We'll see this more later in the [Program new command](#Program-new-command) section.

# Create a new command

Finally, time for programming!

## Background

Or not. Let's go over some background first.

### What is a command?

`/who` and `/google` are called "slash commands". You'll see the word "command" referenced frequently, since the entire point of this guide is to show you how to program a new command.

### Goal

This guide will walk you through how to make a new "Hello World" command. "Hello World" is common among starter projects, as the goal is to print "Hello World!" Can't get much easier than that.

You will make a `/hello` command. Whenever someone enters `/hello` in discord, your bot will reply with "Hello World!"

### Project structure.

The code is in the `src/` directory. All commands are in the `src/commands/` directory. Each file there represents one command. In the image below, you can see there are two commands: `who` and `google`.

![src and src/commands directory](images/vsCode/src.png)

The project is written in TypeScript, hence why the files have the extension `.ts`. If you're unfamilar with TypeScript but know of JavaScript, think of TypeScript as JavaScript on steroids. Sorta. Kinda. Not really. Sure.

## Hello World

Create a new file for the new command. Right click the `src/commands/` directory and click New File. Name it `hello.ts`. You can actually name it whatever you want, but I'll be referring to this new file by the `hello.ts` name.

Copy and paste the following text into your new `hello.ts` file.

```Typescript
import { Command } from "../command";

const HelloCommand: Command = {

    name: "hello",

    description: "Say hello.",
    
    execute: async function (): Promise<string> 
    {
        return "Hello World!";
    }
};

export default HelloCommand;
```

Press Ctrl+S to save the file.

### Run the program

I will go over what is happening here soon. But first, run the program. You can do so by entering the following in the terminal:

```bash
npm run dev
```

Wait until you see the message `The bot is ready!`, then go to your discord server. Enter `/hello` and see what happens.

![bot responds to /hello in discord server with hello world](images/helloWorld/responseInDiscord.png)

Go back to your terminal. You'll notice new messages, or "logs". Anytime a user interacts with your bot, you'll see who it was, what command they used, and how long it took.

![log of command in terminal](images/helloWorld/log.png)

### Code Explanation

So what is actually happening in this code?

You created an object named HelloCommand. You claimed this object is of type Command and has three properties: name, description, and execute.

At minimum, that's the requirement for all commands. A command must be of type, well, Command. Shocking. Each Command will have the three properties name, description, and execute. It can have more properties, but those three are required.

#### name property

The name property is what you type into discord after the slash. Notice you set name to `"hello"`, and that in discord you typed `/hello`. Try changing the name to something else and see what happens.

```Typescript
import { Command } from "../command";

const HelloCommand: Command = {

    name: "cat",

    description: "Say hello.",
    
    execute: async function (): Promise<string> 
    {
        return "Hello World!";
    }
};

export default HelloCommand;
```

Typing `/hello` in the discord server doesn't work anymore, but `/cat` does!

![bot responding to /cat in discord](images/helloWorld/botRespondingToCat.png)

#### description property

The description property describes what this command does. When someone on discord looks at the command list, they'll see this description. Try it out. In discord, type `/hello` but don't hit enter. You'll see the description.

![/hello description in discord](images/helloWorld/description.png)

#### execute property

The execute property is where the real magic happens. This is where you program whatever you want your command to do. Whenever a user types `/hello`, the command gets "executed".

Ultimately, this method needs to return some text to display back in discord. Notice that right now, it returns `"Hello World!"`. If you go to discord, you'll see the bot indeeds does respond with "Hello World!" Try changing the message it returns and see what happens.

#### export

Did you notice that you didn't have to do anything to tell the program that you added a new command? The program just automatically knew. 

Note the last line,

```Typescript
export default HelloCommand;
```

After you created the object HelloCommand, you then exported it. When the program starts, it scans the `src/commands/` directory. It imports any commands that were exported, like your HelloCommand. It then deploys the commands to discord so people can type slash whatever. It also listens for when someone enters a slash command, and then calls `execute` on the command. You don't need to do any of this hookup. It's automatic.

This automation comes at a price. There is a lot more you can do with commands that the DontBeKoi project doesn't support. If you want something else, add support for it or let me know. I've been adding features as commands need them.

## Handling errors

Eventually, you'll see angry red messages in your terminal because the program failed to start. You may have already seen some errors. Let's show some errors in action.

### Example 1 of an error

Remove the name property from your HelloCommand but don't save the file yet.

```Typescript
import { Command } from "../command";

const HelloCommand: Command = {

    description: "Say hello.",
    
    execute: async function (): Promise<string> 
    {
        return "Hello World!";
    }
};

export default HelloCommand;
```

Already, VS Code is screaming at you that there is an error.

On the left panel with your files, you'll see `hello.ts` is highlighted red. This red highlight signals something is wrong. 

By the scrollbar all the way to the right, you'll see a red rectangle. That rectangle is showing you where in the file there is an error.

In the file itself, you will see a red squiggly line below the word HelloCommand. This means something is wrong with this object. Hover over the word HelloCommand and you'll see a description of the error. 

In the bottom panel where you have the terminal, there's another tab called Problems. It will now have a number 1 next to it, meaning there's one problem. If you click that tab, you'll see a description of the error.

![error in VS Code](images/helloWorld/error.png)

A Command must have the name property. That is why you now see an error saying Command requires the name property, but your object is missing it. 

For fun, go back to your terminal tab. Save the file and watch your terminal explode. Gross right? Listen to VS Code when it tells you there is a problem. Fix it. Put the name property back in.

### Example 2 of an error

VS Code won't be able to tell you of every error. Let's generate one of those.

Set the value of the name property to "who", but don't save the file yet.

```Typescript
import { Command } from "../command";

const HelloCommand: Command = {

    name: "who",

    description: "Say hello.",
    
    execute: async function (): Promise<string> 
    {
        return "Hello World!";
    }
};

export default HelloCommand;
```

Note that there already is a `/who` command, which is defined by the `who.ts` file. VS Code sees no problem with having two commands of the same name, so it thinks what you are doing is fine. But no, no it is not. You cannot have multiple commands of the same name. That wouldn't make sense. 

Now save the file. Watch the terminal.

Notice that first red line? It tells you exactly why there is an issue. 

`Error: Cannot initialize commands with duplicate names. who`

Hopefully, any error you come across has a descriptive message like that. Unfortunately, some of them won't. If you come across those, let me know. Or, you can fix it yourself.

If you're curious, the greyer red lines are the "stacktrace" of an error. It tells you which program file and what line number found the error.

Fix the name of your HelloCommand. Save the file. It will work again.

## Command interaction

When someone on discord enters `/hello`, they create an "interaction" with your bot. This interaction has tons of information, such as who initiated that interaction. Update HelloCommand to say "Hello" and that user's name. So, if user Cameron enters `/hello`, have the bot respond with "Hello Cameron!"

Remember the execute function? Although we previously showed that function didn't take any parameters, it actually does. It accepts the interaction that triggered it. Add it in.

```Typescript
execute: async function (interaction: CommandInteraction): Promise<string> 
```

You should see a red squiggly under CommandInteraction. Basically, CommandInteraction is an unknown thing. We need to specify what CommandInteraction is. At the top of the file, add the following line:

```Typescript
import { CommandInteraction } from "discord.js";
```

This says CommandInteraction is in fact a thing, and can be found from the library "discord.js". ([Remember the libraries you installed earlier?](#install-dependencies))

Red squiggly is gone. But, there's a yellow squiggly under interaction now. A yellow squiggly is kind of like an error, but not really. It's a warning. Hover over it and it will tell you that the interaction object is never used. Technically that's not an error. You could run the program with that yellow squiggly no problem.

But, the project is set up so you can't do that. Sorry. Not really. Try it, save the file and watch the errors in the terminal. Don't like it? Want to run the program anyway becuase it's "only" a warning? Figure out how then. Don't know how? Too bad.

Anyway, let's address this yellow squiggly warning thing by actually using the interaction object. Replace the line `return "Hello World!";` with `return "Hello " + interaction.`. Type that in, don't paste it. You'll see a dropdown show up when you type that last period.

![VS Code intellisense](images/vsCode/intellisense.png)

This dropdown is a list of all the goodies on the interaction object. Type `user` and you'll see it start to autocomplete. Type another period, and you'll see all the properties on the user object. We want the user's name, so use `username`.

Your complete file should now look like this:

```Typescript
import { CommandInteraction } from "discord.js";
import { Command } from "../command";

const HelloCommand: Command = {

    name: "hello",

    description: "Say hello.",
    
    execute: async function (interaction: CommandInteraction): Promise<string> 
    {
        return "Hello " + interaction.user.username;
    }
};

export default HelloCommand;
```

Save the file. Wait until the bot is ready. Go to discord and enter `/hello` and watch the bot say hello to you.

![bot saying Hello boogerBotter in discord](images/helloWorld/helloBooger.png)

## Command options

Sometimes you need to allow a discord user to provide some sort of parameter to the bot. This is called an "option". For example, the `/who` command you are familar with has two options: `color` and `pattern`.

Change HelloCommand again. Instead of saying Hello to whoever typed `/hello`, have it say hello to someone else. For example, if Bob enters `/hello to:Jen`, the bot will respond, "Jen, Bob says hello!".

### Option property

So far, your command only has three properties: name, description, and execute. Those three are required. But, there are additional properties available. One of them is the options property.

Add the following line after the description property.

```Typescript
options: [ { name: "to", description: "Who to say hello to. "} ],
```

The options property is a list of options. In this case, we only need one command, so our list has only one element. 

Each option has two properties: name and description. This is similar to a Command's properties. The name is what the user types in discord. The description is visible to the user as they type in that option. 

Your file should now look like this:

```Typescript
import { CommandInteraction } from "discord.js";
import { Command } from "../command";

const HelloCommand: Command = {

    name: "hello",

    description: "Say hello.",

    options: [ { name: "to", description: "Who to say hello to. "} ],
    
    execute: async function (interaction: CommandInteraction): Promise<string> 
    {
        return "Hello " + interaction.user.username;
    }
};

export default HelloCommand;
```

Save the file. When the bot is ready, go to discord and type "/hello". You'll see the "to" option is now available. Now type "/hello to", and you'll see the description for the to option.

![/hello to option in discord](images/helloWorld/optionInDiscord.png)

Of course, the bot doesn't do anything with whatever you provide to the "to" option. Let's fix that. 

You can get the text the user provided to the "to" option from the interaction object. Replace your execute function with the following:

```Typescript
execute: async function (interaction: CommandInteraction): Promise<string> 
{
    const TO: string = interaction.options.getString("to") || "";
    return TO + ", " +  interaction.user.username + " says hello!";
}
```

In this code snippet, `interaction.options.getString("to")` returns whatever the user typed.

Notice that the line has ` || ""`. Try removing it and see what happens. You'll get the error `Type 'string | null' is not assignable to type 'string'.` We declared our TO object as a string, however the getString method returns a string or null. After all, if you do `interaction.options.getString("gibberish! I am not a real option!")`, it'll return null as that's not a real option.

There are several ways around this issue. Doing ` || ""` tells the code that if getString does not return a valid string, then set TO to an empty string. 

Your file should now look like this:

```Typescript
import { CommandInteraction } from "discord.js";
import { Command } from "../command";

const HelloCommand: Command = {

    name: "hello",

    description: "Say hello.",

    options: [ { name: "to", description: "Who to say hello to. "} ],
    
    execute: async function (interaction: CommandInteraction): Promise<string> 
    {
        const TO: string = interaction.options.getString("to") || "";
        return TO + ", " +  interaction.user.username + " says hello!";
    }
};

export default HelloCommand;
```

Save the file. Wait for the bot to be ready. Go to discord. Try out the hello command.

![bot saying hello to Lucy in discord](images/helloWorld/helloLucy.png)

# Unit testing

TODO. Will write this at a later date...

# Add your changes to the official bot

TODO. Will write this at a later date.