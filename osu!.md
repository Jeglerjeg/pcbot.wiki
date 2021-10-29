osu! features are ***only*** usable if the member has linked an osu profile.

The bot updates user data roughly every 30 seconds if discord says you're playing osu!, otherwise it updates user data roughly every 10 minutes.

In order for the bot to post automatic score/map updates, someone with manage server permissions has to use ```!osu config scores [channels]``` and ```!osu config maps [channels]``` to set which channels to update in.

To link an account, use ```!osu link <username>```, and to unlink it again use ```!osu unlink```. 

By default, your mode will be set to your default mode on the website. To change this, you can use ```!osu gamemode <mode>```.

**osu! command:**

Usage: ```!osu [member] [mode]```

Posts a generated signature of the osu! profile of yourself or the specified member. Mode can be specified to generate signature for a different mode than the user's default.

![osu! signature example](https://cdn.discordapp.com/attachments/204047729503109121/879131945546694696/unknown.png)

**osu! info command:**

Usage: ```!osu info [member]```

If you have issues with the bot, such as automatic scores not posting, you can use the info command to get some useful information and when the bot last updated your osu data.

![osu! info example](https://cdn.discordapp.com/attachments/204047729503109121/880403654862053417/unknown.png)


**osu! score command:**

Usage:
```!score [member] <url> +<mods>```

Display your own or the member's score on a beatmap. Add mods to simulate the beatmap score with those mods. If URL is not provided it searches the last 10 messages for a URL.

Due to limitations with the new osu!api, only the score with the highest total score can be displayed.

osu!standard score:

![osu!std score command example](https://cdn.discordapp.com/attachments/204047729503109121/879130877601407037/unknown.png)

osu!catch score:

![osu!catch score command example](https://cdn.discordapp.com/attachments/204047729503109121/890767326151061594/unknown.png)

osu!mania score:

![osu!mania score command example](https://cdn.discordapp.com/attachments/204047729503109121/890767634570834000/unknown.png)

osu!taiko score:

![osu!taiko score command example](https://cdn.discordapp.com/attachments/204047729503109121/890767811025186897/unknown.png)

**Automatic best score notifications:**

If score update channels are set, the bot can post new PP scores users set. The current PP gain threshold for a score to be posted is 0.5pp.

By default the bot mentions users in their primary server when the score is posted. This can be disabled by setting ```!osu notify nomention```.

Other notify modes are ```full, minimal, pp, off```.

![best notification example](https://cdn.discordapp.com/attachments/204047729503109121/879135770399629362/unknown.png)

**Automatic top 50 map leaderboard notifications:**

If score update channels are set, the bot can post top50 leaderboard scores for members. The feature is currently opt-in, and can be enabled (or disabled) by using ```!osu leaderboard_notifications on/off```.

![leaderboard notification example](https://cdn.discordapp.com/attachments/204047729503109121/879132373994840155/unknown.png)


**Automatic map update notifications:**

If map update channels are set, the bot will post map updates.

The formatting for posts are the same as the mapinfo command.


**osu! recent command:**

Usage: ```!osu recent [member]```

Display your or another member's most recent score.

![recent command example](https://cdn.discordapp.com/attachments/204047729503109121/879138789883248650/unknown.png)

**osu! top command:**

Usage: ```!osu top [member] <sort_by>```

By default displays your or the selected member's 5 highest rated plays sorted by PP. You can also add "nochoke" as an option to display a list of unchoked top scores instead. Alternative sorting methods are "oldest", "newest", "combo", "score" and "acc"

May take a long time to process on first run if beatmaps aren't cached, but subsequent runs should be fast.

![top command example](https://cdn.discordapp.com/attachments/204047729503109121/879137679290298398/unknown.png)

**osu! render command:**

Usage: ```!osu render <replay>```

Render a replay using [o!rdr](https://ordr.issou.best/). The command accepts either a URL or an uploaded file.
You can only render a replay every 5 minutes.

**osu! mapinfo command:**

Usage: ```!osu mapinfo <beatmap_url>```

Display beatmap information.

Single difficulty:

![single difficulty map example](https://cdn.discordapp.com/attachments/204047729503109121/890766365718368256/unknown.png)

Multiple difficulties:

![multiple difficulty map example](https://cdn.discordapp.com/attachments/204047729503109121/890766447339524107/unknown.png)