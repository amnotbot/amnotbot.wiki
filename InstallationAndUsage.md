# Installation
The bot installs its configuration files by simply running it:

`$ java -jar amnotbot-version.jar`

This creates a directory called _.amnotbot/_ in your HOME directory that contains the configuration files. In order to customize your connection to IRC and other features of the bot, it is necessary to edit the file _.amnotbot/amnotbot.config_. Once you have configured your connection settings, you can restart the bot.

# Configuration files
The configuration files are the following:

* amnotbot.config: it is the main configuration file of the bot. Contains connections and feature settings.

* commands.config: contains all the commands available to the bot. You can configure the command triggers here and enable or disable commands by prepending the **#** character to the line. The syntax is _CommandName = trigger_ and trigger can be a regular expression.

* tasks.config: lists the available tasks the bot runs periodically. Here you can configure the periods in which the bot runs the tasks. Periods are expressed in minutes. Also you can enable or disable the tasks by prepending the **#** character to the line. The syntax is _TaskName = minutes_.
 
# Usage
You can run commands by invoking them with their command trigger. For example, to search a term with Google just run: `!g search_term`.
Also, you can request help by specifying help trigger defined in _amnotbot.config_. For example, `!help`. To obtain the help of a command, prepend the help trigger to it. For example, `!help weather`.


