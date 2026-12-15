# CS2 Null Binds

With this standalone Counter-Strike 2 config, the last key you press wins when you hold A and D or W and S together. Hold A, then press D, and you'll move right. Let go of D while still holding A and you'll move left again. The binds take effect when the config loads and stay active for the rest of the session.

## Installation

1. Download the raw [`nullbinds.cfg`](nullbinds.cfg) file, or choose **Code → Download ZIP** on GitHub and extract the archive.
2. Copy `nullbinds.cfg` into `steamapps/common/Counter-Strike Global Offensive/game/csgo/cfg` in your Steam library. If you need to find the install folder, right-click **Counter-Strike 2** in Steam and choose **Manage → Browse local files**.
3. To load the binds at startup, add `exec nullbinds` to `autoexec.cfg` in the same folder. Create the file if you don't have one. You can also put `+exec nullbinds` in Steam under **Counter-Strike 2 → Properties → General → Launch Options**.
4. Launch CS2. If the game is already open, go to the main menu and run `exec nullbinds` in the developer console.

The config replaces your WASD binds and sets CS2's forward and side joystick sensitivity to `1`, as in CSAFAP. To uninstall, remove the startup command and reassign your movement keys in CS2's **Keyboard / Mouse** settings.

## Check that it works

Turn on **Developer Console (~)** under **Settings → Game**. Open the console and look for `[CS2 Null Binds] Config loaded`. To see the message again, run `exec nullbinds` from the main menu.

On a private practice map, hold A, press and hold D, then let go of D. Keep A held the whole time. You should move left, then right, then left again. Repeat with W and S to check forward and backward movement.

## Matchmaking rules

- **Valve matchmaking and Premier.** Use this config in private practice. Valve's input automation policy specifically names null binds among the movement automation it restricts on official servers. CSAFAP reports that the method works with `sv_cheats 0`. The config can run under CS2's bind restrictions because each key press or release sends a single in-game axis command. [CSAFAP FAQ](https://github.com/FNScence/CSAFAP-config-package#faq-frequently-asked-questions) · [Valve's input automation policy](https://store.steampowered.com/news/app/730/view/6500469346429600836)
- **FACEIT.** The CSAFAP FAQ cites a July 2024 reply from FACEIT community manager Darwin, who said FACEIT allowed in-game null-bind configs at the time. FACEIT's current support page lists examples of allowed config changes and leaves null binds unaddressed. Check the rules for your queue, league, or event before using the config. [FACEIT staff reply](https://www.reddit.com/r/FACEITcom/comments/1ea2tgz/comment/leim41n/) · [FACEIT Anti-Cheat policy](https://support.faceit.com/hc/en-us/articles/360015788779-What-is-deemed-to-be-a-cheat)

## Credits

This config uses the original [`nullWASD.cfg` movement logic](https://github.com/FNScence/CSAFAP-config-package/blob/ece349f11d103b74838985042fc75512f42a4fa3/csafap/movement/nullWASD.cfg) from FNScence's [CSAFAP config package](https://github.com/FNScence/CSAFAP-config-package). The package's menu and toggle were removed for standalone use. The config keeps the upstream [CC BY-NC 4.0 license](LICENSE). [License terms](https://creativecommons.org/licenses/by-nc/4.0/)
