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

This may take a while.

## Dev deployment

TODO