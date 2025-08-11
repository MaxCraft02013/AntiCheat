# AntiCheatPlugin (example)

Minimal example anti-cheat plugin for Spigot/Paper servers.
Features:
- Detects suspicious horizontal speed (simple heuristic)
- Detects in-air movement that resembles fly hacks
- Logs infractions and notifies admins
- `/ac check <player>` command to view infractions

**Build**
- Use Gradle to build: `gradle build`
- Put resulting jar into your server `plugins/` folder and restart.

**Notes**
- This is a simple heuristic demo. Real anti-cheat systems are much more complex.
- Adjust thresholds in the config or code for your server version and gameplay.