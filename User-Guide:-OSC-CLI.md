# OSC CLI
Eyevinn OSC Command Line Interface (OSC CLI) is a tool to manage your open web services. With this tool you can create and remove open web service instances from the command line and automate through scripts.

## How it works

The OSC Command Line Interface (OSC CLI) is an [open source tool](https://www.npmjs.com/package/@osaas/cli) that enables you to interact with open web services using commands in your command-line shell. With minimal configuration, the OSC CLI enables you to run commands that implement functionality equivalent to that provided by the browser-based OSC console from the command prompt in your terminal program.

## Getting Started

### Step 1: Install OSC CLI

The OSC CLI is a NodeJS script so you need to first download and install NodeJS unless you already have it installed. Follow the instructions described on the [download and installation page for NodeJS](https://nodejs.org/en/download).

Open a command-line shell and run the following command to install it using the Node Package Manager (npm):

```
% sudo npm install -g @osaas/cli
```

Verify that it is correctly installed:

```
% osc -v
4.7.0
```

For a list of available commands and options you run:

```
% osc help
Usage: osc [options] [command]

Options:
  -v, --version                        Output the current version
  --env <environment>                  Environment to use
  -h, --help    
...
```