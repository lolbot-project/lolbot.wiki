Owner checks are a great way to extend the bot through cool commands only for you (or whoever the hoster is).

`other` owner checks have been removed in favor of integrated owner checks in discord.py rewrite. The functions of the removed ownerchecks were invalid in rewrite and there was a better alternative.

You can now simply use discord.py's internal owner checks:

```py
# may wanna add this:
# hidden=True
# to the bot.command coroutine
@bot.command()
# discord.py will fetch the owner from the config
@commands.is_owner()
async def ownerexample(ctx):
  await ctx.send('henlo')
```
