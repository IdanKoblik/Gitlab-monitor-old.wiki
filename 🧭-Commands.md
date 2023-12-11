#  🧭 Commands

> Every command powered by a slash command.
>
{style="note"}

## 📚 General commands

* `help`—This command will provide you information about the bot.

# 📓 Webhook commands

* `webhook-init`-This command allows you to get notifications on gitlab webhook events.
* `remove-webhook-projects`-This command allows you to disconnect a project from a channel.
* `remove-webhook-channel`-This command allows you to disconnect a channel containing gitlab projects inside him from the bot.
* `webhook-tokens`-This command allows you to see every project webhook token that connected to a certain channel.  

# 📔 Quality of life commands

* `notify`—This command allows you to get mentioned every time that a pipeline fails.
* `remove-notify`—This command allows you to disable the notify command.

# 📝 Issuer

* `issuer-init`-This command allows you to enable the feature of creating issues via a slash command.
* `issuer-remove-project`-This command allows you to disconnect a project from the bot.
* `issuer-tokens`-This command allows you to see every projectId(Including the project name) that connected to the bot.

## 📜 Creating an issue

> To create an issue via a simple slash command write the following command.
> 
{style="note"}

> Keep in mind that the public version of the bot only supports gitlab.com.<br> So if you want to create an issue via the bot on self-hosted version of Gitlab, Self host the bot, so he would get access to your self-hosted version of Gitlab.
>
{style="warning"}

[Here a tutorial for self-hosting the bot](Self-hosting.md)

* `create-issue`-`[Issue title]` `[Issue description]` `[projectId]`