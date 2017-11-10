# How to setup?
## Replace the X.X.X with the latest version
Download the latest release here: [Releases](https://github.com/duncte123/SkyBot/releases)
You need the `skybot-X.X.X-all.jar`

Execute the following command
```shell
java -jar skybot-X.X.X-all.jar
```
The bot will create a file named `config.json`.

Edit this file with your settings

Needed entries:

```json
{
  "discord": {
    "token": "<insert your discord token here>",
    "prefix": "/",
    "totalShards": 1
  },
  "use_database": false,
  "sql": {
    "host": "",
    "username": "",
    "password": "",
    "database": ""
  },
  "apis" : {
    "googl" : "",
    "thecatapi": "",
    "wolframalpha": ""
  }
}
```

Go [here](https://discordapp.com/developers/applications/me) and add a new application. After that click on `Create a Bot User` and copy the token and replace it in `config-template.json`.

In the above example you would replace `<insert your discord token here>` with the generated token by Discord.

After that rename `config-template.json` to `config.json`.

Then rerun

```shell
java -jar skybot-X.X.X-all.jar
```