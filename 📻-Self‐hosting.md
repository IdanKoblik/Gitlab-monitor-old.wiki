# 📻 Self-hosting

## 📂 Guide

> Follow this steps to run the bot locally.

* If you want to self-host the bot you have to general options:

* First running the bot on a server using docker.
* Second running the bot on your computer via gradle.

## 📊 Pre requirements
> In both ways you need to have this two files in your root dir.

## 🔧 Discord bot application
> Make sure you have a discord bot application for getting his token.

* Follow this link to create a discord application
[](https://discord.com/developers/applications)

### Creating application
* ![img.png](discord1.png)

### Enabling some features
* ![img.png](discord2.png)

### Getting bot token
![img.png](discord3.png)

## 🧮 MongoDB database
> Make sure you have a running mongodb database that need to run when the bot online.

* Check out this tutorial from MongoDB for creating a MongoDB database:
[](https://www.mongodb.com/basics/create-database)

## 📑 mongo.json
> This file includes the mongodb server config.

```json
{
    "database": "db name",
    "connection_string": "db connection string"
}
```

## 📑 config.json
> This file includes the general bot config include discordToken, websiteUrl and webhookUrl.

```json
{
    "discordToken": "bot discord token",
    "websiteURL": "https://idankoblik.github.io/gitlab-monitor/",
    "webhookURL": "your gitlab webhook url"
}
```

* Keep the "websiteURL" the same.