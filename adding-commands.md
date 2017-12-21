# Adding new commands
## before you even start writing anything
### our convention
* File/class names must be `CamelCase`
* Package names must be `like-this`
* Function and variable names must be `snake_case`
## creating the plugin file
All the plugin files must be in the plugins folder.

It can be a single file (like `SimplePlugin.py`) or multifile (like `Karma`) plugin.

> When creating a multifile plugin, don't forget to add a `__init__.py` file and import all the files that inside it.

## start writing the command(s)
> Before you start: remember our convention (^^)
### this is an example of a simple command
```python
from cybot import client, utils


@utils.register_command(name='ping', channels=['bot'])
async def ping_cmd(message, args):
    """
    return a pong
    [END-D]
    some text
    """
    await client.send_message(message.channel, "Pong!")

```
### now let's explain it line by line
```python
from cybot import client, utils
```
importing the Discord client object so we can use it to send messages and more...
and our utils module

```python
@utils.register_command(name='ping', channels=['bot'])
```
the command registerer [decorator](https://wiki.python.org/moin/PythonDecorators).

you must use it in order to register your command so the bot will load it.

* **name** is the command name, what users need to write after the CMD_SIGN to use the command
for example: `$ping`
* **channels** is a list of all the channels that the users allowed to use that command. if None, they can use it everywhere.

the syntax of channels:
* `name`  = if name is substring of the channel name
* `#name` = if the name equals to the channel name


```python
async def ping_cmd(message, args):
```
every command function must have 2 things:
1. must be an async function
2. must have 2 parameters: message and args

`message` type is discord.Message and `args` type is a list of strings.

if the user enters `$ping some words` so `args` will be equals to ```['some', 'words']```

```python
    """
    return a pong
    [END-D]
    some text
    """
```
the description of the function is also the help message in the `$help` command.

if you want to add things that will be visible only in the code, write the, after the `[END-D]`

if all you write in the __doc__ of the function is what you want to be visible on its help you don't have to add the `[END-D]`

### and that's it
from here it is all up to you :smile: 
> PS: if you dont know the discord.py module you should take a look at [here](http://discordpy.readthedocs.io/en/latest/) before you start