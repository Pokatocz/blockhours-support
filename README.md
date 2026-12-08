# BlockHours support

BlockHours is a free Overwolf app that counts your Minecraft: Java Edition playtime across every version, launcher and modpack.

## Get help

- **Something does not work?** [Report a problem](https://github.com/Pokatocz/blockhours-support/issues/new?template=bug_report.yml)
- **Have an idea?** [Suggest a feature](https://github.com/Pokatocz/blockhours-support/issues/new?template=feature_request.yml)

You need a free GitHub account to open an issue. Please look through the [open issues](https://github.com/Pokatocz/blockhours-support/issues) first, someone may have reported the same thing.

## Common questions

### BlockHours does not count my playtime

BlockHours can only see Minecraft when Overwolf's overlay is on for Minecraft. When it is off, BlockHours shows a warning with a **Turn it on** button. You can also switch it on in Overwolf's game settings for Minecraft. Restart Minecraft after changing it.

### My worlds and servers show as "World not detected"

Overwolf sends world and server names only for Minecraft up to 1.21.10. On newer versions your time is still counted; only the split by world and server is missing.

### A Minecraft I never switched to was not counted

That is on purpose. A Minecraft that never comes to the front, such as a test client, a bot or a second copy left in the background, is not playtime.

### I had two Minecraft windows open and only one was counted

Overwolf follows one Minecraft at a time. The second one starts counting when the first one closes.

### How do I share my recap on Discord?

Open **Recap**, click **Copy for Discord**, then press **Ctrl+V** in any Discord chat. Picking Discord in the Windows share window does not work, because Discord cannot receive files that way. **Share to other apps** is for WhatsApp, Telegram, Teams and similar apps.

### The in-game card does not open

Press **Alt+H** while Minecraft is in front. You can change the shortcut in **Settings**, under Shortcut.

### Where is my data?

Everything stays on your PC. BlockHours ignores chat and player names and does not upload your playtime. **Settings, Copy all data** exports it and **Delete all playtime** removes it.

## Reporting a problem

The app's log helps a lot. You will find it in this folder (paste the path into File Explorer):

```
%LOCALAPPDATA%\Overwolf\Log\Apps\BlockHours Playtime Tracker\
```

Open `background.html.log` and paste the last lines into your report.

---

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
