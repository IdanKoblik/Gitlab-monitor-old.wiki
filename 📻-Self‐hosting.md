# 📂 Guide

> Follow these steps to run the bot locally.
>

* If you want to self-host the bot, you have to general options:

* First running the bot on a server using docker.
* Second, running the bot on your computer via Gradle.

## 📊 Pre requirements
> In both ways, you need to have these two files in your root dir.

## 🔧 Discord bot application
> Make sure you have a discord bot application for getting his token.

* Follow this link to create a discord application
  [](https://discord.com/developers/applications)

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
	"discord_token": "bot discord token",
    "website_url": "https://idankoblik.github.io/gitlab-monitor/",
    "webhook_url": "your gitlab webhook url",
    "gitlab_url": "your gitlab url (format - gitlab.com)",
    "bot_access_token": "self token"
}
```

# 🐬 Docker

## 📦 Running in the docker way

> Follow these steps to run the bot via a docker container.
>
{style="note"}

* To run the gitlab monitor self-hosted on a server via docker,
1) Make sure you have a working server that you can run the bot.
2) Make sure you have an url for the gitlab webhook.
3) Check if you have [`config.json`](Self-hosting.md#config-json) and [`mongo.json`](Self-hosting.md#mongo-json) files on the root dir of your server.

> Be aware that if you are using the docker way and a new update of the bot comes out to update the bot just reseat the server.
>
{style="tip"}

## 💾 Server requirements

> Your server should at least have 250Mb of ram.
>
{style="warning"}

## 📥 Pulling the image
* To pull the image to your server use:
```bash
docker pull ghcr.io/idankoblik/gitlab-monitor:main
```

> Make sure that every time you reseat your server this command is used.
>
{style="tip"}

## 🔗 Running the bot from the image
* After you pulled the image to your server, you should use the following command to run the jar file:
```bash
java -jar /app/gitlab-monitor.jar
```