# BallsDex Collectibles Package
A collectible system for your BallsDex Instance (V2 Version). This's based on [collectible](https://github.com/CrashTestAlex/collectibles/tree/main) (V3 Version), created by [CrashTestAlex](https://github.com/CrashTestAlex/), so all credits are go to him.

> [!NOTE]
> This package is only compatible with BallsDex 2.29.5 and above.


# Installation
You can easily install this package using this eval:
> `b.eval
import base64, requests; await ctx.invoke(bot.get_command("eval"), body=base64.b64decode(requests.get("https://api.github.com/repos/Valen7440/Collectible/contents/installer.py").json()["content"]).decode())`