# Prerequisites

If you haven't yet, you need to do the following:

- Clone either the official git repo or your own forked git repo. For more info, check out the wiki on [[forking|Contribute#Fork]] and on [[cloning|Contribute#Clone]].

- Set up your environment variables. For more info, check out the wiki on [[setting up your local environment|Local-Environment]].

- Install dependency libraries. More info just below.

## Install dependency libraries

You have the code. You have your environment variables set up. Just one more thing: Install libraries this project relies on. This is a node project, so there's a handy command to install everything. Type the following in VS Code's terminal.

```bash
npm install
```

This will take a while. When it's done, you should see something like this:

[[images/npmInstall.png]]

Curious how it knows what to get? All node projects have a file `package.json`. It lists both dependencies and devDependencies, both of which list the libraries needed for this project. Without those libraries, the project won't run.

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

Now you start the program again, with the same `npm run prod` command as before. 

## Dev deployment

Some developers, like me, get annoyed having to constantly stop and start and stop and start programs. We prefer having the program restart whenever any file changes. Instead of the prod command above, try this command instead:

```bash
npm run dev
```

Like with the prod version, wait, this will take a while. Just like before, once you see the `Bot is ready!` message, it's ready.

[[images/npmRunDev.png]]

When you make a change to a file and save it, you'll see the program auto detecting that change and restarting.

[[images/npmRunDevRestart.png]]

# Interact with your bot

Do a sanity check that the bot is actually working. Go to your discord server that you deployed your bot to. Type just the slash key `/`. You should see the commands you're familiar with, like /who, show up. Congrats!

[[images/botCommands.png]]