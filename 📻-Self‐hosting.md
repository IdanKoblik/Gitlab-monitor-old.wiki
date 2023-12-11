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

* To run the gitlab monitor self-hosted on a server via docker,
1) Make sure you have a working server that you can run the bot.
2) Make sure you have an url for the gitlab webhook.
3) Check if you have [`config.json`](Self-hosting.md#config-json) and [`mongo.json`](Self-hosting.md#mongo-json) files on the root dir of your server.

> Be aware that if you are using the docker way and a new update of the bot comes out to update the bot just reseat the server.
>

## 💾 Server requirements

> Your server should at least have 250Mb of ram.
>

## 📥 Pulling the image
* To pull the image to your server use:
```bash
docker pull ghcr.io/idankoblik/gitlab-monitor:main
```

> Make sure that every time you reseat your server this command is used.
>

## 🔗 Running the bot from the image
* After you pulled the image to your server, you should use the following command to run the jar file:
```bash
java -jar /app/gitlab-monitor.jar
```

# 💻 Computer

## 📋 Running in the home way

> Follow these steps to run the bot via a docker container.
>

* To run the gitlab monitor self-hosted on a server via docker,
1) Make sure you have a folder that you can store and run the bot.
2) Make sure you have an url for the gitlab webhook.
3) Check if you have [`config.json`](Self-hosting.md#config-json) and [`mongo.json`](Self-hosting.md#mongo-json) files on the root dir of your server.

## 💾 Computer requirements

> Your server should at least have 250Mb of ram.
>

## 🪛 Building and Running

1) First clone the repository
```Bash
git clone https://github.com/IdanKoblik/gitlab-monitor.git
cd gitlab-monitor/
```

2) Building the project
<tabs>
    <tab title="Linux & Mac">
        <code-block lang="gradle">
        ./gradlew bootJar
        </code-block>
    </tab>
    <tab title="Windows">
        <code-block lang="gradle">
        ./gradlew.bat bootJar
        </code-block>
    </tab>
</tabs>

3) Moving the jar file to the root dir
> Make sure you are moving the jar file from the root dir
>

<tabs>
    <tab title="Linux & Mac">
        <code-block lang="bash">
        mv build/libs/gitlab-monitor.jar .
        </code-block>
    </tab>
    <tab title="Windows">
        <code-block lang="console">
        move build\libs\gitlab-monitor.jar .
        </code-block>
    </tab>
</tabs>

4) Running the jar file
```Bash
java -jar gitlab-monitor.jar
```