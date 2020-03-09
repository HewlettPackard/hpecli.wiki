# Audience
This wiki is meant to provide details for additional teams to create "plugins" for the HPE CLI. 

> This is a working document, which we will refine as we onboard new plugins.

# Prerequisite

## GoLang

HPECLI is built in Go, and is provided as a single executable file available for Windows, MacOS and Linux. This means that additional plugins have to be written in Go and a development environment has to be setup on your machine before you can continue.

Use the following procedure to get started with GoLang: https://golang.org/doc/install

## GitHub

HPECLI is hosted on GitHub and contributions would be done through the git commands, so git is another prerequisite to get started.

We suggest using the following documentation if you are not familiar with Git yet: https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

## Proxy settings

If you are operating from behind a firewall, remember to set proxy configuration accordingly so that Go will be able to build HPECLI and fetch some of the packages it needs from Internet (GitHub)

## Other requirements

We recommend using VisualStudio Code and its extension for GoLang (ms-vscode.go). This provides great support for GoLang development. Check it out on: https://code.visualstudio.com/. VisualStudio Code also provide native support for git commands, so you can basically do it all from VisualStudio Code.

# Architecture of HPECLI

## Cobra

TBD (Pramod?)

## Common services

TBD (Blaine?)

1. logging
2. updating
3. contexting 
4. db
5. Analytics
6. password input

# Getting started 

The first step consists in getting the existing bits from GitHub so you can  build your own copy on your machine. Although you could use `fork` to do this, we recommend using `clone`. 

```bash
cd $GOPATH
cd go/src
git clone https://github.com/HewlettPackard/hpecli.git
cd /cmd/hpecli
go install
````

If you have been successful, you should be able to run the following commands:

```bash
hpe --help
hpe version
```

# Creating a skeleton for the new package

The easiest way to get start with a new plugin is to copy an existing one and rename it. 

- Step 1 - From your $GOPATH\go\src\hpecli\pkg folder make a copy of the oneview folder and rename it to match your plugin name, say **newplugin**. Make sure that copy is in the same folder as the original

- Step 2 - Some of these files might go away but for simplicity, just open each file in the $GOPATH\go\src\hpecli\pkg\newplugin folder and at line 1, replace `package oneview` with the name of the package you are building, for example `package newplugin`.

# Register new verb in main.go file 

Edit the main.go to add your newplugin command as already shown below for iLO or CloudVolumes:

```Go
func addSubCommands(rootCmd *cobra.Command) {
	rootCmd.AddCommand(
		cloudvolume.NewCloudVolumeCommand(),
		ilo.NewILOCommand(),
	)
```

# Deciding verbs structure for new module

Of course we'd like to have the HPECLI as complete as possible, but for now we are in a Proof-of-Concept phase so only a few verbs is enough to prove the point so we recommend to start simple. As an example the following diagram represents the currently supported verbs:





So the suggestion is to implement the following verbs:


## login

With the following flags:

- host
This is a mandatory flag for setting up the API endpoint of the service we are connecting to

- username
This is a mandatory flag for a valid username at target endpoint

- password
This is an optional parameter for password of provided username. If not set, user will be prompted to enter password interactively. 

- password-stdin
This is an optional parameter for password of provided username. This allows password to be entered from stdin

## get

We need a few get commands

## logout 

Terminate the session and remove the context from our stored contextes
 
## context 

## help

# Developing your module

# Testing /  Quality rules

- Need to implement GoTest modules for each function
- Need to comply with SonarCloud/CircleCI rules (GoLang Lint)

# Contributing back

- Create branch
- Push code to branch
- Submit PR
- Manage Code Owners and reviewers for the plugin



