## Steam Input notes
Due to how Steam Input works server-side, Half-Life 2: Update, by default, even with this patch, will not use the Steam Input config from Half-Life 2 by default. This meant that if you enable Gamepad UI, controller support will not work, without first configuring it.

**There are three workarounds:**
* **(Recommended)** Simply create a new layout, go to Templates, select Keyboard & Mouse, then, Apply Layout.
* * Next, to enable D-Pad weapon switching, type "hud_fastswitch 2" on console.
* * And finally, to fix controller vibration, see [Vibration/rumble fix](https://github.com/megakarlach/HL2reUpdate/wiki/Steam-Input-(and)-Controller-rumble-fix#vibrationrumble-fix) section.
![image](https://github.com/user-attachments/assets/b1cd2682-c922-443d-bab1-7127991c40cf)
* Trick the game into thinking it's "Half-Life 2", by using Half-Life 2 AppID.
* * To do this, go to "hl2" folder, edit steam.inf, change "290930" to "220", save, then open steam_appid.txt, change "290930" to "220" aswell. Then launch the game (you might need to restart it two times for it to work). After that, Steam Input should work
* * ⚠ **WARNING:** As this will trick the game into thinking it's Half-Life 2, you will earn achievements in Half-Life 2 instead of Half-Life 2: Update. However, this side-effect also allows you to load Half-Life 2 Workshop addons in Half-Life 2: Update.
* **(Not recommended)** Install GreenLuma or GoldbergEmu
* * Haven't tested recently but in the past, I managed to get proper Steam Input support to work even with HL2: Update AppID (290930), but this was done by running the game on SmartSteamEmu (1.4.7) or GoldbergEmu instead of Steam client. Basically the last method works because cracked Steam dlls somehow can load "steam_input" folder, while Steam client doesn't.
* * ⚠ **WARNING:** Obviously this method involve some kind of piracy (GreenLuma cracks Steam to trick that you own any games, while Goldberg/SSE is used to crack Steam DRM), and because GreenLuma inject, if you play other MP games, you may get your account banned by anti-cheat. However, it is the only way to get proper Steam Input controller support without changing AppID. This method may also create a problem which might prevent you from earning achievements (as it bypasses Steam).

## Vibration/rumble fix
Since Steam Deck update in 2022, and to this day with 20th Anniversary Update. Valve changed how controller vibration works.

Legacy controller support (XInput and DirectInput) no longer gets vibrated after that update, requiring Steam Input (AND legacy controller support to be enabled in Options > Mouse) in order for rumble to work. 

Valve broke this with 20th Anniversary Update, which removed the legacy controller support checkbox in Options > Mouse. This ironically breaks vibration support when using Steam Input aswell. There is a fix however, simply type "joystick 1" on console command to fix vibration (rumble). And if you don't want to use controller anymore, type "joystick 0" and disable Steam Input.