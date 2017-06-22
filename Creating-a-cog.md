It's easy to get developing at lolbot, as long as you know how to do cogs (check `cogs` directory for a few examples):

```python
from discord.ext import commands

class ExampleCog:
  def __init__(self, bot):
    self.bot = bot

  @commands.command()
  async def examplecmd(self, ctx):
    await ctx.send('This is a example command')

def setup(bot):
  bot.add_cog(ExampleCog(bot))
```

Create this as `cogs/example.py` and modify the `exts` part in the `index.py` file to look kinda like this:
```python
exts = ['donate', 'fun', 'example', 'owner', 'stats', 'utility']
```

After that restart the bot and try running the `examplecmd` command. If it worked, congrats!

Some notable things:

- If you use *bot*, you must use *self.bot* instead (exceptions: setup(), and init)

- `@bot` must be changed to `@commands`

- cogs do not get automatically detected, they must be added to the cogs autoload list