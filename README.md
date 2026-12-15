# CS2 Null Binds

A standalone Counter-Strike 2 config that gives the last pressed movement key priority when you hold opposite directions. It applies to both A/D and W/S. For example, hold A and press D to move right. Release D while still holding A to resume moving left. The binds are active as soon as the config loads and stay active for the session.

## Installation

1. On GitHub, choose **Code → Download ZIP** and extract it, or open [`nullbinds.cfg`](nullbinds.cfg) and download the raw file.
2. Copy `nullbinds.cfg` into `steamapps/common/Counter-Strike Global Offensive/game/csgo/cfg` in your Steam library. To find the install folder, right-click **Counter-Strike 2** in Steam and choose **Manage → Browse local files**.
3. For automatic loading, add `exec nullbinds` to `autoexec.cfg` in the same folder. Create the file if needed. You can also use `+exec nullbinds` in Steam under **Counter-Strike 2 → Properties → General → Launch Options**.
4. Launch CS2. To load it in a session that's already open, run `exec nullbinds` in the developer console from the main menu.

This replaces your WASD movement bindings and sets CS2's forward and side joystick sensitivity values to `1`, as in CSAFAP. To uninstall, remove the startup command and reassign your movement keys in CS2's **Keyboard / Mouse** settings.

## Check that it works

Enable **Developer Console (~)** under **Settings → Game**, then open the console and look for `[CS2 Null Binds] Config loaded`. Run `exec nullbinds` from the main menu to print the message again.

To test the binds, join a private practice map. Hold A, press and hold D, then release D while keeping A held. You should move left, then right, then left again. Repeat with W and S to check forward and backward movement.

## Matchmaking rules

- **Valve matchmaking and Premier.** CSAFAP reports that the method runs with `sv_cheats 0`. Each key press or release issues a single in-game axis command. That explains how the config can run under CS2's bind restrictions. Valve's published policy restricts movement automation on official servers and names null binds, so use this config for private practice instead of Valve matchmaking. [CSAFAP FAQ](https://github.com/FNScence/CSAFAP-config-package#faq-frequently-asked-questions) · [Valve's input automation policy](https://store.steampowered.com/news/app/730/view/6500469346429600836)
- **FACEIT.** The CSAFAP FAQ cites a July 2024 reply from FACEIT community manager Darwin saying that in-game null-bind configs were allowed at the time. FACEIT's current support page gives examples of allowed config changes without addressing null binds specifically. Check the rules for your queue, league, or event before using the config. [FACEIT staff reply](https://www.reddit.com/r/FACEITcom/comments/1ea2tgz/comment/leim41n/) · [FACEIT Anti-Cheat policy](https://support.faceit.com/hc/en-us/articles/360015788779-What-is-deemed-to-be-a-cheat)

## Credits

The method comes from FNScence's [CSAFAP config package](https://github.com/FNScence/CSAFAP-config-package). This project keeps the original [`nullWASD.cfg` movement logic](https://github.com/FNScence/CSAFAP-config-package/blob/ece349f11d103b74838985042fc75512f42a4fa3/csafap/movement/nullWASD.cfg) and removes the package's menu and toggle integration. It retains the upstream [CC BY-NC 4.0 license](LICENSE). [License terms](https://creativecommons.org/licenses/by-nc/4.0/)
