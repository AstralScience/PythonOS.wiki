
# Introduction
👋🏻 Hello! Welcome to the PythonOS wiki!
PythonOS is an **O**perating **S**ystem, designed to simulate how the user interface part of computers work. We have a variety of different commands, allowing you to do a lot of things. There's also a custom coding language, dedicated to PythonOS: Q#. Q# is technically a Python library, but it does have its own methods. Allowing you to create your own applications and commands.

Attributions:
```html
Cohere API | AI Communication
```
```html
https://open-meteo.com  |  Weather data by Open-Meteo.com
```

# Installation and Basic Procedures
## Starting
This OS should be effective in most IDEs and computers. Python 3.12.8 is recommended (it's what the source code uses).

## Basic Procedures
After the loading process, you should see a list of users, and a prompt telling you to log in. You can insert a username in the user list, or a new username. 
`NOTE: THE PASSWORD FOR ADMINISTRATOR IS ALWAYS 1234`

Once you enter, you're greeted with a command layout. You can run your own commands here. To see a list of commands, say '!cmds'. If you want a brief description of all commands. Scroll down to the 'Commands' section.

# Q# Language
The Q# Language is custom-made for PythonOS. It's layout and syntax is Python, with the following exceptions:
* To use indenting, type in the character '~', or just type in 4 spaces.
* To create a new line (In File Mode), type in the chataracter '@', or just type in '\n'
* There are 2 new methods: QSharp.createCommand() and QSharp.deleteCommand().
* You CANNOT fetch sensitive data from the OS.

Do not try to bypass our security system. We use Cohere AI and a Word Blacklist system.

Here's a demonstration on how to use the method: createCommand()
```
QSharp.createCommand(title, description, execute)

Creates a custom command, allowing for the making of applications.
* title | The title of the command (you have to type in prefix too)
* description | A brief description of the command (will show up when !cmds is called)
* execute | The Q#/Python script which will run when the command is called.
```
```py
# File Manager:
code = """string = input('Please select a string: ')@print(string)"""@QSharp.createCommand("!print", "Prints a string", code)


# QCode Editor:
1: code = """string = input('Please select a string: ')
2: print(string)"""
3: QSharp.createCommand("!print", "Prints a string", code)
```

Here's a demonstration on how to use the method: deleteCommand()
```
QSharp.deleteCommand(title)

Removes a custom command.
* title | The command to delete.
```
```py
QSharp.deleteCommand("!insult")
```

Try it yourself!