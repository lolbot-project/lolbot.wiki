# The Config
The config file is the source for almost all operations. This wiki article explains what these config fields mean and how to fill them in.

```
{
	"token": "",
	"ownerid": "",
	"botid": "",
	"dbots": "",
	"dbl": ""
}
```

This is `config.json`.

**SHOULD PROBABLY FILL IN:**

`token` means your bot token. You can get one by creating a application at [Discord](https://discordapp.com/developers/applications), creating a bot user and getting the token. From there you can fill in the line.

`ownerid` is your (user) ID. To get it, simply click the settings icon and navigate to Appearance like this:

![](https://file.house/-C-W.png)

Once you're there tick the "Developer Mode." Then find your user in the user list, right click it, and select `Copy ID` like this: 

![](https://file.house/teyD.png)

Then fill in the spot with your ID.

**OPTIONAL:**

`botid` is your bot ID. This is used for bot list reporting. The bot ID can be attained by going to your Discord bot application and copying your `Client ID`. Then just fill it in.

`dbots` is for reporting server counts to [Discord Bots](https://bots.discord.pw)'s API. Attain this by going to [Discord Bots API](https://bots.discord.pw/api) and copying the token that is generated into your config.

`dbl` is for reporting server counts to [DBL](https://discordbots.org)'s API. Attain this by going to [DBL API](https://discordbots.org/api?gen=true) and copying the token that is generated into your config.
