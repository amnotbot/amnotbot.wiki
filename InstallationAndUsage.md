# Installation
The bot installs its configuration files by simply running it:

`$ java -jar amnotbot-version.jar`

This creates a directory called _.amnotbot/_ in your HOME directory that contains the configuration files. In order to customize your connection to IRC and other features of the bot, it is necessary to edit the file _.amnotbot/amnotbot.config_. Once you have configured your connection settings, you can restart the bot by running:

1. Hit `CTRL-C` to kill the previous instance of the bot.
2. Run the bot again: `$ java -jar amnotbot-version.jar` 

# Configuration files
The configuration files are the following:

* amnotbot.config: it is the main configuration file of the bot. Contains connections and feature settings.

* commands.config: contains all the commands available to the bot. You can configure the command triggers here and enable or disable commands by prepending the **#** character to the line. The syntax is _CommandName = trigger_.

* tasks.config: lists the available tasks the bot runs periodically. Here you can configure the periods in which the bot runs the tasks. Periods are expressed in minutes. Also you can enable or disable the tasks by prepending the **#** character to the line. The syntax is _TaskName = minutes_.
 
# Usage
You can run commands by invoking them with the command trigger. The command trigger is defined with the option _command_trigger_ in _amnotbot.config_. For example, to search a term with Google just run:
`!g search_term`.
Also, you can request help by specifying twice the command trigger. For example, `!!`. To obtain the help of a command, prepend the command trigger to it twice. For example, `!!g`.

# Statistics 
In order to create the databases that hold different statistics about the channel it is necessary to use the bot stats generator that can be at: https://github.com/amnotbot/amnotbot-stats-generator.


