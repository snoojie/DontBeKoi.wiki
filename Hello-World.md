# Prerequisites

This guide assumes you have the bot already running on your own discord server. If not check out TODO. 

Here, we will create a new slash command so that you can type `/hello who:World` and the bot will respond `Hello World!`

[[images/helloWorld.png]]

# Project Overview

Let's take a quick look at the project structure first. All code lives in the src/ directory. Each command is a file in src/commands/. In the image below, we can see two commands: who and google.

[[images/src]]

The files have the extension .ts for TypeScript. This project was written in TypeScript. For consistency, all new commands must be TypeScript as well.

# Create new file for the command

In VS Code, right click the commands/ directory and click New File. Name it `hello.ts`.

[[images/helloEmpty.png]]

