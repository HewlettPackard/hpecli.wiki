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

We recommend using VisualStudio code as it has great support for GoLang development with the ms-vscode.go extension.

# Architecture of HPECLI

## Cobra
## Common services

1. logging
2. updating
3. contexting 
4. db
5. Analytics
6. password input

# Getting started 

The first step consists in getting the existing bits from GitHub. Although you can use `fork`, we recommend using `clone`. This is mainly because TBD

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

The easiest way to get start
- copy another module (OneView?)
- rename package name in each go file
 
# Register new verb in main cobra file 

- using AddSubCommand in Main module

# Deciding verbs structure for new module

Let's start simple for a PoC:

- login
- get
- logout 
- context 
- help

# Developing your module

# Testing /  Quality rules

- Need to implement GoTest modules for each function
- Need to comply with SonarCloud/CircleCI rules (GoLang Lint)

# Contributing back

- Create branch
- Push code to branch
- Submit PR
- Manage Code Owners and reviewers for the plugin



