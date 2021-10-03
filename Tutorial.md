Let's build something with Pyttman. In this quick start tutorial, we're building a digital assistant helping us checking the weather forecast for different locations.


This will enable you to use our CLI tool `pyttman` globally in your terminal by simply running `pyttman`.
As of Pyttman 1.1.5, it supports 3 commands:

* `new app`
* `dev <app name>`
* `runclient <app name`

For now, we'll focus on the `new app` command.

### Create the app

To create a new app using the built-in template project, in your terminal, run:
`pyttman new app pyttman_tutorial`
 
This sets up a project directory for you with the files you need to get going. The app catalog is named `pyttman_tutorial` in this case.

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

### `/abilities`
This directory is a suggestive structure of how to create abilities in your application.
Abilities are just like human abilities; the ability to do math, or the ability to translate languages; 
maybe just the ability to tell what time it is. 

Pyttman apps are structured the same way. Think of it as a bucket of skills related to one and the same ability. 

In these files, we're going to develop our `Intent` classes, which house the logic which does the actual work in our app. 
Think of them like API View classes in MVC frameworks. 

### `/logs`
Log files will be created by Pyttman in this directory. To log something in our application, we're going to use the 
built in logger decorator in Pyttman: `@pyttman.logger.loggedmethod`.

### `/tests`
It's important to develop tests for our app. In this directory, we can develop unit and integration tests as we proceed.


### Start the example app
When we created our app template, Pyttman included an Ability for us to try out the tech without a single line of code.
If you check under the `/abilities` directory, you see that there's a file called `clockability.py`. This ability is 
our version of **Hello, World!** and simply enables your first Pyttman app to tell you what time it is, while also allowing 
you to change the format of the date time, demonstrating Pyttman's powerful EntityParser API at a glance. It also touches 
upon the `Storage` api built in to Pyttman.

Let's get accustomed to the `pyttman` CLI tool and try out the ability.

In your terminal, run: 
`pyttman`

> Derp! Sorry, but this article is being worked on at the moment and is unfinished. Please check back soon! If you have any questions until then regarding the subject in this article, you can reach out to us on our Discord. The invite can be found on the readme =) 