## This page is not finished yet - please check back soon to see the completed tutorial!

# Quickstart

Let's build something with Pyttman. In this quick start tutorial, we're building a digital assistant helping us checking the weather forecast for different locations.

## Get started
To start off, cd in to the directory where you want to build your Pyttman app.
Install Pyttman by running this command in your terminal:

`pip install pyttman`

This will install Pyttman on your computer and set up the tool `pyttman`.

> **Tip!** Use a virtual environment when running this step, otherwise Pyttman and its dependencies will be installed globally.


This will enable you to use `pyttman` globally in your terminal. 
As of Pyttman 1.1.5, it supports 3 commands:

* newapp
* dev 
* runclients 

For now, we'll focus on the `newapp` command.

### Create the app

To create a new app using the built-in template project, in your terminal, run:
`pyttman newapp my_app` 
This sets up a project directory for you with the files you need to get going. The app catalog is named `my_app` in this case.

### Explore the files

The directory created by `pyttman` contains a few files;

```
/my_app:
    __init__.py
    settings.py
    /abilities:
        clockability.py
    /logs:
        <empty>
    /tests:
        __init__.py
        test_intents.py
```

### The `settings.py` file
This file is where you can alter the behavior of Pyttman for your app scope. 
There are explanations inside the file itself of which settings do what. 

For now, let's leave it be. 

### The /abilities directory
This directory is a suggestive structure of how to create abilities in your application.
Abilities are just like human abilities; the ability to do math, or the ability to translate languages; 
maybe just the ability to tell what time it is. 

Pyttman apps are structured the same way. Think of it as a bucket of skills related to one and the same ability. 

In these files, we're going to develop our `Intent` classes, which house the logic which does the actual work in our app. 
Think of them like API View classes in MVC frameworks. 

### The /logs directory
Log files will be created by Pyttman in this directory. To log something in our application, we're going to use the 
built in logger decorator in Pyttman: `@pyttman.logger.loggedmethod`.

### The /tests directory
It's important to develop tests for our app. In this directory, we can develop unit and integration tests as we proceed.


### This page is unifinished at this time, but we're working hard to finish it as fast as we can. Check back soon!
