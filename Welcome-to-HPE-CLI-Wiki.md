# Audience
This wiki is meant to provide details for additional teams to create "plugins" for the HPE CLI. 

> This is a working document, which we will refine as we onboard new plugins.

# Prerequisite 
- Go
- Git
- proxy settings

# Architecture of HPECLI
- Cobra
- Common service provided

1. logging
2. updating
3. contexting 
4. db
5. Analytics
6. password input

# Getting started 

Get the existing bits from Git (clone/ fork?) 

# Creating a skeleton for the new package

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



