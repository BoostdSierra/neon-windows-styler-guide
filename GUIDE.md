# Neon Windows Styler

Neon Windows Styler gives Windows 11 a dark glass look with a thin two-color neon edge. It also adds tools such as a desktop clock, a launcher wheel and snap zones. It is one mod for Windhawk, a free program that changes how Windows looks and behaves. You change almost everything in one window of the mod, called the theme picker.

![Desktop with a large clock in the middle, taskbar icons centered at the bottom, and three round power buttons above the tray at the right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/desktop.jpg)

## 2. Contents

1. What it is: the text above.
2. Contents: this list.
3. Install: what you need, what to turn off, and each step.
4. Your first ten minutes: what to check and turn on first.
5. The theme picker: the window where you change things.
6. The HEALTH page: what is running, what each message means, backups and profiles.
7. The UPDATES page: your version, what is new, and how to install it.
8. THEME: theme, colors, glass, font, day and night theme, Classic look and which Windows apps get the neon look.
9. WALLPAPER: the pictures of the mod on each screen, and their movement.
10. DESKTOP: mouse pointers and power buttons.
11. CLOCK: desktop clock.
12. IDLE + INTRO: idle screen, its clock size and boot intro.
13. POPUPS: volume popup, sound device switching, lock key popup and download watcher.
14. MUSIC: now-playing card and desktop visualizer.
15. WINDOWS: snap zones, drag from anywhere, window borders.
16. START: Start menu size, Start button and launcher wheel.
17. TASKBAR: taskbar look, style, position and monitors, size, tray icons, apps beside the dock, middle-click to end task, Run as administrator.
18. DOCK: growing taskbar icons and taskbar animations.
19. GAME: game mode.
20. PICKER: the shortcut keys and the tools of the theme picker.
21. RGB: PC lights through SignalRGB.
22. RGB FX: light effects.
23. LCD: the screen on a liquid cooler.
24. Things without a setting: parts that have no switch of their own.
25. The setting that is only in Windhawk.
26. All hotkeys and mouse actions.
27. Troubleshooting: general problems.
28. Questions and answers.
29. Back up, update and remove.
30. What's new.
31. Credits.

| I want to ... | Go to |
|---|---|
| Install the mod | Install |
| Change the colors | THEME |
| Choose a picture for each screen | WALLPAPER |
| Move or change the desktop clock | CLOCK |
| Split my screen into zones | WINDOWS |
| Move the shut down and restart buttons | DESKTOP |
| Change the taskbar's shape, place or size, or hide a tray icon | TASKBAR |
| Make my lights follow the theme | RGB |
| Use the screen on my cooler | LCD |
| Find out why something does not show | The HEALTH page, then Troubleshooting |
| Install a newer version | The UPDATES page |
| Save my settings or remove the mod | Back up, update and remove |

## 3. Install

### What you need

* A PC with **Windows 11**, 64-bit, with an Intel or AMD processor. The kit has no files for ARM processors.
* **Windhawk 1.7.3**, the program that runs the mod. You do not need to get it first: Neon Setup installs it when it is missing.
* The **kit**: a folder named `neon-share-kit`. The mod is not in Windhawk's list of mods, so you cannot find it by searching in Windhawk.
* An account that is an **administrator**. Use the account you work in every day.
* **Internet** for the install, if Windhawk is missing, and for the first start. Windhawk downloads information about your version of Windows, called symbols.

Optional, for extra features:

| What | What it adds |
|---|---|
| SignalRGB | PC lights in your theme colors. See the **RGB** and **RGB FX** tabs. |
| A liquid cooler with a screen that SignalRGB controls | A neon clock, temperatures and your pictures on that screen. See the **LCD** tab. |
| Spotify, the desktop app | Lights that beat to the music. See the **RGB FX** tab. |
| Argus, a task manager (argustask.com) | Argus gets your theme. See the **THEME** tab. |

The kit already holds the neon mouse cursors. You do not need to get them.

### Turn these mods off first

Skip this if Windhawk is not on your PC yet. Otherwise open Windhawk and switch these mods off on their cards. Neon Windows Styler does their job, and two mods for one job fight each other.

| Turn off | Because this mod has its own |
|---|---|
| Windows 11 Taskbar Styler | Taskbar look |
| Windows 11 Start Menu Styler | Start and search look |
| Windows 11 File Explorer Styler | File Explorer look |
| Windows 11 Settings Styler | Settings app look |
| Taskbar height and icon size | Taskbar size |
| Taskbar tray system icon tweaks | Tray icon options |
| Start Menu Size | Start menu size. This one waits while that mod is on. |
| AltDrag | Drag from anywhere. This one waits while that mod is on. |
| Download Watcher | Download watcher |
| Middle-Click to End Task | Middle-click to end task |
| Taskbar on top | Taskbar position |
| Taskbar Disable Per Monitor | Taskbar monitors |
| Any other taskbar dock animation mod | Growing taskbar icons |

### Install with the kit

The installer replaces your mouse cursors with the neon set. It saves your old choice to `cursors-backup.reg` in the folder `Cursors\BoostdNeon` in your user folder.

1. If you want the lights or the cooler screen, install **SignalRGB** and open it once.
2. Copy the whole `neon-share-kit` folder to your PC. If you got it as a zip file, extract it first.
3. Open the kit folder and double-click **Neon Setup**. Its icon is a green arrow.
4. If Windows says **Windows protected your PC**, click **More info**, then **Run anyway**. Windows shows this for programs that are not signed, and these are not signed yet.
5. Windows asks for permission to run as administrator. Choose **Yes**.
6. Wait for the line that starts with `Done.`
7. Go through the setup window that opens by itself, then restart the PC.

If Windhawk is missing, Neon Setup installs Windhawk 1.7.3 itself, from Windhawk's official release. This needs internet and takes a minute or two. If Windhawk is there already, it and your other mods stay as they are. If Neon Setup cannot install Windhawk, it says so and opens windhawk.net. Install Windhawk by hand (the normal installation, not the portable one), then run Neon Setup again.

You can delete the ZIP file and the folder right after the install.

Without SignalRGB, do this instead of step 3: click the address bar of the kit folder, type `powershell` and press **Enter**. Then type `powershell -ExecutionPolicy Bypass -File install.ps1 -NoSignalRgb` and press **Enter**.

If **Smart App Control** blocks Neon Setup, there is no **Run anyway** button. This was not tested yet.

Do not install the mod by pasting its source text into Windhawk's editor. The mod is very large, and Windhawk's compiler runs out of memory on the 64-bit build. The kit holds the finished files.

### What the installer puts where

| What | Where |
|---|---|
| The mod and its source text | `C:\ProgramData\Windhawk` |
| The mod's settings | The Windows registry, under `HKEY_LOCAL_MACHINE\SOFTWARE\Windhawk\Engine` |
| The neon cursors | `Cursors\BoostdNeon` in your user folder |
| Windhawk 1.7.3, only if it was missing | `C:\Program Files\Windhawk` |
| The uninstaller | `C:\Program Files\Neon Windows Styler` |
| The entry **Neon Windows Styler** | Windows **Settings** > **Apps** > **Installed apps** |

Without `-NoSignalRgb` it also adds these:

| What | Where |
|---|---|
| The lights effect and its macro | `Documents\WhirlwindFX` |
| Pictures for the cooler screen | `Pictures\Neon Windows Styler` |
| A helper script for SignalRGB | `NeonThemeSync` in your user folder |
| A task named **Neon Theme RGB sync** | Windows Task Scheduler. It runs the helper each time you sign in. |

The helper does more than copy colors. It restarts SignalRGB every 3 hours and when SignalRGB stops answering. After each start of SignalRGB it reloads the cooler screen. It also puts your theme colors on other cooler screen faces that have accent colors. It writes what it did to `sync.log` in its folder.

Running the installer again keeps your settings and adds only the ones that are missing. It selects the neon cursors again and turns the mod on.

### The first start

* The first start needs internet. Some parts of the look can appear late while Windhawk downloads symbols. If they do not appear, restart the PC once more.
* The mod starts in purple and blue, and asks a few questions. The next chapter goes through them.

### Check that it works

1. Hold **Ctrl**, **Win** and **Alt**, then press **P**. The theme picker opens.
2. Click **HEALTH** at the top left.
3. Each part whose switch is on should say **RUNNING**. **Taskbar, Start, Explorer** always says **SEE WINDHAWK LOG**. That is normal.
4. If a part says **FAILED TO START**, restart the PC. The HEALTH chapter explains every message.

If the picker does not open, open Windhawk and check that **Neon Windows Styler v2** is there and turned on. If it is, restart the PC.

### Set up SignalRGB, the lights and the cooler screen

Do this in this order. Skip it if you do not use SignalRGB.

1. Open SignalRGB and check that it controls your lights.
2. After the install, close SignalRGB and open it once more, so that it loads the new effect.
3. In the picker, click **BACK** to return to the color tiles, then **SETTINGS**, then **RGB**. Set **Follow the theme** to **ON**. Your lights now use the theme colors.
4. Click **BACK**, then **HEALTH**. The **SignalRGB** row should say **IN SYNC**. **RGB restart script** should say **INSTALLED**.
5. Only if your cooler has a screen: open the **LCD** tab and turn on **Neon face on the screen**.
6. Only if you want GIFs or videos on that screen: see the **LCD** tab.

If you install SignalRGB later, you do not need to run the installer again. Open SignalRGB once, turn on **Follow the theme**, then restart SignalRGB. The helper script is then not installed, so nothing restarts SignalRGB or reloads the cooler screen for you.

## 4. Your first ten minutes

Open the picker with **Ctrl+Win+Alt+P**. It stays open until you click the **X** in its corner. Click **SETTINGS** to see the tabs. Changes apply at once. If the button **RESTART EXPLORER TO APPLY** appears, click it. Your open folder windows close when you do.

**First, answer the questions.** The first time the mod runs, it opens a short setup with your theme, the desktop parts, the taskbar, the app windows and the lights. Click what you want, or click **SKIP**. You can run it again from the **HEALTH** page.

**Then check what can surprise you.** These are on from the start.

1. **Volume popup:** the neon popup takes the place of the Windows one. To get the Windows popup back, set **Replace Windows popup** to **OFF** on the **POPUPS** tab.
2. **Idle screen:** when you do not touch the PC for a while, a dark screen with a clock covers the main screen. A key or the mouse closes it. Change it on the **IDLE + INTRO** tab.
3. **Power buttons:** round buttons for the bin, shut down and restart stand at the bottom right of the desktop. **Click twice** is on, so one click by accident does nothing. Keep it on.
4. **Snap zones:** hold **Shift** while you drag a window by its title bar, and three equal zones show on the main screen. Change them on the **SNAP ZONES** page, which you open from the **WINDOWS** tab.
5. **Launcher wheel:** the **Back** side button of the mouse opens it when you hold it. Change the button on the **START** tab.

**Good things that are off at first.** Turn them on when you want them.

| What | Where |
|---|---|
| Your lights follow the theme | **RGB** tab, **Follow the theme** |
| The neon face on a cooler screen | **LCD** tab, **Neon face on the screen** |
| A card with the song that plays | **MUSIC** tab, **Now-playing card** |
| Shapes that move with the sound | **MUSIC** tab, **Visualizer** |
| A day theme and a night theme | **THEME** tab, **Change by time** |
| Drag a window from any point inside it | **WINDOWS** tab, **Drag from anywhere** |
| Windows beside the taskbar icons | **TASKBAR** tab, **Apps beside the dock** |
| End an app with a middle click | **TASKBAR** tab, **Middle-click ends task** |
| A neon title when you sign in | **IDLE + INTRO** tab, **Boot intro** |

**Then make it yours.**

1. Press **Esc** to go back to the color tiles. Click a tile, or see the **THEME** tab.
2. Set the clock on the **CLOCK** tab, and the idle screen on the **IDLE + INTRO** tab.
3. Set the taskbar size on the **TASKBAR** tab, and the growing icons on the **DOCK** tab.
4. Try the launcher wheel: hold the **Back** side button of your mouse, or **Ctrl+Alt+Z**. See the **START** tab.
5. For middle-click to end task, turn on **Middle-click ends task** on the **TASKBAR** tab, and **End task** in Windows: **Settings**, **System**, **For developers**.
6. When you are happy, click **BACK**, then **HEALTH**, then **BACKUP**.

## 5. The theme picker
The theme picker is the mod's own window. You choose colors and change settings in it. It stays on top of other windows.

![Theme picker: a grid of named color tiles with stars, HEALTH at the top left, SEARCH and SETTINGS at the top right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/themes.jpg)

### Open it
1. Hold **Ctrl**, **Win** and **Alt**, then press **P**.
2. The picker opens on the grid of color themes.

Pressing the keys again brings an open picker to the front. It does not close it. You can change the keys on the **PICKER** tab.

If the picker does not open:

* Check that the mod is on in Windhawk.
* Check **Theme hotkeys switch the color theme** in Windhawk. See "The setting that is only in Windhawk" below.
* Another program may use the same keys. In Windhawk's **Settings** tab for this mod, type other keys into **Theme picker keys**.

### Move and close it
* **Move:** drag the picker by the strip with its title. It opens at the same place next time. Until you move it, it opens on the main screen.
* **Close:** click the **X** in the top right corner. A click outside the picker does not close it.
* **Esc:** goes one step back, for example from a tab to the grid. It does not close the picker.

### The first screen
The picker opens on **FAVORITES** when you have starred a theme, and on all themes when you have not.

#### Favorites
This page shows only your starred themes.

![The FAVORITES page: the starred themes as color tiles, ALL THEMES and MY THEMES at the bottom left, the version and RESET at the bottom right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/favorites.jpg)

| Click | What it does |
|---|---|
| A color tile | Uses that theme at once. |
| The star on a tile | Takes the theme off this page. |
| **ALL THEMES** | Shows all the ready themes. |
| **MY THEMES** | Shows the themes you saved yourself. |
| **RESET** | Takes all stars away. It shows **SURE?** for 3 seconds. Click it again to do it. Your saved themes stay. |
| **<** and **>** | Turn the page. They show when you have more than 24 favorites. |

**HEALTH**, **SEARCH**, **SETTINGS** and **VERSION** work as on the page with all themes.

#### All themes

| Click | What it does |
|---|---|
| A color tile | Uses that theme at once. The theme's name shows for a moment near the bottom of the main screen. The chosen tile glows. |
| The **CUSTOM** tile | Opens the CUSTOM page: the color wheel for your own two colors, and **MY THEMES**. It has no star. |
| The tile after the last ready theme | Shows the saved theme you used last. One click uses it again. It glows while you use it. With no saved themes, it says **MY THEMES** and opens that page. |
| The star on a tile | Marks or unmarks the theme as a favorite. It does not change the colors. Every tile but **CUSTOM** has one. |
| **HEALTH** | Opens the HEALTH page. Your profiles are there too. |
| **SEARCH** | Finds a setting by its name. |
| **SETTINGS** | Opens the tabs with all settings. |
| **RANDOM THEME** | Picks another theme for you, never **CUSTOM** and never the one you have now. |
| **FAVORITES** | Shows only your starred themes. |
| **VERSION** at the bottom right | Opens the UPDATES page. It says **UPDATE TO** when a newer version is ready. |
| **X** | Closes the picker. |

### The first-start setup
The first time the mod runs, it asks a few questions. It opens by itself a few seconds after the install or after you sign in. After a new install, answer the questions first and then restart the PC. It waits while a fullscreen program or the boot intro is on the screen.

![The first-start setup: a page with switches, and the buttons BACK, SKIP and NEXT](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/setup.jpg)

| Page | What you choose |
|---|---|
| 1 Choose a theme | One of the 26 ready themes. It shows at once. |
| 2 The desktop | Desktop clock and its style, the weekday and its font, the date and how it is written, 24-hour clock, visualizer and its style, now-playing card, idle screen. |
| 3 Taskbar and windows | Neon taskbar with its style and position, dock animation and its curve, apps beside the dock, classic look, window borders, snap zones, drag from anywhere and its key. The button **SET UP ZONES** opens the **SNAP ZONES** page. |
| 4 Font and windows | The font of the names, the look of Start, File Explorer, Settings, Task Manager and notifications, and the color of the Start button. |
| 5 Lights, popups and power | Lights that follow the theme and their look, the neon face on a cooler screen, boot intro and its style, volume popup and its position, the power buttons and their corner, and **Click twice** for them. |

1. Click **ON** or **OFF** beside a name to change it. Click a name at the right to choose that look; this also turns the part on. For a font, a style or the look of the lights, click **CHANGE**: it opens the list of fonts, where you try them and click **BACK**, or a picture of each one, where one click chooses. Every row already shows what is set now. Nothing changes unless you click.
2. Click **NEXT**, and **DONE** on the last page. **BACK** goes one page back. **SKIP** leaves the other pages out and keeps what you chose so far.
3. Save your open work and click **RESTART NOW**. The PC restarts at once. **LATER** closes the setup without a restart; restart the PC yourself when it suits you.

The clock and the visualizer come to the front on page 2, so that you see each choice. Without music the visualizer shows sample bars there. If the picker covers them, drag it by its title.

On page 5 a live picture under the picker shows what your lights do. Click a name beside **Look of the lights** and the picture and the lights change. It needs SignalRGB and **Follow the theme** on **ON**.

![Page 5 of the setup with the look Rings chosen, and the live picture of the lights under it](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/setup-lights.jpg)

All of these are normal settings. You can change them later on their own tabs. To run the setup again, click **HEALTH**, then **RUN SETUP**. To turn it off, set **First-start setup** to **OFF** on the **PICKER** tab.

The setup does not open by itself on a PC where you already changed something in the picker.

### Search
1. Click **SEARCH** on the first screen or above the tabs.
2. Type part of a name, for example `clock size`. The results show while you type.
3. Click a result, or press **Enter** for the first one. The picker opens its tab, and the row lights up for a moment.

![The search page: the typed words at the top and results with their tab, group and name](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/search.jpg)

* You can type several words in any order. A word may also be a tab or a group title, for example `idle` or `lcd date`.
* The search also finds the pages Health, Profiles and First-start setup.
* **Backspace** deletes a letter. **Esc** empties the text, and a second **Esc** goes back.
* When there are more than 12 results, turn the mouse wheel or click **<** and **>**.

To turn it off, set **Setting search** to **OFF** on the **PICKER** tab.

### Favorites
The theme switch keys, **Ctrl+Alt+P**, go to the next theme without opening the picker. With stars on some tiles, they go through the starred themes only. With no stars, they go through all themes. You can star the ready themes on the page with all themes and your saved themes on **MY THEMES**. **CUSTOM** cannot have a star.

### Your own colors
1. Click the **CUSTOM** tile. If the picker shows **FAVORITES**, click **ALL THEMES** first.
2. Click **FIRST** or **SECOND** to choose which color you change.
3. Click or drag in the color wheel. Around the wheel changes the color. Toward the edge makes it stronger.
4. Drag on the bar beside the wheel to make the color brighter or darker.
5. Click **APPLY**. The mod now uses the **Custom** theme with your two colors.

![The Custom colors page: a color wheel, a brightness bar, the first and second color, APPLY, SAVE AS THEME, MY THEMES and BACK](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/color-wheel.jpg)

**BACK** or **Esc** leaves without changing the theme. You can also type a color code for the chosen color; it counts at its sixth character.

### Your saved themes
You can keep your own pairs of colors as themes. There is room for 999.

1. Click **CREATE NEW THEME** on **MY THEMES**, or the **CUSTOM** tile on the page with all themes, and choose your two colors.
2. Click **SAVE AS THEME**.
3. Type a name of up to 14 characters.
4. Press **Enter** or click **SAVE**. **Esc** cancels.

The new theme is in use at once, and the **MY THEMES** page opens with it. Later, click **MY THEMES** on the CUSTOM page or on **FAVORITES**. On the CUSTOM page, the number on the button says how many themes you saved.

![The MY THEMES page: saved themes as color tiles with a star and an X, BACK and CREATE NEW THEME](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/my-themes.jpg)

| Click | What it does |
|---|---|
| A theme tile | Uses that theme at once. The tile of the theme in use glows. |
| The star on a tile | Marks or unmarks the theme as a favorite. |
| The X on a tile | Deletes the theme. The tile shows **SURE?** for 3 seconds. Click **SURE?** or the X again to delete it. |
| **<** and **>** | Turn the page. They show when you have more than 24 themes. The mouse wheel turns pages too. |
| **CREATE NEW THEME** | Opens the color wheel. Choose your two colors there and click **SAVE AS THEME**. |
| **BACK** | Goes back to the page you came from. **Esc** does the same. |

A saved theme works like any other theme. You can use it with the theme switch keys, as day or night theme, with your own picture and with **RANDOM THEME**. The saved theme you used last has a tile of its own on the page with all themes. Backups hold your saved themes; profiles do not.

### The settings tabs
1. Click **SETTINGS**.
2. Click a tab name at the top.
3. Change a row.
4. Click **BACK** to return to the grid.

The settings are grouped under short titles. The **LCD** tab has a second row of page names. On the **RGB**, **RGB FX** and **LCD** tabs, and on the last page of the setup, a live picture can show under the picker, or above it when there is no room below. Those chapters explain it.

### How each kind of row works

| Row | How you use it |
|---|---|
| Switch, shows **ON** or **OFF** | Click the row to change it. |
| Number, with a minus and a plus | Click minus or plus to step. Or click the number, type a new one. It takes effect one second after you stop typing. **Enter** takes it at once, and **Esc** puts the old number back. A number outside the allowed range becomes the nearest allowed one. |
| Choice | Each click shows the next value. After the last one it starts again. |
| Choice with a page | Opens a page that shows every value. One click chooses it. **BACK** or **Esc** keeps the old one. The rows are **Theme**, **Day theme**, **Night theme**, **Look**, **Pointers** and the styles of the clock, the boot intro, the visualizer and the taskbar. A page of themes shows each theme's name and two colors. With many themes, **<** and **>** or the mouse wheel turn the pages. |
| List (some rows on the **LCD** tab, **Wheel apps**, **Monitors**, **Sound devices**, the program lists and the fonts) | Opens a page. Click what you want; rows with **ON** or **OFF** switch one by one. **BACK** returns. The mouse wheel turns the pages. Each font is written in its own letters and shows at once when you click it. |
| Color | Opens the color wheel. Choose a color or type its code, then click **APPLY**. **BACK** or **Esc** leaves it as it was. |
| Text or keys | Click the row and type. **Backspace** deletes. **Enter** keeps it. **Esc** cancels. |
| Picture file | See the **LCD** tab. |
| Sound file | Opens a page of sounds. Click one to choose it and hear it. The X at the right of the row takes it away. |
| Dim row | It can't do anything now. Often it says which switch it needs. |

* Pasting does not work in the picker. Type the text.
* If you click somewhere else in the picker while typing, the text is kept. If you close the picker while typing, it is not.
* Keys are written like `Ctrl+Alt+P`: one or more of `Ctrl`, `Alt`, `Shift` and `Win`, then a letter, a digit or `F1` to `F24`. Text that is not a valid key is ignored. **TAKEN** beside keys means another program already uses them.

### Dim rows
A dim row cannot change anything right now, and clicks on it do nothing. For example, the two color rows are dim unless the theme is **Custom**. They are then named **Theme color 1** and **Theme color 2** and show the colors of the theme in use.

### RESTART EXPLORER TO APPLY
Most changes show at once. A few need Windows Explorer to start again. After you change one of those, the button **RESTART EXPLORER TO APPLY** appears at the bottom. Each tab's chapter names its settings that need it.

1. Save your work in open Settings windows.
2. Click **RESTART EXPLORER TO APPLY**.

The taskbar disappears for a moment and comes back. Open folder windows and the Settings app close. Start and search restart too. Task Manager is not closed: close it and open it again yourself.

### The picker and Windhawk's Settings tab
Windhawk has its own **Settings** tab for this mod. Use the picker for daily changes.

* A change in the picker wins over the value in Windhawk.
* Windhawk's **Settings** tab keeps showing its own value. It does not show what you chose in the picker.
* If you later give that setting a new value in Windhawk and save, the Windhawk value wins again.
* Setting everything in Windhawk back to default does not undo a picker choice for a setting whose Windhawk value did not change.
* Favorites and the picker's position exist only in the picker.

The picker itself stays almost solid, also with a low **Glass darkness**, so that you can read it.

With a portable copy of Windhawk, a change in the picker may not reach all parts of Windows until the settings are saved in Windhawk or the PC restarts.

## 6. The HEALTH page
The HEALTH page shows what is running and what is not. It updates every second. It also saves and restores your settings.

![The HEALTH page: two columns of rows with their states, RUN SETUP and PROFILES at the top left, and the BACKUP, RESTORE and BACK buttons](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/health.jpg)

1. Open the picker.
2. Click **HEALTH**.

Click **BACK** to return to the grid. A click on a tab name opens that tab. **RUN SETUP** opens the questions of the first start again. **PROFILES** opens the page with your saved setups, see below.

### SignalRGB
This row is about the link to the lighting program SignalRGB.

| State | Meaning | What to do |
|---|---|---|
| **OFF** | **Follow the theme** is off. | Nothing, if you do not use SignalRGB. Else turn it on, on the **RGB** tab. |
| **NOT RUNNING** | SignalRGB is not running. | Start SignalRGB. |
| **NOT REACHED** | SignalRGB runs, but does not answer the mod. | Wait a little, as the mod tries again. Then restart SignalRGB. |
| **IN SYNC** | SignalRGB has your colors. | Nothing. |
| **RESTART SIGNALRGB ONCE** | SignalRGB has not loaded the mod's newest files yet. | Close SignalRGB fully and start it again. |

**(HEAT)** after the state means the processor or graphics card is over its heat limit, and the red warning is on. See the **RGB FX** tab.

### RGB restart script
This is a helper script that the install kit adds for SignalRGB users. It restarts SignalRGB every 3 hours and when it stops answering, and rebuilds the cooler screen faces afterward.

| State | Meaning | What to do |
|---|---|---|
| **INSTALLED** | The script file is on the PC. This does not show whether it is running. | Nothing. |
| **NOT INSTALLED** | The script file is not there. The rest of the mod works without it. | Nothing, unless you want it. Then see "Install". |

### The four key rows
**Theme**, **Picker**, **Wheel** and **Sound** show the keys you have set.

| State | Meaning | What to do |
|---|---|---|
| **OK** | The keys work. | Nothing. |
| **OFF** | The feature is off. For **Sound**, it can also mean that no keys are set. | Turn the feature on. **Wheel** is on the **START** tab. **Sound** needs **Clock, idle screen, popups** on the **THEME** tab and keys on the **POPUPS** tab. |
| **TAKEN BY ANOTHER APP** | Another program uses the same keys. | Choose other keys. **Theme** and **Picker** keys are on the **PICKER** tab, **Wheel** keys on **START**, **Sound** keys on **POPUPS**. |

### Taskbar, Start, Explorer
This row always says **SEE WINDHAWK LOG**. It is not an error. The page cannot check the look of these parts. If they look wrong, open this mod's log in Windhawk.

### The other rows
Each row is one part of the mod.

| Row | Its switch |
|---|---|
| **Download watcher** | **POPUPS** tab, **Download watcher** |
| **Middle-click end task** | **TASKBAR** tab, **Middle-click ends task** |
| **Clock, idle, volume** | **THEME** tab, **Clock, idle screen, popups** |
| **Themes by time** | **THEME** tab, **Change by time** |
| **Drag from anywhere** | **WINDOWS** tab, **Drag from anywhere** |
| **Apps beside the dock** | **TASKBAR** tab, **Apps beside the dock** |
| **Wallpaper** | **WALLPAPER** tab, **Mod wallpaper** |
| **Snap zones** | **WINDOWS** tab, **Snap zones** |
| **Window borders** | **WINDOWS** tab, **Window borders** |
| **Power and uptime** | **DESKTOP** tab, **Power buttons** |
| **Mouse pointers** | **DESKTOP** tab, **Mouse pointers** |
| **Game mode** | **GAME** tab, **Game mode** |
| **Launcher wheel** | **START** tab, **Launcher wheel** |
| **Theme hotkeys** | Only in Windhawk, see below |
| **SignalRGB sync** | **RGB** tab, **Follow the theme** |
| **Boot intro** | **IDLE + INTRO** tab, **Boot intro** |
| **Visualizer** | **MUSIC** tab, **Visualizer** |
| **Now-playing card** | **MUSIC** tab, **Now-playing card** |

| State | Meaning | What to do |
|---|---|---|
| **RUNNING** | The part started. Its own smaller switches may still hide things. | Nothing. |
| **OFF** | Its switch is off. | Turn the switch on if you want the part. |
| **FAILED TO START** | The switch is on, but the part did not start. | Turn the switch off and on again. If that does not help, restart the PC. Then look at the mod's log in Windhawk. |

### BACKUP and RESTORE
**BACKUP** saves your settings, custom colors, saved themes, favorites and the looks of your themes to the file `Neon Windows Styler backup.txt` in your **Documents** folder.

1. Click **BACKUP**.
2. Wait for **SAVED TO DOCUMENTS**. **COULDN'T SAVE** means the file could not be written.

There is only one backup file. Each **BACKUP** replaces it. To keep an older one, copy the file and give the copy another name.

**RESTORE** puts the saved settings back.

1. Click **RESTORE**.
2. The page shows **RESTORED** and the number of settings. **NO BACKUP IN DOCUMENTS** means there is no backup file.
3. If **RESTART EXPLORER TO APPLY** appears, click it.

Before it restores, the mod saves your current settings to `Neon Windows Styler backup (before restore).txt`. To go back to them, first give your `Neon Windows Styler backup.txt` another name. Then rename the "(before restore)" file to `Neon Windows Styler backup.txt` and click **RESTORE** again.

The backup does not hold your picture files, the places you dragged things to, the Windhawk-only setting or the picker's position.

### Profiles
A profile is your whole setup under one name. Save one before you try things out, and load it to have everything back. There are four, and all work the same.

![The profiles page: four names, each with the day it was saved, LOAD and SAVE](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/profiles.jpg)

1. Set up the mod the way you like it.
2. Open the picker, click **HEALTH**, then **PROFILES**.
3. Click **SAVE** beside a name.
4. To bring it back later, click **LOAD** beside it, and once more when it shows **SURE?**.
5. If **RESTART EXPLORER TO APPLY** shows, click it.

* **Names:** click a name, type a new one of up to 20 letters and press **Enter**. An empty name brings the first name back.
* **SURE?** shows for 3 seconds when a click would replace something: when you load, and when you save over a profile that is not empty.
* **LAST LOADED** marks the profile you loaded last. It stays there when you change settings afterwards.
* A profile leaves out the picker tools, the switches for updates, the themes by time of day, all shortcut keys and the **Back to start** switches. These stay as they are. It does hold the theme, your own two colors, your favorites and the looks of the ready themes. It does not hold your saved themes or their looks.
* Before it loads, the mod saves your current settings to `Neon Windows Styler backup (before profile).txt` in **Documents**.
* The profiles are files in your **Documents** folder: `Neon Windows Styler profile 1.txt` to `profile 4.txt`. You can copy them to another PC.

To turn it off, set **Profiles** to **OFF** on the **PICKER** tab. The files stay.

## 7. The UPDATES page
The UPDATES page shows your version, tells you what is new, and installs a newer version for you.

![The UPDATES page: the switches at the top, your version, the button CHECK NOW, and the buttons BACK TO, REPORT A PROBLEM and BACK](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/updates.jpg)

### Open it
1. Open the picker.
2. Click the version at the bottom right of the grid.

When a newer version is ready, that place glows and shows **UPDATE TO** and the number. Windows also shows one message for each new version. A click on the message opens this page.

### Install an update
1. Save your work.
2. Read the list of what is new.
3. Click **UPDATE TO** and the number. The mod looks once more for the newest version and downloads it.
4. Windows asks for permission for **Windhawk**. Click **Yes**.
5. The picker closes, and the taskbar can look plain for a few seconds.
6. A message says that the new version is installed. This takes up to two minutes.

* **What stays:** your themes, choices, profiles and pictures. The update replaces only the mod and adds the settings that are new.
* **If the new version does not start:** the mod puts your version back by itself and tells you. If Windows Explorer crashed, a small window **Windhawk toolkit** can appear as well. Click **Close toolkit** there.
* **If you click No:** nothing is changed. You can click the button again at any time.

### Go back to the version before
After an update, the button at the bottom left says **BACK TO** and the number of the version before.

1. Click it.
2. Click **Yes** when Windows asks.

The version you left is not announced again. You can still install it from this page. Only the last version before yours is kept.

### Every setting: New versions

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Look for updates** | ON makes the mod look for a newer version a minute after it starts, and then once a day. OFF makes it look only when you click **CHECK NOW**. | ON or OFF | ON |

### Every setting: Beta versions

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Get beta versions (may be unstable)** | ON also offers beta versions. They are still being tested and may be unstable. OFF offers only finished versions. | ON or OFF | OFF |

### What the messages mean

| Message | Meaning | What to do |
|---|---|---|
| **YOU HAVE THE NEWEST VERSION** | There is nothing newer. | Nothing. |
| **NOT REACHED. CHECK YOUR INTERNET CONNECTION** | GitHub did not answer, or the download stopped. | Check your connection and click the button again. By itself the mod tries again after an hour. |
| **THE UPDATE IS DAMAGED OR NOT GENUINE** | A file is not exactly as it was published. Nothing was installed. | Try again later. If it stays, report it. |
| **WINDOWS WAS NOT ALLOWED TO INSTALL** | You clicked **No**, or did not answer Windows in time. | Click the button again if you want the update. |
| **THE OTHER VERSION DID NOT START** | Your version from before is back. | Click **REPORT A PROBLEM**. |
| **A PORTABLE WINDHAWK NEEDS THE NEW KIT** | The update works only with an installed Windhawk. | Install the newer kit. See "Back up, update and remove". |

### Report a problem
**REPORT A PROBLEM** opens a page on GitHub in your browser. The version of the mod and of Windows are filled in already. You write what happened, read everything, and send it yourself. You need a free GitHub account. The page is public, so do not write anything private.

### Safety and privacy
* The mod asks GitHub for a small file with the newest version number. It sends nothing about you or your PC. GitHub sees your internet address, as every website does.
* Every update is signed by the author. The mod checks the signature before it shows an update, and again before it installs one.
* An older version is refused, except the one you go back to with the button.

## 8. THEME

This tab sets how the mod looks: the theme, the text, the dark glass and the font. It also sets a day and a night theme, the Classic look and which parts of Windows get the neon look.

![The THEME tab with the groups Theme, Themes by time of day, Classic look and Neon look on](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-theme.jpg)

**You need:** Nothing else.

Most changes show at once. The time of day can take up to 20 seconds. **Start and search**, **File Explorer**, **Settings app**, **Task Manager**, **Notifications** under **Neon look on**, **Classic look** and **Right-click menus** can need **RESTART EXPLORER TO APPLY**. That button appears when you click one of them. It closes your open folder windows and the Settings app. The task manager Argus is the exception: close and reopen it to see a new theme or text color.

### Set up a theme

A theme recolors every part of the mod in one step.

1. Press **Ctrl+Win+Alt+P** to open the picker.
2. Click a tile on the first screen.
3. Or click **SETTINGS**, then **THEME**, then the **Theme** row, and click the theme there.

The themes, in order, each with its first and second color:

| Theme | Colors | First | Second |
|---|---|---|---|
| **Custom** | your own two | your choice | your choice |
| **Neon** | purple and blue | `#b026ff` | `#2f8bff` |
| **Taillight** | red and orange | `#ff1e3c` | `#ff8a00` |
| **Night vision** | green and teal | `#39ff14` | `#00e5c0` |
| **Ice** | cyan and white | `#00e5ff` | `#dff8ff` |
| **Synthwave** | hot pink and cyan | `#ff2bd6` | `#00e5ff` |
| **Toxic** | lime and purple | `#c6ff00` | `#9d00ff` |
| **Gold rush** | gold and orange | `#ffc400` | `#ff6a00` |
| **Arctic** | white and deep blue | `#f4f8ff` | `#1e6bff` |
| **Crimson** | red and white | `#ff0033` | `#ffe8ec` |
| **Sakura** | pink and lavender | `#ff6fb5` | `#b69cff` |
| **Ocean** | teal and blue | `#00d1b2` | `#0077ff` |
| **Boost** | electric blue and orange | `#00a2ff` | `#ff7a00` |
| **Fire and ice** | orange-red and ice blue | `#ff4500` | `#00c8ff` |
| **Lava** | red and molten amber | `#ff2a00` | `#ffb000` |
| **Sunset** | coral and violet | `#ff5e3a` | `#c13cff` |
| **Copper** | copper and cream | `#ff7b39` | `#ffd9a0` |
| **Aurora** | green and violet | `#00ffa3` | `#7a5cff` |
| **Deep sea** | deep blue and aqua | `#0047ff` | `#00ffd5` |
| **Matrix** | green and dark green | `#00ff41` | `#008f11` |
| **Vaporwave** | hot pink and gold | `#ff2e88` | `#ffb52e` |
| **Joker** | purple and acid green | `#8f00ff` | `#39ff14` |
| **Police** | red and blue | `#ff0022` | `#0055ff` |
| **Ghost** | white and steel gray | `#ffffff` | `#8a9bb0` |
| **Carbon red** | red and silver | `#ff1a1a` | `#c9c9c9` |
| **Royal** | royal blue and gold | `#2b4cff` | `#ffcc33` |
| **Miami Nights** | hot pink and cyan | `#f052a5` | `#29dce6` |

### Set up your own two colors

The **Custom** theme uses two colors that you choose. The **Custom** tile on the page with all themes opens a color wheel, see the theme picker chapter. There you can also save your colors as a theme. While **Theme** is **Custom**, the rows **Custom color 1** and **Custom color 2** on the **THEME** tab open the same wheel. With any other theme these rows are named **Theme color 1** and **Theme color 2**. They only show the colors of the theme in use.

How to type a color on the wheel:

* A color is written as six characters after a `#`, for example `#b026ff`. This is called a hex code. Many websites and drawing programs show it for any color.
* The first two characters are the amount of red, the next two green, the last two blue. Each pair goes from `00` (none) to `ff` (full). `#ff0000` is red and `#ffffff` is white.
* Use the digits `0` to `9` and the letters `a` to `f`. You can leave out the `#`. The wheel shows the color at the sixth character. Then click **APPLY** or press **Enter**.
* Type the code. Pasting does not work.
* **Text color** and **Glass color** open a wheel of their own.

### Set up the glass and corners

The glass is the dark, see-through background of the mod. The corners give its shape.

1. On the **THEME** tab, click the plus or minus at **Glass darkness**. You can also click the number and type one.
2. Lower values show more of what is behind. Higher values make text easier to read.
3. Click **Angled corners** to switch between the two corner shapes.

**Glass darkness** changes the tint on the taskbar, Start and the other themed parts, and on the themed app windows. Which apps are themed is set under **Neon look on**. The theme picker and some small popups of the mod keep their own darkness.

### Give a theme its own look

A theme changes the colors and the wallpaper. It can also bring its own style, for example one RGB look for **Joker** and another for **Ice**.

1. Choose the theme.
2. Set up the style on the tabs, for example **Look** on the **RGB** tab and **Clock style** on the **CLOCK** tab.
3. On the **THEME** tab, click **REMEMBER LOOK FOR** with the name of your theme.

From now on the look comes with this theme, however you switch: with a click, the theme keys, **RANDOM THEME** or the time of day. All other themes get back the look they had before you switched to this theme.

* **Later changes:** style changes you make while you use the theme stay with it. You do not need to click again.
* **FORGET LOOK OF** takes the look away. It shows **SURE?** for 3 seconds. Click it again to do it. The theme then uses the normal look of the other themes.

| Comes with the theme | Stays the same for all themes |
|---|---|
| The **RGB** tab, and the beat style and visualizer bars on the **RGB FX** tab | **Follow the theme**, **Beat with Spotify**, blinking, volume and heat alert |
| **Clock style**, weekday color and font, glow and shadow of the desktop clock | The sizes and the place of the clock, and what it shows |
| **Style**, glow and peak marks of the desktop visualizer | Its size and place |
| **Taskbar style** and the taskbar animations | The size, the position and the icons of the taskbar |
| The picture of the cooler screen with its place, size and movement, and its glow and lights | The clock, the gauges and the readouts on the cooler screen |

All switches that turn a whole part on or off also stay as they are.

### Set up themes by time of day

The mod can use one theme for the day and another one for the night.

1. On the **THEME** tab, set **Change by time** to **ON**.
2. Set **Day starts at (hour)** and **Night starts at (hour)**. The hours go from 0 to 23, so 20 is 8 in the evening.
3. Click **Day theme** and click the theme you want. Do the same for **Night theme**.

* The theme changes when the day or the night starts. After the PC was off or asleep, it is set when the PC runs again.
* You can still pick any theme yourself. Your pick stays until the next change of day and night.
* The night can go past midnight, for example from 20 to 7. The day can too, for example from 22 to 6 if you work at night.
* The same hour in both rows means that it is always day.
* A theme set by the time shows no name on the screen, so it does not disturb a game or a film.
* When you turn **Change by time** off, the theme you have now stays.

### Classic look

The Classic look gives Windows the shine and the shapes of Windows 7 in the colors of your theme. It is not another theme: every theme and your own **Custom** colors work with it. It is off at the start.

![The Classic look: a glossy right-click menu with an icon strip, a jump list, the round Start button and a taskbar button with its title](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/classic.jpg)

#### Set it up

1. Open the picker, click **SETTINGS**, then **THEME**.
2. Set **Classic look** to **ON**.
3. If **RESTART EXPLORER TO APPLY** appears, click it. It closes your open folder windows.

You can also turn it on in the first-start setup, on page **3 OF 5**.

#### What each switch does

**Classic look** is the main switch. While it is off, everything looks as it did before and the other Classic switches are dim. The other switches are on already and **Start menu** is set to **Glossy**, so the main switch shows the whole look at once.

* **Right-click menus** (**THEME** tab): right-clicking the desktop, a file or a folder opens the full classic menu, glossy and with a neon edge. Other menus of Windows itself get the look too. Jump lists, the menus of the taskbar buttons, get a neon edge and glossy rows.
* **Notifications** (**THEME** tab): notifications, Quick Settings and the calendar get classic corners and a bright upper edge.
* **Start menu** (**THEME** tab): **Glossy** adds the shine and the classic corners to Start and search. **None** leaves them as they are.
* **Classic taskbar** (**TASKBAR** tab): a glossy bar from edge to edge, with its buttons at the left and a title beside each icon.
* **Start orb** (**START** tab): a round glass Start button with a neon ring.
* **App windows** (**THEME** tab): File Explorer, Settings and Task Manager get classic corners, glossy buttons and rows.

A switch is also dim while its neon part is off. For example, **Classic taskbar** needs **Neon taskbar**, and **Start orb** needs **Dock and Start**. **App windows** needs at least one of **File Explorer**, **Settings app** and **Task Manager**.

**Right-click menus** needs **RESTART EXPLORER TO APPLY**. So does **Classic look** while that switch is on. The other Classic switches change without it.

#### The short menu of Windows 11

Hold **Ctrl** while you right-click to open the short Windows 11 menu.

#### While the classic taskbar is on

The classic taskbar has no dock. **Apps beside the dock**, the zoom of the dock icons and **Taskbar style** rest, and their rows are dim. Your choices are kept and come back when you turn **Classic taskbar** off. You do not have to change the taskbar settings of Windows.

#### What stays unchanged

* The menus that other programs draw themselves, including the menus of their icons near the clock.
* The window frames and title bars of other programs.
* The layout of the Windows 11 Start menu. **Glossy** changes only how it looks.

### Neon look

The dark glass look with a neon edge, chosen app by app. The colors come from the theme. The taskbar has its own switch on the **TASKBAR** tab.

#### Set it up

1. Set the switch of each app you want to **ON**.
2. If **RESTART EXPLORER TO APPLY** appears, click it.
3. Open the app to see the result.

#### Use it

* **Task Manager** with Argus: Argus is another task manager (argustask.com). Close and reopen it after you turn the switch on or change the theme. Its see-through background shows only when Argus uses its dark theme.
* **Clock, idle screen, popups** is the main switch for the extras on the desktop: the clock, the idle screen, the volume popup, the lock key popup and sound switching.

### Every setting: Theme

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Theme** | Picks the two neon colors that every part of the mod uses. A click opens a page with every theme, your saved ones too. One click on a theme chooses it. **Custom** uses your two colors and every other choice is a ready-made pair. | Custom, Neon (purple and blue), Taillight (red and orange), Night vision (green and teal), Ice (cyan and white), Synthwave (hot pink and cyan), Toxic (lime and purple), Gold rush (gold and orange), Arctic (white and deep blue), Crimson (red and white), Sakura (pink and lavender), Ocean (teal and blue), Boost (electric blue and orange), Fire and ice (orange-red and ice blue), Lava (red and molten amber), Sunset (coral and violet), Copper (copper and cream), Aurora (green and violet), Deep sea (deep blue and aqua), Matrix (green and dark green), Vaporwave (hot pink and gold), Joker (purple and acid green), Police (red and blue), Ghost (white and steel gray), Carbon red (red and silver), Royal (royal blue and gold), Miami Nights (hot pink and cyan) | Custom |
| **Custom color 1** | The first neon color of the **Custom** theme, for example the start of each neon edge. A click opens the color wheel for both colors. While another theme is chosen, the row is named **Theme color 1**. It then shows the first color of that theme, is dim and takes no clicks. | A color such as `#b026ff` | `#b026ff` |
| **Custom color 2** | The second neon color of the **Custom** theme, for example the end of each neon edge. A click opens the color wheel for both colors. While another theme is chosen, the row is named **Theme color 2**. It then shows the second color of that theme, is dim and takes no clicks. | A color such as `#2f8bff` | `#2f8bff` |
| **Text color** | The color of the mod's text. Click it to choose it on the color wheel, or type its code there. It applies to every theme, so pick a light color that reads well on your glass color. | A color such as `#f4f2ff` | `#f4f2ff` |
| **Glass color** | The color of the dark glass behind the parts of the mod. Click it to choose it on the color wheel, or type its code there. It applies to every theme. | A color such as `#0b0616` | `#0b0616` |
| **Glass darkness** | How strongly the glass color covers what is behind it, on the taskbar, Start and the themed app windows. 0 is clear with no tint and 100 is solid. The theme picker itself always stays almost solid. | 0 to 100, step 5 | 72 |
| **Angled corners** | **ON** gives two small and two large corners: top left and bottom right are small, the other two are large. **OFF** rounds all four corners evenly. | ON or OFF | ON |
| **Font** | The font of the neon taskbar, and also of the picker, the launcher wheel, the download cards and the power and uptime widget. Click the value and choose from the list. | A list of the installed fonts | `Bahnschrift` |

### Every setting: Themes by time of day

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Change by time** | ON changes the theme when your day and your night start. OFF leaves the theme alone and keeps the one you have now. | ON or OFF | OFF |
| **Day starts at (hour)** | The hour when the day theme comes, on the 24-hour clock. 7 is 7 in the morning. | 0 to 23 | 7 |
| **Day theme** | The theme for the day. A click opens a page with every theme and its two colors. **Custom** uses your own two colors. | Custom, Neon (purple and blue), Taillight (red and orange), Night vision (green and teal), Ice (cyan and white), Synthwave (hot pink and cyan), Toxic (lime and purple), Gold rush (gold and orange), Arctic (white and deep blue), Crimson (red and white), Sakura (pink and lavender), Ocean (teal and blue), Boost (electric blue and orange), Fire and ice (orange-red and ice blue), Lava (red and molten amber), Sunset (coral and violet), Copper (copper and cream), Aurora (green and violet), Deep sea (deep blue and aqua), Matrix (green and dark green), Vaporwave (hot pink and gold), Joker (purple and acid green), Police (red and blue), Ghost (white and steel gray), Carbon red (red and silver), Royal (royal blue and gold), Miami Nights (hot pink and cyan) | Neon (purple and blue) |
| **Night starts at (hour)** | The hour when the night theme comes, on the 24-hour clock. 20 is 8 in the evening. | 0 to 23 | 20 |
| **Night theme** | The theme for the night, chosen in the same way as the day theme. | Custom, Neon (purple and blue), Taillight (red and orange), Night vision (green and teal), Ice (cyan and white), Synthwave (hot pink and cyan), Toxic (lime and purple), Gold rush (gold and orange), Arctic (white and deep blue), Crimson (red and white), Sakura (pink and lavender), Ocean (teal and blue), Boost (electric blue and orange), Fire and ice (orange-red and ice blue), Lava (red and molten amber), Sunset (coral and violet), Copper (copper and cream), Aurora (green and violet), Deep sea (deep blue and aqua), Matrix (green and dark green), Vaporwave (hot pink and gold), Joker (purple and acid green), Police (red and blue), Ghost (white and steel gray), Carbon red (red and silver), Royal (royal blue and gold), Miami Nights (hot pink and cyan) | Deep sea (deep blue and aqua) |

### Every setting: Classic look

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Classic look** | ON gives Windows the shine and shapes of Windows 7 in the colors of your theme. OFF keeps the normal look of the mod. It needs **RESTART EXPLORER TO APPLY** while **Right-click menus** is on. | ON or OFF | OFF |
| **App windows** | ON gives File Explorer, Settings and Task Manager classic corners and glossy buttons and rows. OFF leaves them as before. It needs **Classic look** and the neon look of at least one of the three. | ON or OFF | ON |
| **Right-click menus** | ON opens the full classic right-click menu and makes the menus and jump lists of Windows glossy; hold **Ctrl** while you right-click for the short Windows 11 menu. OFF leaves the menus as before. It needs **Classic look** and **RESTART EXPLORER TO APPLY**. | ON or OFF | ON |
| **Notifications** | ON gives notifications, Quick Settings and the calendar classic corners and a bright upper edge. OFF leaves them as before. It needs **Classic look** and **Notifications** of the Neon look. | ON or OFF | ON |
| **Start menu** | **Glossy** adds the shine and classic corners to Start and search; the layout stays. **None** leaves them as before. It needs **Classic look** and **Start and search**. | None, Glossy | Glossy |

### Every setting: Neon look on

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Start and search** | Gives the Start menu and Windows search the neon look; off leaves them as Windows draws them. Needs **RESTART EXPLORER TO APPLY**. | ON or OFF | ON |
| **File Explorer** | Gives File Explorer windows the neon look; off leaves them as Windows draws them. Needs **RESTART EXPLORER TO APPLY**. | ON or OFF | ON |
| **Settings app** | Gives the Windows Settings app the neon look; off leaves it as Windows draws it. Needs **RESTART EXPLORER TO APPLY**. | ON or OFF | ON |
| **Task Manager** | Neon look for Task Manager: side menu, search box, toolbar and a see-through background. If the task manager Argus is installed, this row reads **Task Manager (Argus)** and themes Argus too. Click **RESTART EXPLORER TO APPLY**, then close and reopen the task manager. | ON or OFF | ON |
| **Notifications** | Gives notifications and Quick Settings (the network and volume panel) dark glass and a neon edge; off leaves them as Windows draws them. Needs **RESTART EXPLORER TO APPLY**. | ON or OFF | ON |
| **Clock, idle screen, popups** | Main switch for the desktop clock, idle screen, volume popup, lock key popup and sound switching. Off turns all of them off, whatever their own switches say. | ON or OFF | ON |

### If it does not work

* **An app keeps the old look.** Click **RESTART EXPLORER TO APPLY** if it shows. Close the app and open it again, or restart the PC.
* **Menus look like normal Windows menus.** Windows draws them itself with high contrast, in a remote desktop session, or while another menu tool runs, such as StartAllBack or TranslucentFlyouts.
* **Classic look turned itself off.** This is a safety stop: it happens when the desktop starts three times within two minutes. Turn it on again. If it happens again, leave it off.
* **The theme changes by itself.** **Change by time** is **ON**. Turn it off, or choose other themes for the day and the night.
* **The day or night theme does not come.** Wait 20 seconds. Check the hours: they use the 24-hour clock, and your PC's own time counts.
* **The two color rows are dim.** They show the colors of the theme in use. Choose the **Custom** theme to change them.
* **A color you typed does not show.** It must be six characters from `0` to `9` and `a` to `f`. Otherwise the start color of that row is used.

## 9. WALLPAPER

This tab sets the wallpaper of the mod.

![The WALLPAPER tab: the pictures at the left, their movement in the middle and the pauses at the right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-wallpaper.jpg)

**You need:** Nothing else. All changes on this tab show at once.

The mod can show a picture on each screen, between the Windows background and the desktop icons. Your Windows wallpaper setting stays as it is. When you turn **Mod wallpaper** off, your Windows background shows again.

1. On the **WALLPAPER** tab, click **SET UP** beside **Pictures**.
2. Click the screen at the top. The main screen is open at first.
3. Click **WINDOWS BACKGROUND**, **THEME PICTURE** or one of your own pictures. It shows at once.

* **ADD PICTURES** adds your own PNG, JPG, JPEG, BMP or WebP pictures, up to 100 MB each. You can also drop picture files on the page. The mod copies them and leaves your files where they are. It shows the first one at once.
* The **X** on one of your pictures removes it: click it, then click **SURE?**, which shows below the picture for 3 seconds. The picture goes to the Recycle Bin.
* **OPEN FOLDER** opens `Pictures\Neon Windows Styler\Wallpapers`. It holds only your own pictures, and you can also put pictures there yourself.
* The theme pictures are in `%LOCALAPPDATA%\Neon Windows Styler\Themes`. That folder belongs to the mod: while the mod runs, they cannot be deleted or changed, and the uninstaller removes them. Each has the name of its theme, such as `neon.jpg`, with files such as `neon.map.png` and `neon.map.txt` that tell the movement what is where. The mod downloads these files, about 45 MB, by itself after you turn **Mod wallpaper** on.
* To give a theme your own picture, choose that theme, open this page, click your picture and then **USE FOR** at the bottom right. Every screen on **THEME PICTURE** then shows it with that theme. **RESET** at the same place brings the mod's picture back. Your file is not changed.
* **THEME PICTURE** changes with the theme. The **Custom** theme shows the Windows background, unless you gave it your own picture.
* A picture fills the screen. What does not fit is cut off at the sides or at the top and bottom.

### Movement

The pictures are alive: lava runs, water glitters, clouds and smoke drift, lamps flicker, and rain, snow, petals or embers fall. Each theme picture has its own movement.

![The theme pictures, one for each theme](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/wallpapers.jpg)

* To turn the movement on or off for one screen, open the page with **SET UP** and click **MOVES** or **STILL** beside the name of that screen. **Movement** on the **WALLPAPER** tab is the switch for all of them: when it is off, no screen moves. A screen on **STILL** stays still when you turn it on again.
* To choose another movement, choose the screen and its picture, then click a name in the row **MOVEMENT**. The choice belongs to that picture, so each of your own pictures can have another one. **Nothing** keeps the picture still.
* **Auto** is the movement made for the picture. For your own pictures the mod makes it itself.
* The movement stops by itself during games and full-screen programs, on a screen that a maximized window covers, and while the PC is locked or not in use. The picture then stands still and uses almost no processor time.

### Your own pictures come alive

The mod looks at each of your own pictures once, when it shows it for the first time. That takes a second or two and happens on your PC: nothing is sent anywhere. It looks for sky, water, mist and smoke, lamps and fire, the sun or the moon, and then moves what it found.

![The WALLPAPER page with the row MOVES IN IT for an own picture](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/wallpaper-moves.jpg)

The row **MOVES IN IT** shows what moves in the picture. Click a name to turn it off or on:

* **SKY**: clouds and northern lights drift.
* **WATER**: waves and glitter.
* **MIST**: mist, smoke and curtains of light.
* **LIGHTS**: lamps glow, fire flickers.
* **SUN**: the sun or the moon glows and has rays.
* **AIR**: snow, petals, sparks, fireflies or dust.

A dark name was not found, or you turned it off. You can turn on what was not found too. The row is there while the screen **MOVES** and **Auto** is chosen. The mod recognizes colors, shapes and mirror images, not objects, so it can be wrong: click **FIX THE SCAN**, turn that part off, or choose another movement.

### Fix the scan

1. On the page of the pictures, choose your picture and click **FIX THE SCAN**.
2. The colors show what the scan found. Click what a place really is, for example **WATER**, and a brush size.
3. Paint over the wrong place with the mouse. When you let go, the mod looks at the picture again, which takes a second or two.

You do not have to paint exactly. The mod finds the edges by itself, and places in the picture that look the same often join in.

| Color | Button | What moves there |
|---|---|---|
| Blue | **SKY** | Clouds and northern lights |
| Green | **WATER** | Waves and glitter |
| Yellow | **LIGHTS** | What is bright there glows and flickers |
| Violet | **SMOKE** | It drifts like smoke or mist |
| Red | **KEEP STILL** | Nothing |
| None | **ERASE** | Takes your marks away, and the scan decides again |

* **UNDO** takes back the last stroke, up to 30. **CLEAR MARKS** takes all marks of this picture away: click it, then click **SURE?**.
* **The mod learns from it.** Your marks are examples for the next pictures you add: what looks like a place you marked is more likely to be judged the same way. Pictures that look different hardly change. It uses the marks of up to 20 pictures.
* Pictures that the mod already knows stay as they are. To let it look at one again, paint a mark on it.
* **SMOKE** counts for this picture only.
* Marks and examples stay on your PC, in `%LOCALAPPDATA%\Neon Windows Styler\Movement`. When you remove a picture, its marks and what the mod learned from them go too.
* The button is there for your own pictures, not for the theme pictures or a picture with a movement made by hand.

### Make the movement of a picture by hand


You can also describe the movement yourself, in two files beside the picture with its name, such as `lake.map.png` and `lake.map.txt` for `lake.jpg`. The mod then uses them, never changes them, and hides them so that the folder shows only pictures. To see them, turn off **Hide protected operating system files** in the folder options of File Explorer. Its own files for your pictures are in `%LOCALAPPDATA%\Neon Windows Styler\Movement`, which the uninstaller removes. The files of the theme pictures are good examples: they are in the folder `Themes`.

* `lake.map.png` shows where things are. It can be up to 4096 pixels wide and has two halves, one above the other, each with the shape of the picture. In the upper half red is what shines, green is what is near (black is the sky), and blue is water. In the lower half red and green are the direction in which something flows: 128 stands still, more is right or down, less is left or up. Blue is mist or smoke.
* `lake.map.txt` says what moves, one thing on each line, such as `water= 1 0.9 0.3` or `move= snow 0 1 0 1 1 1 1 1 1`.
* Without the text file, a map has only the upper half. The movements in the row then use it to hide what is behind something near.

### Every setting: Wallpaper

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Mod wallpaper** | ON shows the chosen pictures. OFF shows your Windows background. A click on a picture or a movement on the page also turns it on. | ON or OFF | OFF |
| **Pictures** | Opens the page where you choose the picture of each screen. | SET UP | The theme's picture on every screen |

### Every setting: Movement

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Movement** | ON lets the pictures move. OFF shows them still. | ON or OFF | ON |
| **Strength %** | How strong the movement is. 0 shows none, 200 is twice as strong. | 0 to 200, step 10 | 100 |
| **Speed %** | How fast it moves. | 25 to 200, step 25 | 100 |

### Every setting: Pauses

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Pause in games** | Stops the movement on every screen while a game or a full-screen program runs. | ON or OFF | ON |
| **Pause when covered** | Stops the movement of a screen that a maximized window covers. Windows side by side do not count. | ON or OFF | ON |
| **Pause when idle** | Stops the movement while nobody uses the PC: after the time of **Start after (min)** on the **IDLE + INTRO** tab, or after 5 minutes with the idle screen off. It always stops while the PC is locked. | ON or OFF | ON |

## 10. DESKTOP

This tab sets the mouse pointers and the power buttons on your desktop.

![The DESKTOP tab: the mouse pointers at the left and the power buttons beside them](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-desktop.jpg)

**You need:** Nothing else. All changes on this tab show at once.

### Mouse pointers

* **Pointers** opens a page with a picture of the three sets: your own pointers, the theme pointers and the ones of Windows. One click chooses a set. The mod downloads its theme pointers by itself, which takes a moment the first time.
* With **Your own**, the mod changes only the blue and purple parts of a pointer. It is made for a blue and purple set such as **Boostd Neon**, which the install kit adds. With the **NEON** theme you see the set's own colors.

### Power buttons

Three round buttons on the desktop: **Recycle Bin**, **Shut down** and **Restart**, with a line that shows how long the PC has been running. Use it to shut down, restart or clean out deleted files without opening Start.

#### Set up the power buttons

The buttons appear as a small triangle: the bin on top, shut down at the lower left and restart at the lower right.

![Desktop with a large clock in the middle and the three round power buttons with the uptime line at the bottom right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/desktop.jpg)

1. Open the theme picker, click **SETTINGS**, then the **DESKTOP** tab.
2. Set **Power buttons** to **ON**.
3. Look at the bottom right corner of your main screen. Pick another **Corner** if you want them elsewhere.

#### Use the power buttons

* Point at a button to see its name. The bin also shows how many items are in it, or that it is empty.
* Click the bin to open the Recycle Bin. Right-click it to empty it. Windows asks you first.
* Save your work, then click shut down or restart. With **Click twice** on, the button changes color and shows **Click again**. Click it once more within 3 seconds.
* To cancel, wait 3 seconds or move the pointer away. A very fast double-click does not count as the second click.
* A restart sets the uptime back to zero. With the Windows fast startup option, a shut down may not.
* The buttons use the colors of your theme and the **Font** of the **THEME** tab.

To move them by hand:

1. Set **Drag to move** to **ON**.
2. Drag the buttons.
3. Set **Drag to move** to **OFF**.

The dragged place is kept until you change **Corner**, **X position** or **Y position**. If you set all three back to what they were when you dragged, the dragged place comes back.

### Every setting: Mouse pointers

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Mouse pointers** | Shows the pointers chosen below in place of the ones chosen in Windows; off brings those back. Your pointer files and your choice in Windows are not changed. | ON or OFF | ON |
| **Pointers** | **Your own** gives the blue and purple parts of your pointers the theme colors, animated ones too. **Theme pointers** are the mod's own set, always in the theme colors. **Windows pointers** are the white ones that come with Windows. | Your own, Theme pointers, Windows pointers | Your own |

### Every setting: Power buttons

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Power buttons** | The master switch for the power buttons. ON puts the three round buttons on the desktop. OFF removes them. | ON or OFF | ON |
| **Show uptime** | Shows a line under the buttons with the time since Windows started, such as Up 5h 33m, with days added after 24 hours. OFF leaves only the buttons. | ON or OFF | ON |
| **Click twice** | ON: shut down and restart need a second click on the same button within 3 seconds, so one stray click does nothing. OFF: one click shuts down or restarts at once. It does not change the Recycle Bin button. | ON or OFF | ON |
| **Confirm color** | The color of a button, and its label, while it waits for the second click, and of the message when an action fails. Click it to choose it on the color wheel, or type its code there. | Any color | `#ff5a6e` |
| **Size %** | Size of the buttons and their text. 100 is the normal size, lower is smaller, higher is bigger. | 50 to 300, step 10 | 100 |
| **Opacity %** | How solid the buttons and text are. 100 is fully solid. Lower numbers let the wallpaper show through. | 10 to 100, step 5 | 100 |

### Every setting: Power buttons place

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Corner** | Where the buttons sit on the main screen. Bottom right, Bottom left, Top right and Top left keep them in that corner of the area not covered by the taskbar. Custom places them by X position and Y position, counted from the left and top of the screen. | Bottom right, Bottom left, Top right, Top left, Custom | Bottom right |
| **X position** | Sideways place in pixels. With a corner, a higher number moves the buttons further from that side. With Custom it is their left edge, so higher moves them right. | 0 to 4000, step 8 | 24 |
| **Y position** | Up and down place in pixels. With a corner, a higher number moves the buttons further from the top or bottom. With Custom it is about where the shut down and restart row starts, with the bin above it, so higher moves them down. | 0 to 2000, step 8 | 24 |
| **Layer** | Desktop keeps the buttons on the desktop, behind your windows. On top keeps them above your windows, always in reach. | Desktop, On top | Desktop |
| **Drag to move** | ON lets you drag the buttons with the mouse. A faint dark box shows the area to drag, and the buttons do not click. Set it OFF when they are where you want them. | ON or OFF | OFF |

### If it does not work

* **The pointers keep their old color.** With **Your own**, only blue and purple parts are recolored: choose **Theme pointers** for a set that always has the theme colors. Windows can also reload the pointers, for example when you change their size: turn **Mouse pointers** off and on.
* **There are no buttons.** Check that **Power buttons** is **ON**. With **Layer** on **Desktop**, open windows cover them, so show the desktop.
* **The buttons are gone while a game or fullscreen program runs.** That is game mode. See the **GAME** tab.
* **They are in the wrong place.** Pick a **Corner**, then set **X position** and **Y position** to small numbers, such as 24 and 80. With a corner they are distances from its sides. This forgets the dragged place. If the saved place is on no screen, the buttons show in the middle of the main screen.
* **A click does nothing.** Set **Drag to move** to **OFF**. With **Click twice** on, shut down and restart need the second click.
* **A button shows that it failed or did not open.** Windows refused the action. Use the Start menu instead.

## 11. CLOCK

This tab sets up a large clock on your desktop, with the weekday, the date and the time. Part of it also sets the clock of the idle screen, the screen saver of this mod. The colors of both clocks come from your theme, see the **THEME** tab.

Which clock each group changes:

* **Desktop clock**: only the clock on the desktop.
* **Desktop and idle clock**: both clocks.
* **Desktop clock place**: only the clock on the desktop.

The idle screen's own clock sizes are under **Idle clock size** on the **IDLE + INTRO** tab.

All changes on this tab show at once. None of them needs **RESTART EXPLORER TO APPLY**. The cooler screen has its own clock settings, see the **LCD** tab.

![The CLOCK tab with the groups Desktop clock, Desktop and idle clock, and Desktop clock place](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-clock.jpg)

**You need:** **Clock, idle screen, popups** on the **THEME** tab set to **ON**. The idle screen's clock sizes are on the **IDLE + INTRO** tab.

### Set up the desktop clock

The desktop clock shows the weekday, the date and the time on your wallpaper.

![A desktop with the large neon clock above the taskbar](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/desktop.jpg)

1. Open the theme picker and click **SETTINGS**.
2. On the **THEME** tab, set **Clock, idle screen, popups** to **ON**.
3. On the **CLOCK** tab, set **Desktop clock** to **ON**.
4. Close the picker to see the clock. It starts near the middle of the main screen.

### Use the desktop clock

At the start the clock cannot be moved: **Drag to move** is **OFF** and **Back to start** is **ON**.

To move the clock:

1. On the **CLOCK** tab, set **Back to start** to **OFF**. If you moved the clock before, it jumps back to that place.
2. Set **Drag to move** to **ON**. A faint dark box shows the area to drag.
3. Close the picker, so it does not cover the clock.
4. If other windows cover the clock, press **Windows+D** to show the desktop.
5. Hold the left mouse button on the clock, drag it and let go. The new place is saved.

To keep the clock there:

1. Open the picker and go to the **CLOCK** tab.
2. Set **Drag to move** to **OFF**. The clock stays where it is, and clicks go through it.
3. Leave **Back to start** at **OFF**. Setting it to **ON** would send the clock to its starting place.

To put the clock back to its starting place:

1. On the **CLOCK** tab, set **Back to start** to **ON**. The clock goes to the starting place at once, also while **Drag to move** is **OFF**.
2. Leave it **ON** to keep the clock there.

**Back to start** does not erase the place you dragged the clock to. If you set it to **OFF** again, the clock returns to that place. To replace the saved place, drag the clock somewhere else.

The place is remembered as a distance from the middle of the screen chosen with **Monitor**. If you choose another screen, the clock takes the same place on that screen.

### Pick a clock style

The desktop clock and the idle screen's clock share one style, in your theme's colors.

![The eight clock styles besides Neon: Analog, Rings, Stacked, Neon tube, Digital, Flip cards, One line and Words](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/clock-styles.jpg)

1. On the **CLOCK** tab, find **Clock style** under **Desktop and idle clock**.
2. Click it. A page shows a picture of each style, drawn with your theme, your clock options and the time now. Click the one you want. **BACK** keeps the old one.

| Style | What it looks like | Its seconds |
|---|---|---|
| **Neon** | The weekday above the date and a large time. | A bar under the time. |
| **Analog** | A round clock with hands and the date inside. | A thin hand. |
| **Rings** | Three rings for hours, minutes and seconds around the time. | The outer ring. |
| **Stacked** | Large hours above large minutes, with the date at the right. | The upright line. |
| **Neon tube** | Hollow numbers, like a neon sign. | A line under the time. |
| **Digital** | Numbers made of glowing bars. | A line under the time. |
| **Flip cards** | Each number on its own card. A card whose number changes flips over. | A line under the cards. |
| **One line** | The time with the weekday and date next to it. | The upright line. |
| **Words** | The time in English words, such as TWENTY-FOUR PAST TEN. | A line under the words. |

The settings on this tab are described for **Neon**. The other styles use them like this:

* **Time size %** and **Overall size %** both size the whole clock.
* **Weekday size** and **Date size** size the weekday and the date compared with the rest of the clock.
* **Analog** and **Rings** make the weekday and date smaller when they do not fit inside, and do not use **Space below weekday**.
* **Analog**, **Rings**, **Stacked**, **Digital** and **Words** shorten the weekday, such as SAT.
* **Neon tube** draws the weekday in the second theme color, or faded with **Gradient**.
* **Analog** and **Words** do not change with **24-hour clock**.
* **Seconds bar** turns the seconds of every style on or off.

### Every setting: Desktop clock

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Desktop clock** | Puts the clock on your desktop or takes it away. It needs **Clock, idle screen, popups** on the **THEME** tab, and it does not change the idle screen. | ON or OFF | ON |
| **Overall size %** | Makes the desktop clock's date, time and seconds bar bigger or smaller together. The weekday does not change; it has **Weekday size**. | 50 to 300, step 10 | 150 |
| **Time size %** | Sizes only the desktop clock's time, AM or PM, seconds bar and the small slanted marks. It is applied on top of **Overall size %**. | 30 to 200, step 5 | 75 |
| **Weekday size** | Bigger or smaller weekday name on the desktop clock. **Overall size %** does not change it. | 40 to 200, step 5 | 100 |
| **Weekday color** | **Text color** draws the desktop clock's weekday in the theme's text color. **Gradient** fades it from a light shade of the first theme color to a light shade of the second. | Text color, Gradient | Text color |
| **Space below weekday** | The gap between the weekday and what is under it, on the desktop clock. 0 is the tightest and a higher number moves them apart. | 0 to 100, step 5 | 30 |
| **Date size** | Bigger or smaller date on the desktop clock. | 14 to 70, step 2 | 34 |
| **Glow %** | Strength of the colored light around the desktop clock's text, in the first theme color. 0 is no glow; 100 is the strongest. | 0 to 100, step 10 | 90 |
| **Shadow %** | A dark shadow and thin dark edge around the desktop clock, so it can be read on a bright wallpaper. 0 is none and 100 is the darkest. | 0 to 100, step 10 | 80 |

### Every setting: Desktop and idle clock

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Clock style** | The look of the desktop clock and the idle screen's clock. See "Pick a clock style" above. | Neon, Analog, Rings, Stacked, Neon tube, Digital, Flip cards, One line, Words | Neon |
| **24-hour clock** | **ON** shows 14:00. **OFF** shows 2:00 with PM. Changes the desktop clock and the idle screen's clock. | ON or OFF | OFF |
| **Seconds bar** | A bar under the time that fills up once a minute, on the desktop clock and the idle screen's clock. **OFF** removes the moving bar and its dot; the thin line and slanted marks stay. | ON or OFF | ON |
| **Show weekday** | Shows or hides the weekday name, on the desktop clock and the idle screen's clock. | ON or OFF | ON |
| **Weekday font** | The font of the weekday on both clocks. Click the value and choose from the list of installed fonts. The pictures in this guide show the font Anurati, which is not part of the kit. | The name of an installed font | `Bahnschrift` |
| **Letter spacing** | Room between the letters of the weekday, on both clocks. 0 is normal spacing and a higher number spreads the letters out. | 0 to 100, step 5 | 40 |
| **Show date** | Shows or hides the date, on the desktop clock and the idle screen's clock. | ON or OFF | ON |
| **Date style** | How both clocks write the date, shown in the picker with today's date. The choices are short month and day (DEC 25), full month, day and year (DECEMBER 25, 2026), or numbers as month/day/year (12/25/2026). | like DEC 25, like DECEMBER 25, 2026, like 12/25/2026 | like DECEMBER 25, 2026 |

### Every setting: Desktop clock place

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Monitor** | The screen the desktop clock is placed on. 0 is the main screen and 1 to 4 are the display numbers Windows uses; a screen that is not connected means the main screen. | 0 to 4 | 0 |
| **Layer** | **Desktop** keeps the clock on the desktop, behind your program windows. **On top** keeps it above your windows. | Desktop, On top | Desktop |
| **Drag to move** | ON lets you drag the clock with the mouse, if **Back to start** is OFF. A faint dark box shows the area to drag. OFF keeps it in place, and mouse clicks go through it. | ON or OFF | OFF |
| **Back to start** | **ON** holds the desktop clock at its starting place and it cannot be dragged. **OFF** returns it to the place you last dragged it to, which is remembered. | ON or OFF | ON |

### If it does not work

* **There is no clock on the desktop.** Set **Clock, idle screen, popups** on the **THEME** tab and **Desktop clock** on the **CLOCK** tab to **ON**.
* **The clock cannot be dragged.** Set **Drag to move** to **ON** and **Back to start** to **OFF**.
* **The clock is hidden behind windows.** Press **Windows+D**, or set **Layer** to **On top**.
* **The clock is on the wrong screen.** Change **Monitor**. If it is still not where you expect, set **Back to start** to **ON**.
* **The clock is gone while you play a game.** Game mode hides it, see the **GAME** tab.
* **The weekday is in a different font than you typed.** Check that the font is installed in Windows and that its name is spelled right.

## 12. IDLE + INTRO

This tab has two separate features. The **idle screen** is a large clock that covers one screen when you leave the PC alone. The **boot intro** is a neon title that greets you when you sign in. You can use either one without the other. The tab also sets the size of the idle screen's clock.

![The IDLE + INTRO tab: idle screen, background, idle clock size and boot intro settings, with PLAY INTRO at the bottom](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-idle.jpg)

**You need:** for the idle screen, **Clock, idle screen, popups** ON on the **THEME** tab. For the boot intro, nothing else.

All changes on this tab apply at once. None of them needs **RESTART EXPLORER TO APPLY**.

### Idle screen

The idle screen shows the time over a dark, softly glowing background in the theme colors. The clock drifts slowly, so nothing stays lit in the same place.

![The idle screen: the day, the date and the time in glowing letters on a dark background](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/idle-screen.jpg)

#### Set it up

1. Open the theme picker.
2. On the **THEME** tab, set **Clock, idle screen, popups** to **ON**.
3. On the **IDLE + INTRO** tab, set **Idle screen** to **ON**.
4. Set **Start after (min)** to the number of minutes you want.

#### Use it

* It appears by itself. Move the mouse, click or press a key to leave it.
* To preview it, change one of its settings on this tab while **Idle screen** is **ON**. It shows for about 5 seconds. On the main screen it covers the picker, so wait before you click again. Turning **Ignition startup** on previews the ignition instead.
* The clock's sizes are under **Idle clock size** on this tab. The clock style, weekday, date, 24-hour and seconds bar settings on the **CLOCK** tab also apply to this clock.

#### Every setting: Idle screen

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Idle screen** | Turns the idle screen on or off: a full screen clock that appears when you leave the PC alone. It needs **Clock, idle screen, popups** on the **THEME** tab. | ON or OFF | ON |
| **Start after (min)** | How many minutes without keyboard or mouse input before the idle screen appears. A low number brings it up after a short pause, a high number only after a long one. | 1 to 120 | 2 |
| **Screen on (min)** | How many minutes the mod stops Windows from turning the screen off, counted from when the idle screen appears. 0 leaves that to Windows; a higher number keeps the clock visible longer. | 0 to 240, step 5 | 0 |
| **Not in video/games** | ON keeps the idle screen away while a video plays, a program keeps the screen awake, or a full screen program or game is running. OFF lets it cover them; it still never starts while the PC is locked or the screen is off. | ON or OFF | ON |
| **Ignition startup** | ON makes the idle screen's clock light up like a car dashboard for a few seconds when you sign in. It needs **Idle screen** ON and **Boot intro** OFF, and **Not in video/games** can hold it back. | ON or OFF | ON |
| **Monitor** | Which screen shows the idle screen; only that one is covered. 0 is the main screen, another number is the Windows display with that number, and a number that is not connected uses the main screen. | 0 to 4 | 0 |

#### Every setting: Background

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Darkness %** | How solid the whole idle screen is, clock included. 100 hides the desktop completely; lower lets the desktop show through and makes the clock fainter. | 20 to 100, step 5 | 100 |
| **Glow %** | Strength of the colored light in the background that slowly brightens and fades. 0 removes it, 100 is normal, higher is brighter. The glow right around the clock is not changed. | 0 to 200, step 10 | 100 |
| **Pulse seconds** | How long one brighten and fade of the glow takes. A low number pulses fast, a high number slowly. | 2 to 60 | 9 |

### Set up the idle screen's clock

The idle screen shows its own copy of the clock, with its own sizes.

1. Turn **Idle screen** on.
2. On the **IDLE + INTRO** tab, change the settings under **Idle clock size**. While **Idle screen** is **ON**, a change of size shows the idle screen for about 5 seconds as a preview.
3. Change what the clock shows on the **CLOCK** tab, under **Desktop and idle clock**. These changes are seen the next time the idle screen appears.

The idle screen's clock does not use **Weekday color**, **Space below weekday**, **Date size**, **Glow %** or **Shadow %** of the desktop clock. Its weekday is always in the text color. It works even if **Desktop clock** is **OFF**.

#### Every setting: Idle clock size

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Overall size %** | Makes the idle screen's date, time and seconds bar bigger or smaller together. It does not change the desktop clock or the weekday. | 50 to 300, step 10 | 190 |
| **Time size %** | Sizes only the idle screen's time, AM or PM, seconds bar and slanted marks, on top of **Overall size %**. | 30 to 200, step 5 | 100 |
| **Weekday size** | Bigger or smaller weekday name on the idle screen's clock only. | 40 to 200, step 5 | 110 |

### Boot intro

The boot intro fills one screen with your title and a smaller line under it, then fades away.

![Boot intro in the Scanline style: a large title and a small line over a dark grid](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/intro.jpg)

#### Set it up

1. Open the theme picker and go to the **IDLE + INTRO** tab.
2. Set **Boot intro** to **ON**.
3. Change **Title** and **Subtitle** as you like. Click **Style** and pick one of the pictures.
4. Click **PLAY INTRO** at the bottom of the tab to see the result.

#### Use it

* It plays once each time you sign in, and after each unlock while **After unlock** is **ON**.
* A key or a click skips it. Moving the mouse does not.
* It does not play at sign-in over a full screen game or a presentation, or if the mod starts more than 5 minutes after you signed in.
* **PLAY INTRO** shows it at any time, also while **Boot intro** is **OFF**.

#### Every setting: Boot intro

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Boot intro** | ON shows a full screen neon title in the theme colors once when you sign in. It replaces **Ignition startup** and does not need the idle screen. | ON or OFF | OFF |
| **After unlock** | ON also plays the intro each time you unlock the PC, except over a full screen game or a presentation. It does nothing while **Boot intro** is OFF. | ON or OFF | ON |
| **Title** | The large word in the middle of the intro. Click the value, type, and press **Enter**. Empty shows no title. | Any text | `NEON` |
| **Subtitle** | The small line under the title. Click the value, type, and press **Enter**. Empty shows no line. | Any text | `SYSTEMS ONLINE` |
| **Style** | The animation behind the words. Ignition: a two-color line opens across under the title. Scanline: a beam moves down the screen and leaves a grid. Pulse: rings spread from the middle. | Ignition, Scanline, Pulse | Ignition |
| **Seconds** | How long the intro stays before it fades out. A low number is a quick flash, a high number holds the title longer. | 2 to 20 | 5 |
| **Sound** | ON plays a sound when the intro starts; the sound stops when the intro ends or is skipped. Windows may play its own sign-in sound as well. | ON or OFF | OFF |
| **Sound file** | The .wav file that plays with the intro, for use with **Sound** ON. Click it to open the sounds; a click on one chooses it and plays it. **ADD A SOUND FILE** copies a file of yours into the folder `Music\Neon Windows Styler`. The page shows every .wav file in that folder. The X at the row's right goes back to the Windows sign-in sound. **Not found** means that the file was moved or deleted, and then nothing plays. | A .wav file | Windows sign-in sound |
| **Monitor** | Which screen shows the intro. 0 is the main screen, another number is the Windows display with that number, and a number that is not connected uses the main screen. | 0 to 4 | 0 |

The mod brings eight sounds: Neon Arcade, Drop, Glass, Ignition, Pulse, Rise, Scan and Welcome. It makes them when you first open the page of sounds. A sound that you delete from the folder stays away. Delete the whole folder to get all eight back.

### If it does not work

* **The idle screen never appears.** Check that **Clock, idle screen, popups** on the **THEME** tab and **Idle screen** are both **ON**.
* **The idle screen stays away although the PC is idle.** With **Not in video/games** ON, a video, a full screen program or a program that keeps the screen awake holds it back. Close it, or turn the switch off.
* **The screen turns off or locks before the idle screen appears.** Set **Start after (min)** lower than the Windows screen-off and lock times.
* **The idle screen appears, then the screen soon turns off.** Raise **Screen on (min)**.
* **No ignition startup when you sign in.** Turn **Boot intro** off, and check that **Idle screen** and **Ignition startup** are **ON**.
* **The boot intro does not appear right after you turn it on.** This is normal. Click **PLAY INTRO**, or sign out and back in.
* **The boot intro makes no sound.** Set **Sound** to **ON**. Check the path in **Sound file**, or clear it to use the Windows sign-in sound. If Windows has no sign-in sound set, an empty path is silent.
* **It shows on the wrong screen.** Change **Monitor** in the group of that feature, and try the next number.

## 13. POPUPS

This tab sets the small things that pop up: the volume popup, sound device switching, the lock key popup and the download cards. What moves with your music is on the **MUSIC** tab. Every change on this tab shows at once; you do not need to restart Explorer.

![The POPUPS tab: the volume popup at the left, sound devices and the lock key popup in the middle, downloads at the right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-popups.jpg)

**You need:** for the volume popup, sound device switching and the lock key popup, **Clock, idle screen, popups** set to **ON** on the **THEME** tab. The download watcher needs nothing else.

### Volume popup

A neon popup that shows the volume level or that the sound is muted, in your theme colors.

![The volume popup with a speaker sign, a bar and the number 42](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/volume-popup.jpg)

#### Set it up

1. Open the picker, click **SETTINGS**, then the **THEME** tab. Set **Clock, idle screen, popups** to **ON**.
2. Open the **POPUPS** tab. Set **Volume popup** to **ON**.
3. Press a volume key. The popup appears.

#### Use it

* Press the volume up, volume down or mute key. Volume up also turns mute off.
* Change the volume any other way, for example with a slider. The popup shows that too.
* Change **Volume key step %**, **Time on screen (ms)**, **Size %**, **Position**, **Distance from edge** or **Monitor** while **Volume popup** is **ON**. A preview appears.

#### Every setting: Volume popup

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Volume popup** | ON shows the neon volume popup when the volume or mute changes, from the keys or any other way. OFF leaves only the Windows popup; the lock key popup and sound device switching still work. | ON or OFF | ON |
| **Replace Windows popup** | ON hides the Windows volume popup and lets the mod handle the volume up, down and mute keys. OFF leaves the keys to Windows, so both popups show. It only works while **Volume popup** is ON. | ON or OFF | ON |
| **Volume key step %** | How far one press of a volume key moves the volume: low numbers give fine steps, high numbers big jumps. It only works while **Volume popup** and **Replace Windows popup** are both ON. | 1 to 20 | 2 |
| **Time on screen (ms)** | How long the popup stays before it fades, in thousandths of a second: 1000 is one second. It also sets the time of the lock key and sound device popups. | 300 to 5000, step 100 | 1300 |
| **Size %** | Higher makes the popup bigger, lower smaller. It also sizes the other small popups, such as lock keys and sound device. | 40 to 200, step 5 | 75 |
| **Position** | **Bottom** shows the popup in the middle, at the bottom of the screen, clear of the taskbar. **Top** shows it in the middle, at the top of the screen. The other small popups follow it. | Bottom, Top | Bottom |
| **Distance from edge** | The space between the popup and the edge of the free screen area (the taskbar not counted) chosen in **Position**. 0 is right at the edge, higher moves it toward the middle of the screen. | 0 to 300, step 4 | 24 |
| **Monitor** | Which screen shows the popup. 0 is the main screen, other numbers are the numbers Windows gives your screens. A screen that is not connected means the main screen. | 0 to 4 | 0 |

### Sound device switching

One shortcut makes the next sound device the one Windows uses, and a popup names it.

![Popup with a headset sign and the name of the sound device now in use](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/sound-popup.jpg)

#### Set it up

1. Open the picker, click **SETTINGS**, then the **THEME** tab. Set **Clock, idle screen, popups** to **ON**. **Volume popup** can be on or off.
2. Open the **POPUPS** tab. Click **Sound devices**, then **All devices**, then **BACK**. Then press **Ctrl+Alt+S** a few times. The popup shows the name of each device.
3. To use only some devices, click **Sound devices** and turn **ON** the ones you want.
4. **Switch keys** starts as `S`, which means **Ctrl+Alt+S**. To change it, click it, delete the old text, type the new keys and press **Enter**.

#### Use it

* Press **Ctrl+Alt+S**, or your own keys. Each press takes the next device in the list.
* That device becomes the Windows default for sound and for calls. A program set to its own device may not follow.

#### Every setting: Switch sound device

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Sound devices** | The sound devices the shortcut goes through, in the order you turned them on. Click it and turn devices on or off in the list. The names are those of the sound hardware, as the popup shows them. A device that is on but not connected stays in the list and is skipped. **All devices** means every connected output device. | Any of your devices | All devices |
| **Switch keys** | The shortcut that switches to the next device. One letter or digit means Ctrl+Alt and that key; you can also type keys such as Ctrl+F9. Empty turns switching off. | A letter such as `S`, or keys | `S` |

### Lock key popup

A short popup when Caps Lock, Num Lock or Scroll Lock changes.

![The lock key popup with a lock sign, the words CAPS LOCK and ON](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/capslock-popup.jpg)

#### Set it up

1. On the **THEME** tab, set **Clock, idle screen, popups** to **ON**.
2. Set **Lock key popup** to **ON**.
3. Press **Caps Lock** to see the popup.

The popup uses the size, screen position and time of the volume popup above.

#### Every setting: Lock key popup

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Lock key popup** | Shows a short popup when Caps Lock, Num Lock or Scroll Lock changes. Needs **Clock, idle screen, popups** on. | ON or OFF | ON |

### Download watcher

Small cards above the taskbar clock show your downloads, and you are told when one finishes. With the taskbar on an edge other than the bottom, the cards stand at the bottom right of the main screen.

![Two browser download cards above the taskbar clock, each with file name, size so far and speed](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/dl-cards.jpg)

#### Set it up

1. Set **Download watcher** to **ON**.
2. Set **Notify when done** to **ON** if you also want a Windows notification.
3. Start a download to see a card.

#### Use it

* A browser card shows the size so far and the speed. A Steam card shows the size of the whole download. No card shows a percent. Epic Games shows only a notice when done.
* Browser downloads are seen only in your **Downloads** folder. A new file that something else puts there is reported too.
* At most three cards show. The last one says how many more there are.
* Click the minus on a card to shrink the cards to a small pill. Click the pill to bring them back.
* Click a card to open the Steam downloads page or your **Downloads** folder. Click a **DONE** card or the notification of a browser download to see the file in its folder.
* The cards are on the main screen. They hide during fullscreen games, videos and presentations.

![The download cards shrunk to a small pill above the clock that shows the downloaded size](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/dl-pill.jpg)

![A download card marked DONE behind a Windows notification that names the file](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/dl-done.jpg)

#### Every setting: Downloads

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Download watcher** | Shows a card for Steam and browser downloads, and tells you when Steam, Epic Games or a browser download finishes. Off, there are no cards and no notices. | ON or OFF | ON |
| **Notify when done** | On, a Windows notification names each finished download. Off, only the short **DONE** card shows. Needs **Download watcher** on. | ON or OFF | ON |

### If it does not work

* **No volume popup.** Check that **Clock, idle screen, popups** on the **THEME** tab and **Volume popup** are **ON**.
* **The Windows popup still shows.** Set **Replace Windows popup** to **ON**.
* **A volume key does not move by your step while an administrator window is in front.** Windows does not pass those key presses to the mod. Click another window first.
* **The shortcut does nothing.** Check **Clock, idle screen, popups** and **Switch keys**. If the row shows **TAKEN**, another program uses those keys: type other keys. The **HEALTH** page shows the same as **TAKEN BY ANOTHER APP**.
* **New keys are not accepted.** Use **Ctrl**, **Alt**, **Shift** or **Win** with a letter, a digit or F1 to F24, joined by `+`. A text that cannot be read keeps the old keys.
* **The popup says Not found. Check the settings.** No connected device matches **Sound devices**. Check the spelling, or empty the box.
* **A device is skipped.** It is not connected, or its name is not in **Sound devices**.
* **The popup says Windows couldn't switch.** Windows refused the change. Choose the device in the Windows sound settings.
* **No download card shows.** Save the file to your **Downloads** folder, and leave fullscreen.
* **No notification shows.** Set **Notify when done** to **ON**, and check that Windows notifications are not turned off.
* **No lock key popup.** **Lock key popup** on this tab and **Clock, idle screen, popups** on the **THEME** tab must be **ON**.

## 14. MUSIC

This tab is about what you see while music plays. It has a card that shows the song, and a visualizer that moves with the sound. You can use either one without the other. Every change on this tab shows at once.

![The MUSIC tab: the now-playing card at the left, the visualizer in the middle and the places of both at the right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-music.jpg)

**You need:** Nothing else. For the song on a cooler screen you also need SignalRGB, **Follow the theme** on the **RGB** tab and **Neon face on the screen** on the **LCD** tab.

### Now-playing card

A small glass card on the desktop with the song, the artist and the cover. It works with every program that shows its song in the Windows volume and media panel, such as Spotify and most web browsers.

![The now-playing card: cover, song, artist, a progress bar and three buttons](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/now-playing.jpg)

#### Set it up

1. Open the picker, click **SETTINGS**, then the **MUSIC** tab.
2. Set **Now-playing card** to **ON**.
3. Play a song. The card appears at the bottom left of your main screen.

#### Use it

* The round button pauses and plays. The buttons beside it go to the previous and the next song. A dim button means that the player does not allow it right now.
* The card fades out when nothing plays. With **Keep while paused** on, it stays while a song is paused.
* When several programs play, it shows the one that Windows shows in its own media panel.
* A song without a cover shows a note instead. A player that does not tell the time shows no bar.
* A long title ends in three dots.

To move it:

1. Set **Drag to move** to **ON** and **Back to start** to **OFF**.
2. Play a song, so that the card shows.
3. Drag it with the left mouse button, anywhere but on its three buttons. It remembers the spot.
4. Set **Drag to move** to **OFF**. The three buttons still work.

**The song on a cooler screen:** set **Song on the cooler** to **ON**. While a song plays, the neon face shows its title and artist in place of your own text under the picture. Your text comes back when the music stops. The cover does not show there.

To turn the card off, set **Now-playing card** to **OFF**. **Now-playing card** on the **GAME** tab hides it in games.

#### Every setting: Now-playing card

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Now-playing card** | ON shows the card while a song plays. OFF removes it. | ON or OFF | OFF |
| **Show the cover** | ON shows the picture of the song or album. OFF leaves it out, and the card gets narrower. | ON or OFF | ON |
| **Progress bar** | ON shows a bar with the time played and the length. OFF leaves it out. | ON or OFF | ON |
| **Buttons** | ON shows the buttons for the previous song, play or pause, and the next song. OFF leaves them out. | ON or OFF | ON |
| **Keep while paused** | ON keeps the card on the screen while a song is paused. OFF hides it until the song goes on. | ON or OFF | ON |
| **Size %** | Higher makes the whole card bigger, lower smaller. | 50 to 300, step 10 | 100 |
| **Opacity %** | 100 is solid. Lower lets more of what is behind show through. | 10 to 100, step 5 | 100 |
| **Song on the cooler** | ON shows the song on the neon face of a cooler screen while it plays, in place of your own text under the picture. OFF leaves your text there. **Now-playing card** must be ON for this. | ON or OFF | OFF |

#### Every setting: Card place

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Monitor** | Which screen it starts on. 0 is the main screen, other numbers are the numbers Windows gives your screens. A screen that is not connected means the main screen. | 0 to 4 | 0 |
| **Layer** | **Desktop** draws it on the desktop, behind your windows. **On top** draws it in front of all windows. | Desktop, On top | Desktop |
| **Drag to move** | ON lets you drag the card by any place but its three buttons, if **Back to start** is OFF. OFF keeps it in place. The buttons work either way. | ON or OFF | OFF |
| **Back to start** | ON puts it at the bottom left of the screen, and it cannot be dragged. OFF returns it to the spot you last dragged it to, if there is one. | ON or OFF | OFF |

### Desktop visualizer

Moving shapes on the desktop that follow everything your PC plays, in your theme colors. There are eight styles.

![The eight visualizer styles: Bars, Mirror, Wave, LED blocks, Skyline, Dots, Reflection and Ring](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/visualizer-styles.jpg)

#### Set it up

1. Open the picker, click **SETTINGS**, then the **MUSIC** tab.
2. Set **Visualizer** to **ON**.
3. The visualizer appears under the desktop clock. Without the desktop clock it appears near the middle of the screen. Play any sound to see it move.
4. Click **Style** and pick one of the pictures.

#### Use it

The styles:

* **Bars**: upright bars, low tones on the left and high tones on the right.
* **Mirror**: bars that grow up and down from a middle line, with low tones in the middle.
* **Wave**: a glowing wave that grows with the sound, with fainter waves behind it.
* **LED blocks**: columns of small lights, like the meter on a stereo.
* **Skyline**: one filled shape with a bright top edge.
* **Dots**: floating dots that leave a short trail.
* **Ring**: bars around a circle, made to go around the clock. Low tones are at the bottom.
* **Reflection**: bars standing over their own image in moving water.

How it behaves:

* It listens to the default output device of Windows. It follows when you switch devices.
* In silence it rests on the desktop. **Wave** and **Reflection** keep moving. Only game mode takes it away.
* A full screen program on the same screen stops the drawing, unless **Layer** is **On top**. **Audio visualizer** on the **GAME** tab hides it in games.

To move it:

1. Set **Drag to move** to **ON** and **Back to start** to **OFF**. A faint dark box shows the area to drag.
2. Drag it with the left mouse button. It remembers the spot.
3. Set **Drag to move** to **OFF**.

While **Drag to move** is **ON**, that area takes the mouse clicks meant for desktop icons under it.

To turn it off, set **Visualizer** to **OFF** on the **MUSIC** tab.

#### Every setting: Desktop visualizer

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Visualizer** | ON draws the sound of your PC as moving shapes on the desktop. OFF removes them. | ON or OFF | OFF |
| **Style** | The shape drawn. **Bars**: upright bars. **Mirror**: bars growing up and down from a middle line. **Wave**: glowing waves. **LED blocks**: stacked lights like a stereo meter. **Skyline**: one filled shape with a bright edge. **Dots**: floating dots with trails. **Ring**: bars in a circle. **Reflection**: bars mirrored in moving water. | Bars, Mirror, Wave, LED blocks, Skyline, Dots, Ring, Reflection | Bars |
| **Bars** | How finely the sound is split, from low to high tones. Fewer gives broader bars, dots or a smoother line; more shows finer detail. | 16 to 64, step 4 | 48 |
| **Width** | Width in pixels at 100% screen scaling; it grows with the scaling. Higher makes the drawing wider. For **Ring** it is the size of the whole circle, never more than the screen allows: make it large enough to go around your clock, for example 1360. | 200 to 2000, step 40 | 720 |
| **Height** | Height in pixels at 100% screen scaling; it grows with the scaling. Higher makes the drawing taller. **Ring** does not use it. | 60 to 600, step 20 | 160 |
| **Sensitivity %** | Higher makes the shapes reach higher, lower keeps them small. The visualizer already adjusts itself to how loud the sound is, and very high values flatten the peaks at the top. | 10 to 300, step 10 | 100 |
| **Glow %** | The soft light around the shapes. 0 is no glow, higher is brighter. | 0 to 200, step 10 | 100 |
| **Opacity %** | 100 is solid. Lower lets more of what is behind show through. | 10 to 100, step 5 | 100 |
| **Peak marks** | ON keeps a small mark at the highest point for a moment, then lets it fall. On **Skyline** it is a thin line above the shape. The **Wave** style has no marks. | ON or OFF | ON |

#### Every setting: Visualizer place

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Monitor** | Which screen it starts on. 0 is the main screen, other numbers are the numbers Windows gives your screens. A screen that is not connected means the main screen. | 0 to 4 | 0 |
| **Layer** | **Desktop** draws it on the desktop, behind your windows. **On top** draws it in front of all windows. | Desktop, On top | Desktop |
| **Drag to move** | ON lets you drag it, if **Back to start** is OFF. A faint dark box shows the area to drag, and that area takes the clicks meant for desktop icons under it. OFF keeps it in place, and mouse clicks go through it. | ON or OFF | OFF |
| **Back to start** | ON puts it under the desktop clock, or around the clock for **Ring**, and it cannot be dragged. OFF returns it to the spot you last dragged it to, if there is one. | ON or OFF | OFF |

### If it does not work

* **The card does not show.** Check that **Now-playing card** is **ON** and that a song plays. Open the Windows volume and media panel: if the song is not there either, its program does not tell Windows about it.
* **The card shows a video or another program.** It shows what Windows takes for the current player. Pause the other one.
* **The card cannot be dragged.** Set **Drag to move** to **ON** and **Back to start** to **OFF**.
* **The song does not show on the cooler.** Check **Follow the theme**, **Neon face on the screen** and **Song on the cooler**. After an update of the mod, close SignalRGB and open it once.
* **The visualizer does not show.** Check that **Visualizer** is **ON**.
* **The visualizer does not move.** Check that sound plays on the default output device. A program that takes the device for itself blocks the visualizer.
* **The visualizer cannot be dragged.** Set **Drag to move** to **ON** and **Back to start** to **OFF**.
* **Desktop icons under the visualizer do not react.** Set its **Drag to move** to **OFF**.

## 15. WINDOWS

This tab has three tools for your windows. **Snap zones** divide a screen into zones that you drop windows into. **Drag from anywhere** moves a window without aiming at its title bar. **Window borders** put a neon edge around your windows, so you see which one is in use.

![The WINDOWS tab with its three groups: Snap zones, Drag from anywhere and Window borders](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-windows.jpg)

**You need:** Nothing else. The separate AltDrag mod must be off for **Drag from anywhere**. All changes on this tab show at once; no restart is needed.

### Snap zones

A zone is a marked part of the screen. Drop a window into it and the window takes exactly that size and place.

![A window is dragged with Shift held: three glowing zones, the one under the mouse is lit](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/drag-zones.jpg)

#### Set it up

1. Open the theme picker, click **SETTINGS**, then the **WINDOWS** tab.
2. Set **Snap zones** to **ON**.
3. Click **SET UP** beside **Zones of each screen**. The **SNAP ZONES** page opens. You can also open it in the first-start setup: page 3, button **SET UP ZONES**.
4. At the top, click the screen you want to set up. There is one button for each connected screen, from left to right as the screens stand. Each shows its size, and the main screen says **MAIN**.
5. Click one of the eight small pictures for a ready layout: one zone; 2, 3 or 4 equal zones; a wide middle; a wide left; a wide right; or two narrow zones and one wide zone at the right.
6. Below the pictures you see the zones of that screen, with their size in percent and in pixels. Change them if you like:
   * Drag a line to make a zone wider or narrower. The line catches at even parts.
   * Click a zone to split it in two.
   * Drag a line onto the next line to remove a zone.
7. Click **BACK** or press **Esc** to go back.

![The SNAP ZONES page: three screens, eight ready layouts, and three zones with their size](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/snap-zones.jpg)

Every change counts at once. While you work, the real zones glow on the chosen screen, behind the picker. A screen can have up to 12 zones, and three screens can have zones of their own.

#### Use it

1. Start to drag a window by its title bar.
2. Hold **Shift**. The zones of the screen under the mouse appear, and the one under the mouse is lit.
3. Move the mouse into a zone and let go of the mouse button while you still hold **Shift**.
4. To cover two neighbouring zones, drop on the line between them. Both light up.

* **Shift let go first:** the zones disappear, and the window stays where you drop it, without snapping. Press **Shift** again during the drag to bring them back.
* **Esc:** nothing snaps. While you drag by the title bar, Windows itself also cancels the move.
* A maximized window that you drop into a zone leaves the maximized state and takes the zone's size.
* Only windows that you can resize snap.
* Windows of programs that run as administrator do not snap, with a few exceptions. See **Programs that run as administrator** in the Troubleshooting chapter.

#### Every setting: Snap zones

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Snap zones** | Turns snap zones on or off. When on, hold **Shift** while you drag a window and glowing zones appear to drop it into. | ON or OFF | ON |
| **Zones of each screen** | Opens the **SNAP ZONES** page, where you choose the zones of each screen. | SET UP | Three equal zones on the main screen |

#### Exact numbers in Windhawk

You do not need this part if the **SNAP ZONES** page does what you want. To type exact numbers, open the mod's **Settings** tab in Windhawk (see **The setting that is only in Windhawk**). Find **Neon snap zones**, then **Zones**. It has three entries, each with a **Monitor** and a **Columns** box. Click **Save settings** after a change.

**Columns** holds one number for each zone, from left to right. Each number is the width of that zone compared to the others. The zones stand side by side, and each is as high as the screen without the taskbar.

| You type | You get, from left to right |
|---|---|
| `1` | One zone: the whole screen without the taskbar. |
| `1, 1` | Two halves. |
| `1, 1, 1` | Three equal thirds. |
| `1, 2, 1` | A quarter, a wide middle half, a quarter. |
| `2, 1` | A wide left part (two thirds) and a narrow right part (one third). |
| `1, 3` | A quarter on the left, three quarters on the right. |
| `3, 4, 3` | 30%, 40% and 30%. |
| `1, 1, 1, 1` | Four equal quarters. |

* Only the proportion counts: `25, 50, 25` is the same as `1, 2, 1`.
* Separate the numbers with commas. Write decimals with a point, such as `1.5, 1`.
* Zero is ignored. A screen can have up to 12 zones.
* The first entry starts as monitor `0` with `1, 1, 1`. The other two start empty.
* An empty **Columns** box ends the list, so the entries after it are not used.

**Monitor** says which screen the entry is for:

* `0` is always the main screen.
* `1` to `4` is the number Windows gives a screen internally. It can differ from the number in the Windows display settings. To find which is which, give an entry a number and the columns `1, 1`, then drag a window with **Shift** on each screen and see which one splits in two.
* If two entries name the same screen, the first one wins.
* A screen that no entry names has one zone, the whole screen.

### Drag from anywhere

Hold a key and drag a window from a point inside it, not only from the title bar.

#### Set it up

1. In Windhawk, turn off the separate AltDrag mod if you have it. This feature takes over a few seconds later.
2. On the **WINDOWS** tab, set **Drag from anywhere** to **ON**.
3. Choose the **Key to hold**.
4. If a program needs that key with the mouse, add it to **Programs left alone**.

#### Use it

1. Hold the key, press the left mouse button inside a window, and move the mouse.
2. Let go of the mouse button to drop the window.

* With a left-handed mouse setup, use your main button.
* A click with the key, without moving, still reaches the program.
* While this is on, you cannot select text by holding the key and dragging at once. Hold the mouse still for one second first, then drag, and the program gets the drag as usual.
* A maximized window returns to its normal size when you drag it. The dragged window comes to the front.
* **Snap zones:** with **Shift** as the key, they show during the whole drag. With another key, start the drag, then also hold **Shift**. Holding **Shift** before you press the mouse button, together with another key, starts no drag.
* **Shift let go first:** the window still follows the mouse, the zones disappear, and it stays where you drop it.
* **Esc** during the drag puts the window back where it was, maximized again if it was. The program does not get that **Esc**.

**Windows that are not moved this way**

* The desktop, the taskbar, Start, menus, tooltips, Task View, the hidden tray icons and the mod's own windows.
* A fullscreen window without a title bar, and, with game mode on and a game running, the window you are using, even one on another screen (see the **GAME** tab).
* A window with neither a title bar nor a resizable edge, a window that is blocked by its own open dialog, and a window that is not responding.
* Programs in **Programs left alone**.
* Windows of programs that run as administrator, with a few exceptions. See **Programs that run as administrator** in the Troubleshooting chapter.

A window with a fixed size can be moved, but it does not snap. On a title bar, a window edge or a button of the window frame, Windows does its usual job.

#### Every setting: Drag from anywhere

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Drag from anywhere** | Lets you move a window by holding a key and dragging from a point inside it. It waits while the separate AltDrag mod is on. | ON or OFF | OFF |
| **Key to hold** | The key to hold, on its own. **Shift**: snap zones show during the whole drag. **Alt**, **Ctrl** or **Win**: start the drag with that key, then add **Shift** if you want the zones. | Shift, Alt, Ctrl, Win | Shift |
| **Programs left alone** | Programs whose windows are not dragged this way. Click it to open your apps, with the chosen and the open programs first. Type to search, and click a program to turn it on or off. **FIND IN FILE EXPLORER** adds a program that is not in the list. Snap zones still work for them. It needs **Drag from anywhere**. | Any programs | None |

### Window borders

A thin neon edge follows each window. The window in use has the first theme color, the others have the second one (see the **THEME** tab).

#### Set it up

1. On the **WINDOWS** tab, set **Window borders** to **ON**.
2. Set **Border thickness**.
3. Turn **Blink on attention** and **Pulse (RGB joins in)** on or off as you like.

#### Use it

* A blinking edge means that a program wants you. Switch to that window to stop it.
* Windows with a title bar or a resizable edge get one. Menus, tooltips and the taskbar do not.
* Fullscreen windows get no edge. Maximized windows do.
* To hide the edges while you play, see the **GAME** tab.

#### Every setting: Window borders

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Window borders** | Draws a neon edge around windows. The window in use has the first theme color and the others have the second. | ON or OFF | ON |
| **Border thickness** | How wide the edge is, in pixels at 100% screen scaling; it grows with the scaling. 1 is a hairline, 8 a thick band. | 1 to 8 | 4 |
| **Blink on attention** | When a program asks for attention (its taskbar button flashes), its window edge blinks between the two theme colors until you switch to it. | ON or OFF | ON |
| **Pulse (RGB joins in)** | The edge of the window in use fades slowly from the first theme color to the second and back. SignalRGB lights pulse along if **Follow the theme** on the **RGB** tab is on. | ON or OFF | ON |
| **Seconds per beat** | How long one fade there and back takes. A low number pulses fast, a high number slowly. Needs **Pulse (RGB joins in)**. | 1 to 20 | 3 |
| **Pulse strength %** | How far the color goes toward the second theme color. 100 reaches it fully, a low number changes only slightly. Needs **Pulse (RGB joins in)**. | 10 to 100, step 10 | 100 |

### If it does not work

* **No zones appear.** Check that **Snap zones** is **ON**. Press and hold **Shift** while you are already dragging. The window must be resizable.
* **A screen shows only one zone.** Choose a layout for it on the **SNAP ZONES** page. Only three screens can have zones.
* **Numbers typed in Windhawk do nothing, or show on the wrong screen.** Check the **Monitor** and **Columns** rules in **Exact numbers in Windhawk**, above.
* **A window of a program that runs as administrator does not snap or drag from anywhere.** See **Programs that run as administrator** in the Troubleshooting chapter.
* **Drag from anywhere does nothing.** Turn off the AltDrag mod. Hold only the chosen key. Check the list of windows that are not moved, above.
* **A window keeps following the mouse** after you let go over an administrator window. Click once.
* **No edges during a game or in fullscreen.** That is on purpose.
* **An edge shows on top of an administrator window that covers its window.** This is a known limit.
* **All edges turned red.** This is the heat warning, **Red when hot** on the **RGB FX** tab.

## 16. START

This tab sets the Start menu and what belongs to it: its size, the Start button and the launcher wheel.

![The START tab: the Start menu size at the left, the Start button in the middle and the launcher wheel at the right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-start.jpg)

**You need:** for the Start button, **Dock and Start** on the **DOCK** tab set to **ON**. For the rest, nothing else.

### Start menu size

Makes Start and search larger or smaller, and sets how many pinned apps you see.

![A larger Start menu with three rows of nine pinned apps above the list of all apps](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/startmenu-size.jpg)

#### Set it up

1. Set **Custom size** to **ON**.
2. Set **Start width** and **Start height**. Click **-** or **+**, or click the number and type it. The numbers are pixels at 100% screen scaling. At 150% scaling, 1000 is 1500 dots of the screen.
3. Open Start to see the result.

The separate Windhawk mod **Start Menu Size** does the same job. While it is on, these settings do nothing.

#### Every setting: Start menu size

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Custom size** | On, the sizes and pinned counts below are used for Start and search. Off, Windows decides them all. | ON or OFF | OFF |
| **Start width** | Width of the Start menu in pixels; a higher number is wider and can fit more apps in a row. 0 keeps the Windows width. A number under 270 counts as 270, and it is never wider than the screen. Needs **Custom size** on. | 0 to 3840, step 10 | 0 |
| **Start height** | Height of the Start menu in pixels; a higher number is taller. 0 keeps the Windows height. A number under 300 counts as 300, and it is never taller than the screen. Needs **Custom size** on. | 0 to 2160, step 10 | 0 |
| **Search width (0 = Start)** | Width of the search window in pixels. 0 uses **Start width**, -1 keeps the Windows width. Needs **Custom size** on. | -1 to 3840, step 10 | 0 |
| **Search height (0 = Start)** | Height of the search window in pixels. 0 uses **Start height**, -1 keeps the Windows height. Needs **Custom size** on. | -1 to 2160, step 10 | 0 |
| **Pinned per row (0 = auto)** | How many pinned apps stand in one row of Start; a higher number puts more side by side. 0 fits them to **Start width**, or leaves it to Windows if that is 0 too. Needs **Custom size** on. | 0 to 20 | 0 |
| **Pinned rows (0 = auto)** | How many rows of pinned apps Start makes room for, never more than your pins fill. 0 takes about half of **Start height**, or leaves it to Windows if that is 0 too; 99 shows all pinned apps. Needs **Custom size** on. | 0 to 99 | 0 |

### Start button

The Windows logo on the Start button takes the color and size you choose.
1. Set up the dock animation on the **DOCK** tab first, because **Dock and Start** also switches the Start button look.
2. On the **START** tab, click **Color** until you see the choice you want.
3. Change **Size %** with **-** and **+**. Use **Hue shift**, **Saturation %**, **Brightness %** and **Opacity %** to fine-tune the color.

#### Every setting: Start button

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Start orb** | ON replaces the Start icon with a round glass button with a neon ring. OFF brings back the icon. It needs **Classic look** and **Dock and Start**. | ON or OFF | ON |
| **Animate with dock** | **ON** makes the Start button grow, move and bounce with the app icons. **OFF** leaves it in place at one size, and its color and size settings still work. | ON or OFF | ON |
| **Color** | Color of the Windows logo on the Start button. **Theme** follows the first color of the current theme, **Original** keeps the Windows color, and **Accent** follows the accent color set in Windows. **Red**, **Orange**, **Yellow**, **Green**, **Teal**, **Blue**, **Purple** and **Pink** each give that fixed color. | Theme, Original, Accent, Red, Orange, Yellow, Green, Teal, Blue, Purple, Pink | Theme |
| **Size %** | Size of the Windows logo on the Start button, without moving the other icons. A low value such as 60 makes a small logo, 100 is normal, and a high value such as 160 makes a large one. | 50 to 200, step 5 | 100 |
| **Hue shift** | Turns the logo color around the color wheel, on top of **Color**. 0 changes nothing, a small value such as 30 or -30 shifts it a little one way or the other, and 180 or -180 gives the opposite color. | -180 to 180, step 10 | 0 |
| **Saturation %** | How strong the logo color is. A low value is washed out, with 0 fully gray, 100 is normal, and a high value such as 200 is twice as strong, up to full color. | 0 to 200, step 10 | 100 |
| **Brightness %** | How light the logo is. A low value is dark, with 0 black, 100 is normal, and a high value such as 160 is paler and closer to white. | 0 to 200, step 10 | 100 |
| **Opacity %** | How solid the logo is. A low value lets the taskbar show through, with 0 invisible, and 100 is fully solid. | 0 to 100, step 5 | 100 |

### Launcher wheel

A ring of your apps that opens around the mouse, to start an app or switch to it with one movement.

![The launcher wheel: File Explorer, Notepad, Calculator and Tools in a ring, with File Explorer lit](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/wheel.jpg)

#### Set it up

1. Set **Launcher wheel** to **ON**.
2. Choose **Hold button** and **Hold keys**.
3. Hold the button or the keys to see the wheel.

The wheel starts with the desktop apps pinned on your taskbar. Pinned Microsoft Store apps are not among them. To choose your own apps:

1. Click the value next to **Wheel apps**.
2. Click an app to add it. Click it again to remove it. The number is its place, counted clockwise from the top. If you remove every app, the list stays empty and no wheel opens.
3. Type to search. **Backspace** deletes a letter and **Esc** clears the search.
4. Use **EARLIER**, **MORE** or the mouse wheel to turn the pages.
5. Click **BACK** when you are done.

**USE MY PINNED APPS** goes back to the pinned apps. While they are in use, the button reads **SHOWS YOUR PINNED APPS**. When the wheel is full, the list says **FULL**: remove an app first.

![The list of installed apps after typing win: only the apps with these letters in their name are left](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-apps-list.jpg)

#### Use it

1. Hold the mouse button (**Back** at first) or the keys (**Ctrl+Alt+Z** at first).
2. Move toward an app and let go. The app starts, or a window of it comes to the front.
3. With **Show open windows** on, you can pick one window of a running app: point at the app, move further out to the window or to **New window**, and let go. Dots under an app show that it has open windows.
4. To cancel, let go in the middle or press **Esc**.

![The launcher wheel with File Explorer lit, a small preview of its open window and New window further out](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/wheel-windows.jpg)

With **Tools slice** on, point at **Tools**, move further out and let go:

![The launcher wheel with Tools lit and its six tools around it: three timers, Screenshot, Calculator and Quick note](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/wheel-tools.jpg)

* **Screenshot** opens the Windows screen capture.
* **Calculator** opens the calculator.
* **Quick note** opens Notepad.
* **5 minutes**, **15 minutes** or **30 minutes** starts a timer. At the end, a **TIME'S UP** disc shows and the Windows alarm sounds.

While a timer runs, the wheel offers **Stop timer** in place of the three times. Point at **Tools** to see the time left.

A short press of the mouse button still does its usual job, such as going back. In a fullscreen game or video the button does not open the wheel. The keys still do.

#### Every setting: Launcher wheel

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Launcher wheel** | Turns the launcher wheel on, a ring of apps that opens around the mouse. Off, its button and keys do what they did before. | ON or OFF | ON |
| **Hold button** | The mouse button you hold to open the wheel; a short press still does the button's own job. Back is the rear side button, Forward is the front side button, Middle is the wheel button (not on the taskbar), None leaves only the keys. | Back, Forward, Middle, None | Back |
| **Hold keys** | The keys you hold to open the wheel. Click the value, erase it with Backspace, type keys such as Ctrl+Alt+Z and press **Enter**: Ctrl, Alt, Shift or Win plus a letter, digit or F key. An empty value goes back to Ctrl+Alt+Z, and **TAKEN** means another program uses the keys. | Keys such as `Ctrl+Alt+Z` | `Ctrl+Alt+Z` |
| **Wheel apps** | Which apps are on the wheel. Click it for a list of your apps; the value shows **Pinned apps** or how many you chose. | A list of apps | Pinned apps |
| **Show open windows** | On, pointing at a running app shows its windows and **New window** outside the ring, and letting go on the app brings a window to the front. Off, the wheel always starts the app. | ON or OFF | ON |
| **Tools slice** | On, the wheel has a **Tools** place (screenshot, calculator, note, timer) and room for 11 apps. Off, there is no Tools place and there is room for 12 apps. | ON or OFF | ON |

### If it does not work

* **The Start menu size does not change.** Check that **Custom size** is **ON**. Turn off the separate **Start Menu Size** mod, then restart the PC.
* **The search window keeps its size.** The first time, the mod may need the internet to prepare this. Connect, then restart the PC.
* **The Start button does not grow.** Turn on **Animate with dock**.
* **The Start button color looks wrong.** Set **Hue shift** to 0, and **Saturation %**, **Brightness %** and **Opacity %** to 100. Turn off any other mod that recolors the Start button.
* **The wheel does not open.** Check **Hold button** and **Hold keys**. If the keys show **TAKEN**, choose others. In fullscreen, use the keys. With **Middle**, move off the taskbar.
* **The wheel misses an app.** Pinned Microsoft Store apps are not taken over. Add the app through **Wheel apps**.

## 17. TASKBAR

This tab sets how the taskbar looks, what shape it has, where it stands, how big it is and which tray icons it shows. The tray is the group of small icons next to the clock. It also has three extras: apps beside the dock, middle-click to end a program and **Run as administrator** in the taskbar menu.

![TASKBAR tab: taskbar look, size and tray icon settings in three columns](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-taskbar.jpg)

**You need:** Nothing else.

**Neon taskbar**, **Custom size** and **Admin in jump lists** need **RESTART EXPLORER TO APPLY**. All other settings show at once, once the switch they depend on is on.

### Neon look and extras

#### Set it up: neon look

The taskbar gets floating glass buttons and neon edges.

1. Open the theme picker, click **SETTINGS**, then **TASKBAR**.
2. Set **Neon taskbar** to **ON**.
3. Click **RESTART EXPLORER TO APPLY**.

#### Set it up: taskbar style

1. Turn on the neon look first (see above).
2. On the **TASKBAR** tab, click **Taskbar style** and pick one of the sketches. The taskbar changes at once.

The styles:

* **Dock:** floating glass buttons and neon edges.
* **Islands:** the Start button, the app icons and the tray each stand on their own glass shape.
* **Capsule:** one round-ended shape holds the Start button, the icons and the tray. Its tray never hides.
* **Neon tube:** a glowing tube of light around the icons, and another around the tray.
* **Blade:** each button is a slanted tile, and the tray is one slanted plate.
* **Hex grid:** each button is a hexagon, and the tray is a long one.
* **Ghost:** no frames. The icons float over a thin line of light at the screen edge.
* **Glass shelf:** glass icon tiles stand on a slanted glass shelf.
* **Cockpit:** a bar from edge to edge with a raised middle part for the icons, and the Start button at its left or top end.
* **Edge line:** a slim bar from edge to edge with a glowing line.

**Cockpit** and **Edge line** leave no free room beside the icons, so **Apps beside the dock** rests with them and its row is dim.

![The taskbar styles one below the other](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/taskbar-styles.jpg)

#### Set it up: position

1. Turn on the neon look first.
2. On the **TASKBAR** tab, click **Position** until it shows the edge you want. The taskbar moves at once.

**As in Windows** leaves the taskbar where Windows has it. The other choices need a Windows 11 that can move its taskbar: under **Settings**, **Personalization**, **Taskbar**, **Taskbar behaviors** it then shows a position. On an older one the row does nothing.

After you sign in or restart Explorer, the taskbar first shows where Windows has it. It moves to your position a few seconds later.

At the left or right, **Height** sets the width of the taskbar, from 48 up. The clock is a little smaller there, so that it fits beside the edge.

#### Set it up: monitors

1. Turn on the neon look first.
2. On the **TASKBAR** tab, click **Monitors**. The page lists **As in Windows**, **All monitors** and each connected monitor with its number and size.
3. Click a monitor to switch it on or off. From **As in Windows**, your first click keeps the main monitor on too.
4. Click **BACK**.

To leave out the main monitor, switch another one on, then click the main one. If you switch every monitor off, the row goes back to **As in Windows**. A monitor without a taskbar gives that room to your windows. On a Windows version where the mod cannot do this, the row does nothing.

#### Set it up: apps beside the dock

Here "dock" means the group of taskbar icons. The room on both sides of it can be used by your windows. With the taskbar at the bottom or top, that is left and right of the icons. With the taskbar at the left or right, it is above and below them. This works on each monitor that has a taskbar.

![A window left of the taskbar icons reaches the bottom of the screen, the tray and clock show at the right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/apps-beside-dock.jpg)

1. Turn on the neon look first (see above).
2. On the **TASKBAR** tab, set **Apps beside the dock** to **ON**.
3. Drag the edge of a window that is beside the icons up to the taskbar. It reaches on to the edge of the screen. A window that already ends there does this by itself.

#### Use it: apps beside the dock

* Windows of programs that run as administrator do not use the free space, with a few exceptions. See **Programs that run as administrator** in the Troubleshooting chapter.
* When you move or widen such a window so that it reaches behind the icons, it is shortened to stop short of the taskbar.
* The tray and clock show while no window covers their corner. When a window covers it, they hide. Rest the mouse in the corner to see them. With the taskbar at the top, rest it on the lower part of that corner.
* Clicks on the empty parts of the taskbar go to whatever is behind them.
* It works with a taskbar that does not hide itself. Maximized and fullscreen windows are not changed.

#### Set it up: middle-click ends a program

One click of the middle mouse button on a taskbar button ends the program.

1. In Windows, open **Settings**, **System**, **For developers**, and turn on **End task**.
2. On the **TASKBAR** tab, set **Middle-click ends task** to **ON**.
3. Middle-click the program's taskbar button.

#### Use it: middle-click

* Unsaved work in that program is lost.
* Steam, while it has a window open, is asked to close instead.
* The button's menu opens for a moment, because the mod presses **End task** in it for you.
* On the rest of the taskbar, a middle-click no longer does what Windows would do.

#### Set it up: Run as administrator

Some programs need administrator rights. This adds a menu entry that starts an app with them.

1. On the **TASKBAR** tab, set **Admin in jump lists** to **ON**. It is on from the start.
2. Click **RESTART EXPLORER TO APPLY** if it shows.
3. Right-click an app's taskbar button. This menu is called a jump list. The first one after you sign in can lack the row; open it again.
4. Click **Run as administrator** and confirm the Windows prompt.

If the menu has **End task** or **End all tasks**, the entry stands just above it. Otherwise it is at the bottom of the menu. File Explorer does not get it, because it cannot run as administrator.

![The right-click menu of an app with Run as administrator above End task](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/jump-list.jpg)

#### Every setting: Taskbar

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Neon taskbar** | Gives the taskbar the neon look: a clear bar with floating buttons, glass and neon edges around the tray, clock and pop-ups, in the colors of your theme. It also styles the volume and brightness bar, Alt+Tab and the window layout picker. Needs a restart of Explorer. | ON or OFF | ON |
| **Classic taskbar** | ON makes a glossy taskbar from edge to edge, with buttons with titles at the left. OFF brings back your taskbar. It needs **Classic look** and **Neon taskbar**, and **Apps beside the dock**, the dock zoom and **Taskbar style** rest while it is on. | ON or OFF | ON |
| **Taskbar style** | The shape of the neon taskbar. Needs **Neon taskbar**, and rests while **Classic taskbar** is on. | Dock, Islands, Capsule, Neon tube, Blade, Hex grid, Ghost, Glass shelf, Cockpit, Edge line | Dock |
| **Position** | The edge of the screen the taskbar stands on. Your Windows setting is not changed. Needs **Neon taskbar**. | As in Windows, Bottom, Top, Left, Right | As in Windows |
| **Monitors** | Which monitors have a taskbar. Click it, then switch each monitor on or off. If none of the chosen monitors is connected, the main monitor keeps its taskbar. Needs **Neon taskbar**. | As in Windows, All, or monitor numbers | As in Windows |
| **Apps beside the dock** | Lets windows beside the taskbar icons reach the edge of the screen, and hides the tray and clock only while a window covers their corner. Needs **Neon taskbar** on. OFF keeps every window clear of the whole taskbar. | ON or OFF | OFF |
| **Show desktop width** | Width of the Show desktop strip at the far end of the taskbar. A higher number gives a wider strip that is easier to hit, and 0 hides it. Needs **Custom size**. | 0 to 64, step 2 | 12 |
| **Gray battery icon** | ON shows the battery icon in the text color instead of green or yellow. Needs **Custom size**. | ON or OFF | OFF |
| **Middle-click ends task** | ON ends a program when you click its taskbar button with the middle mouse button, instead of the Windows middle-click. Unsaved work is lost. Needs **End task** turned on in Windows under **System**, **For developers**. | ON or OFF | OFF |
| **Admin in jump lists** | Adds **Run as administrator** to the menu you get when you right-click an app's taskbar button. OFF removes it. Needs a restart of Explorer. | ON or OFF | ON |

### Size and tray icons

#### Set it up

You choose the height of the taskbar, the size of its icons and which tray icons show.

1. On the **TASKBAR** tab, set **Custom size** to **ON**.
2. Click **RESTART EXPLORER TO APPLY** if it shows.
3. Change **Height** with **-** and **+**. With **Scale together** on **ON**, the app icons, the tray icons and the clock follow at once.
4. To choose each size yourself, set **Scale together** to **OFF** and change **Icon size**, **Tray icon size** and **Taskbar clock size**.
5. Set the **Hide** switches to **ON** for the icons you do not want. For the bell, click **Hide bell** until it shows your choice.

The **Small** settings count only while Windows shows smaller taskbar buttons. You choose that in Windows under **Settings**, **Personalization**, **Taskbar**, **Taskbar behaviors**.

#### Every setting: Size

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Custom size** | Turns on your own taskbar size and the tray icon options. OFF leaves size and tray icons as Windows has them, and every setting in **Size** and **Tray icons** does nothing, except **Scale together**, **Tray icon size**, **Taskbar clock size** and **Hidden icon size**. **Show desktop width** and **Gray battery icon** need it too. Needs a restart of Explorer. | ON or OFF | ON |
| **Scale together** | ON makes the app icons, the tray icons and the clock grow and shrink with **Height**, in the proportions of Windows, in every taskbar style and at every edge. **Icon size**, **Tray icon size**, **Taskbar clock size** and **Small icon size** rest meanwhile. OFF lets you set each one yourself. | ON or OFF | ON |
| **Height** | Height of the taskbar, or its width at the left and right. With **Scale together** it also sets the app icons, tray icons and clock. A higher number makes a taller bar and leaves less room for windows; Windows itself uses 48. Below 30 the clock shows no date. Needs **Custom size**. | 24 to 120, step 2 | 48 |
| **Icon size** | Size of the app icons on the taskbar. A higher number gives larger icons; Windows itself uses 24. Works while **Scale together** is OFF. Needs **Custom size**. | 16 to 64, step 2 | 24 |
| **Tray icon size** | Size of the small tray icons, such as the arrow, Wi-Fi and volume. A higher number gives larger icons, and Windows itself uses 16. Works while **Scale together** is OFF. Needs **Neon taskbar**. | 8 to 48 | 24 |
| **Hidden icon size** | Size of the icons in the popup of hidden tray icons, which the tray arrow opens. A higher number gives larger icons. At 16 the popup stays as Windows has it. | 8 to 48 | 16 |
| **Taskbar clock size** | Size of the time in the taskbar clock; the date stays a little smaller. A higher number gives larger text, and Windows itself uses 12. Works while **Scale together** is OFF. Needs **Neon taskbar**. | 8 to 32 | 18 |
| **Button width** | Width of each app button. A higher number puts more space between the icons; Windows itself uses 44. Needs **Custom size**. | 24 to 120, step 2 | 44 |
| **Small icon size** | Size of the app icons while Windows shows smaller taskbar buttons. A higher number gives larger icons; Windows itself uses 16. Works while **Scale together** is OFF. Needs **Custom size**. | 8 to 48, step 2 | 16 |
| **Small button** | Width of each app button while Windows shows smaller taskbar buttons. A higher number puts more space between the icons; Windows itself uses 32. Needs **Custom size**. | 16 to 96, step 2 | 32 |

#### Every setting: Tray icons

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Hide bell** | When to hide the notification bell. **Never** keeps it. **No new ones** hides it while there are no new notifications. **None and no DND** does the same, but keeps it while Do not disturb (DND) is on. **Always** hides it. Needs **Custom size**. | Never, No new ones, None and no DND, Always | Never |
| **Hide volume icon** | ON hides the speaker icon in the tray. Needs **Custom size**. | ON or OFF | OFF |
| **Hide network icon** | ON hides the Wi-Fi or network icon in the tray. Needs **Custom size**. | ON or OFF | OFF |
| **Hide battery icon** | ON hides the battery icon in the tray. Needs **Custom size**. | ON or OFF | OFF |
| **Hide microphone** | ON hides the icon that shows the microphone is in use. When Windows shows one combined microphone and location icon, turn on **Hide location** too. Needs **Custom size**. | ON or OFF | OFF |
| **Hide location** | ON hides the icon that shows your location is in use. When Windows shows one combined microphone and location icon, turn on **Hide microphone** too. Needs **Custom size**. | ON or OFF | OFF |
| **Hide Studio Effects** | ON hides the Windows Studio Effects icon, which only PCs with these camera and microphone effects show. Needs **Custom size**. | ON or OFF | OFF |
| **Hide Recall** | ON hides the Recall icon, which only PCs with the Windows Recall feature show. Needs **Custom size**. | ON or OFF | OFF |
| **Hide language bar** | ON hides the keyboard language switcher that shows when Windows has more than one language or keyboard. Needs **Custom size**. | ON or OFF | OFF |
| **Hide language extras** | ON hides the extra icons that some input methods put next to the language switcher. Needs **Custom size**. | ON or OFF | OFF |

### If it does not work

* **The taskbar did not move.** Turn on **Neon taskbar**. Check that Windows shows a taskbar position under **Settings**, **Personalization**, **Taskbar**, **Taskbar behaviors**.
* **The taskbar is missing on a monitor.** Open **Monitors** and switch that monitor on, or click **As in Windows**.
* **You lost the taskbar.** Press **Ctrl+Win+Alt+P** (or your own picker keys) on any screen. Click **SETTINGS**, then **TASKBAR**, and set **Position** and **Monitors** to **As in Windows**.
* **The clock text does not fit after you moved the taskbar in Windows.** Change any setting in the picker.
* **The size or a tray icon does not change.** Check that **Custom size** is **ON**, click **RESTART EXPLORER TO APPLY**, and turn off other mods that change the taskbar size.
* **Clock size or tray icon size does nothing.** Turn on **Neon taskbar**.
* **Windows do not reach the edge of the screen.** Turn on **Neon taskbar**. Turn off automatic hiding of the taskbar in Windows. Restore a maximized window before you try.
* **A window stays too tall after you turn Apps beside the dock off.** This can happen to a window that was minimized or maximized at that moment. Drag its edge back to the taskbar.
* **The tray does not show when you press Win+B.** It stays hidden while a window covers it. Rest the mouse in the corner.
* **Middle-click only flashes a menu, or does nothing.** Turn on **End task** in Windows, and click an app's button, not an empty part of the taskbar.

## 18. DOCK

This tab makes the app icons on the taskbar grow as the mouse gets near them, like the dock on a Mac. It can also make an icon hop while the mouse rests on it. It also has eight taskbar animations, which work without the dock. Use it to make the taskbar livelier. The color and size of the Start button are on the **START** tab.

![The DOCK tab: the dock animation at the left and the taskbar animations at the right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-dock.jpg)

**You need:** the Windows 11 taskbar. Nothing else.

Only **Dock and Start** needs **RESTART EXPLORER TO APPLY**. All other settings on this tab show at once. Restarting Explorer closes your open folder windows and the Settings app.

### Set up the dock animation
The app icons and the Start button swell and move apart as the mouse passes over them. This works on the taskbar of each monitor.

![Taskbar icons in a row, the one under the mouse is larger and lit](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/dock-grow.jpg)
1. Open the picker and click **SETTINGS**, then **DOCK**.
2. Set **Dock and Start** to **ON**. It is on at the start.
3. If **RESTART EXPLORER TO APPLY** appears, click it.
4. Move the mouse along the app icons on the taskbar.

### Set up the bounce
The icon under a resting mouse hops away from the edge of the screen and back, about once every 1.2 seconds. On a taskbar at the left or right it hops up.
1. Set up the dock animation first.
2. On the **DOCK** tab, set **Bounce on open** to **ON**.
3. Rest the mouse on an icon and keep it still. Change **Delay (ms)** to make the hopping start sooner or later.

### Set up the taskbar animations

![The taskbar with the running light, the click ripple, the jump, the attention ring and the slide-in](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/taskbar-animations.jpg)
All eight are off at the start. Each works on its own, also while **Dock and Start** is **OFF**.

1. Open the picker and click **SETTINGS**, then **DOCK**.
2. Under **Taskbar animations** or **Always on**, set the animations you want to **ON**.

The four under **Always on** stop while you play, if **Game mode** on the **GAME** tab is **ON**. They come back after the game.

### Every setting: Dock animation

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Dock and Start** | Turns on or off the growing icons, the bounce and the Start button look. After you change it, click **RESTART EXPLORER TO APPLY**. | ON or OFF | ON |
| **Maximum size %** | How big the icon under the mouse gets, as a percent of its normal size. A low value such as 110 is a gentle swell, and a high value such as 200 makes it twice as big. | 105 to 220, step 5 | 130 |
| **Effect radius** | How far from the mouse, along the taskbar, icons still grow. A low value such as 40 grows only the icon under the mouse or very near it, and a high value such as 300 makes a long wave of many icons. | 20 to 400, step 10 | 100 |
| **Spacing %** | How far icons move apart to make room for the big ones. At 0 they stay in place and overlap, at 100 they move far enough not to overlap, and at 200 there are clear gaps between them. | 0 to 200, step 5 | 50 |
| **Curve** | The shape of the wave. **Smooth** is a round, soft hill, **Linear** shrinks evenly with distance from the mouse, and **Snappy** is a sharp peak where mostly the icon under the mouse grows. | Smooth, Linear, Snappy | Smooth |
| **Responsiveness** | How quickly icons follow the mouse. A low value such as 5 makes them glide and lag behind, and a high value such as 60 makes them react almost at once. | 1 to 60, step 5 | 60 |
| **Fade (ms)** | How long, in milliseconds (1000 is one second), the effect takes to fade in when the mouse reaches the icons and to fade out when it leaves. A low value such as 0 switches it at once, and a high value such as 800 eases it in and out slowly. | 0 to 1000, step 10 | 150 |
| **Bounce on open** | When the mouse rests still on an icon, that icon keeps hopping until you move the mouse. It does not wait for a program to open, despite the name. **OFF** keeps the icon still. | ON or OFF | ON |
| **Delay (ms)** | How long, in milliseconds (1000 is one second), the mouse must rest before the hopping starts. A low value such as 0 starts it as soon as you stop, and a high value such as 2000 waits two seconds. Needs **Bounce on open**. | 0 to 3000, step 50 | 500 |

### Every setting: Taskbar animations

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Click ripple** | ON spreads a neon ring from the icon you click. | ON or OFF | OFF |
| **Launch jump** | ON makes an icon hop while its program opens. It lands when the window appears. | ON or OFF | OFF |
| **Attention shake** | ON makes an icon that wants your attention shake and glow until you open it. It needs **Show flashing on taskbar apps** in Windows Settings: Personalization, Taskbar, Taskbar behaviors. | ON or OFF | OFF |
| **Slide-in** | ON lets the icons rise into place one after another when Explorer starts or the taskbar changes edge. | ON or OFF | OFF |

### Every setting: Always on

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Running light** | ON sends a bright spot along the neon edge, from the first theme color to the second. | ON or OFF | OFF |
| **Breathing glow** | ON makes the neon edges slowly brighter and dimmer. | ON or OFF | OFF |
| **Dance to music** | ON makes the icons bob with the beat of whatever the PC plays. They rest in silence. | ON or OFF | OFF |
| **Sparks** | ON lets a few small neon particles drift up from the icons. | ON or OFF | OFF |

### If it does not work

* **The icons do not grow.** Check that **Dock and Start** is **ON**, then restart Explorer. Turn off any other mod that animates the taskbar icons.
* **Search, Task view or the tray icons do not grow.** This is normal. Only app icons and the Start button grow.
* **The icons do not hop.** Turn on **Bounce on open**, keep the mouse completely still near the middle of an icon, and wait for the time in **Delay (ms)**. With a very small **Effect radius** you must be closer to the middle.
* **Dance to music** does not move the icons. They rest in silence. Play a sound on the PC.

## 19. GAME

Game mode notices when you play and hides the mod's desktop extras, then brings them back afterwards. Use it so that nothing from the mod sits over your game or on a second screen while you play.

![GAME tab: the Game mode group at the left and the Hide in games group at the right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-game.jpg)

**You need:** Nothing else. A hide switch matters only when that item is on: see the **CLOCK**, **DESKTOP**, **WINDOWS** and **MUSIC** tabs.

### Set up game mode

Game mode works by itself once it is on.

1. Open the theme picker, click **SETTINGS**, then the **GAME** tab.
2. Set **Game mode** to **ON**.
3. Under **Hide in games**, leave **ON** what you want hidden.
4. Start a game in fullscreen. After the wait set in **Seconds before hiding**, the items are gone.

### How a game is recognised

The mod looks at the window you are using, twice a second. It counts as a game when the window is visible, is not minimized and is not the desktop, and one of these is true:

* Its program is in **Always a game**. It may be in a window.
* It covers a whole screen, has no title bar, and its program is in neither the built-in list nor **Never a game**. A title bar is the strip at the top with the window's name and close button. A maximized window with a title bar does not count.

The mod does not check whether the program really is a game. Any other program that fills the screen without a title bar counts too.

Once a game is found, the items stay hidden while its window stays open and still counts, even if you click on another screen. They come back after it is closed, minimized or leaves fullscreen, and after the wait set in **Seconds before showing**.

### Programs that are never a game by default

A program on this list counts only if you add it to **Always a game**.

* Web browsers: `chrome.exe`, `msedge.exe`, `firefox.exe`, `opera.exe`, `brave.exe`, `vivaldi.exe`
* Video and music players: `vlc.exe`, `mpv.exe`, `mpc-hc64.exe`, `mpc-hc.exe`, `mpc-be64.exe`, `wmplayer.exe`, `microsoft.media.player.exe`, `video.ui.exe`, `potplayermini64.exe`, `spotify.exe`
* Parts of Windows: `explorer.exe`, `searchhost.exe`, `startmenuexperiencehost.exe`, `shellexperiencehost.exe`, `textinputhost.exe`, `lockapp.exe`, `logonui.exe`, `snippingtool.exe`, `screenclippinghost.exe`
* Other programs: `powerpnt.exe` (PowerPoint), `obs64.exe` (OBS), `mstsc.exe` (Remote Desktop), `windhawk.exe`
* Live wallpapers: `livelywpf.exe`, `lively.exe`, `wallpaper32.exe`, `wallpaper64.exe`, and the screen saver `scrnsave.scr`

### What each switch hides

The items are hidden on every screen.

* **Desktop clock**: the clock on the desktop.
* **Power buttons**: the bin, shut down and restart buttons with the uptime line.
* **Window borders**: the neon borders around windows.
* **Audio visualizer**: the visualizer's bars.
* **Now-playing card**: the card with the song.

**Running light**, **Breathing glow**, **Dance to music** and **Sparks** on the **DOCK** tab also stop while a game runs. They have no switch here.

While a game runs, the launcher wheel does not open from its mouse button, and dragging from anywhere does not move the window you are using. See the **START** and **WINDOWS** tabs.

All changes on this tab show at once.

### Every setting: Game mode

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Game mode** | The master switch for this tab. ON watches for games and hides the items chosen under Hide in games. OFF stops watching and brings back anything it had hidden. | ON or OFF | ON |
| **Seconds before hiding** | How long a game must stay in front before the items hide. 0 hides them almost at once. A higher number ignores programs that are fullscreen only for a moment. | 0 to 60 | 2 |
| **Seconds before showing** | How long after the game is closed, minimized or no longer fullscreen before the items come back. 0 brings them back almost at once. A higher number stops them flashing while a game changes screens. | 0 to 60 | 2 |
| **Always a game** | Programs that count as a game even in a window. Click it to open your apps, with the chosen and the open programs first. Type to search, and click a program to turn it on or off. **FIND IN FILE EXPLORER** adds a program that is not in the list. A program here wins over every never list. The program must be the window you are using to start game mode. It needs **Game mode**. | Any programs | None |
| **Never a game** | Programs that never count as a game, even in fullscreen. You choose them in the same way. They are added to the built-in list shown in this chapter. It needs **Game mode**. | Any programs | None |

A program found with **FIND IN FILE EXPLORER** gets a shortcut in the folder `Documents\Neon Windows Styler`, and so stays in all three program lists. Delete the shortcut to take it off again. You can also put shortcuts of your own there. Windows apps such as Calculator share one program, `applicationframehost.exe`. It is in the list while one of them is open.

### Every setting: Hide in games

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Desktop clock** | ON hides the desktop clock while a game runs. OFF leaves it. | ON or OFF | ON |
| **Power buttons** | ON hides the Recycle Bin, shut down and restart buttons and the uptime line while a game runs. OFF leaves them. | ON or OFF | ON |
| **Window borders** | ON hides the neon borders around windows while a game runs. OFF leaves them. | ON or OFF | ON |
| **Audio visualizer** | ON hides the audio visualizer, the bars that move with sound, while a game runs. OFF leaves it to the visualizer's own rules. | ON or OFF | ON |
| **Now-playing card** | ON hides the now-playing card while a game runs. OFF leaves it. | ON or OFF | ON |

### If it does not work

* **A game is not found.** Add its program name, such as `game.exe`, to **Always a game**. You can see the name on the **Details** page of Task Manager. Then click into the game.
* **A program is taken for a game.** Add its name to **Never a game**, and check that it is not in **Always a game**.
* **The items stay hidden after you switch away.** The game is still open and fullscreen, for example on another screen. Minimize or close it.
* **The visualizer still disappears with its switch off.** Unless it is set to stay on top, it also stops drawing when a fullscreen program covers its screen. See the **MUSIC** tab.
* **The items do not hide.** Check that **Game mode** and the switch for that item are **ON**.

## 20. PICKER

This tab sets the two shortcut keys of the themes and the tools of the theme picker.

![The PICKER tab: the two shortcut keys at the left and the picker tools at the right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-picker.jpg)

**You need:** the two shortcut keys need **Theme hotkeys switch the color theme** to be on, which it is at the start. That switch is only in Windhawk.

### Use the theme keys

1. Open the picker. If it shows **FAVORITES**, click **ALL THEMES**. Click the star on each tile you like. For your saved themes, click the star on **MY THEMES**.
2. Press **Ctrl+Alt+P** anywhere in Windows. The next starred theme is applied, and its name shows for a moment near the bottom of the main screen.

To change one of the two keys:

1. On the **PICKER** tab, click the value of **Theme switch** or **Open this picker**.
2. Delete the old text and type the new keys as words, for example `Ctrl+Alt+T`. Do not press the keys themselves.
3. Press **Enter**.

A key is one or more of `Ctrl`, `Alt`, `Shift` and `Win`, then one letter, digit or `F1` to `F24`, joined with `+`. A single letter or digit alone means **Ctrl+Alt** and that character. Text that cannot be read as a key is dropped and the old key stays.

**TAKEN** behind a key means that Windows did not let the mod have it, because another program already uses it. The key does nothing for the mod until you choose another one. Giving both rows the same keys also marks one as **TAKEN**. The **HEALTH** page shows the same state as **TAKEN BY ANOTHER APP**.

### Every setting: Shortcut keys

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Theme switch** | The keys that switch to the next starred theme from anywhere in Windows. With no star, they switch to the next theme in the list. An emptied row goes back to Ctrl+Alt+P. | Keys such as `Ctrl+Alt+P` | `Ctrl+Alt+P` |
| **Open this picker** | The keys that open the theme picker from anywhere in Windows. This row cannot be left empty. | Keys such as `Ctrl+Win+Alt+P` | `Ctrl+Win+Alt+P` |

### Every setting: Picker tools

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Setting search** | ON shows the **SEARCH** button in the picker. OFF hides it. | ON or OFF | ON |
| **Profiles** | ON shows the **PROFILES** button on the **HEALTH** page. OFF hides it; your saved profiles stay on the PC and come back when you turn it on again. | ON or OFF | ON |
| **First-start setup** | ON shows a few questions the first time the mod runs, and the button on the **HEALTH** page that opens them again. OFF turns both off. | ON or OFF | ON |

### If it does not work

* **The picker does not open with its keys.** In Windhawk, open this mod's **Settings** tab. Check that **Theme hotkeys switch the color theme** is on. If it is on, another program may use the keys: type other keys into **Theme picker keys** there.
* **A key shows TAKEN.** Type a different combination, or close the program that uses it and then change any setting of the mod.
* **The theme key always gives the same theme.** Only that theme has a star. Star more themes, or remove the star. Your saved themes show their stars on **MY THEMES**.

## 21. RGB

This tab makes the colored lights of your PC follow your theme, through the program SignalRGB. SignalRGB is a separate program that controls the lights in keyboards, fans, strips and other parts. Here you choose the moving pattern, its colors and its glow.

![The RGB tab with its Look, Colors and Glow settings and a live picture of the lights under them](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-rgb.jpg)

![The page of Look: a small picture of each of the 13 looks in the colors of the theme](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/rgb-look.jpg)

**You need:** SignalRGB, and lights that it can control. **Spotify visualizer** also needs the Spotify desktop app, with **Beat with Spotify** ON on the **RGB FX** tab.

### Set up the lights

The lights run in your theme colors (see the **THEME** tab). It is off until you turn it on.

1. Install SignalRGB and open it once.
2. Open the picker, click **SETTINGS**, then the **RGB** tab.
3. Set **Follow the theme** to **ON**.
4. Close SignalRGB completely and open it again. You do this only once.
5. Wait about half a minute. Your lights then show the theme colors. A live picture under the picker shows what SignalRGB is showing.

### Use the looks

Click **Look**. A page shows a small still picture of each pattern in your theme colors. Click the one you want. Every change on this tab shows at once, within a few seconds, with no **RESTART EXPLORER TO APPLY**. The pictures below show one theme; your lights use your own theme colors.

**Slime.** Soft blobs of the second color drift over dark veins of the first.

![Slime look on the lights](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/rgb-slime.jpg)

**Sweep.** Wide bands of color slide from left to right.

![Sweep look on the lights](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/rgb-sweep.jpg)

**Waves.** Glowing wavy lines roll across.

![Waves look on the lights](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/rgb-waves.jpg)

**Rings.** Circles grow out from the middle and fade.

![Rings look on the lights](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/rgb-rings.jpg)

**Scanner.** A bright bar with a trail swings from side to side.

![Scanner look on the lights](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/rgb-scanner.jpg)

**Rain.** Streaks of color fall from the top.

![Rain look on the lights](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/rgb-rain.jpg)

**Plasma.** Swirls of color flow into each other.

![Plasma look on the lights](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/rgb-plasma.jpg)

**Fire.** Flames in your colors rise from the bottom.

![Fire look on the lights](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/rgb-fire.jpg)

**Stars.** Dots scattered over the background twinkle.

![Stars look on the lights](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/rgb-stars.jpg)

**Grid.** A floor of lines runs toward you from a horizon.

![Grid look on the lights](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/rgb-grid.jpg)

**Lightning.** Zigzag bolts strike at random places over a faint tint.

![Lightning look on the lights](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/rgb-lightning.jpg)

**Heartbeat.** A glow in the middle swells twice, like a heartbeat.

![Heartbeat look on the lights](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/rgb-heartbeat.jpg)

**Spotify visualizer.** Bars jump with the music from the Spotify desktop app, bass on the left, and rest as short stubs when it is quiet.

![Spotify visualizer look on the lights](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/rgb-visualizer.jpg)

The **RGB FX** tab adds more on top of any look: a beat from Spotify, the volume as brightness, red when the PC runs hot, and blinking when a window wants attention.

If the window border pulse is on (see the **WINDOWS** tab), the lights pulse with it: the two theme colors trade places in the same beat. In **Sweep** the whole picture then fades between the two colors instead of sliding, so **Flow speed**, **Shape size %** and the third color do nothing there.

### What the mod changes in SignalRGB

* It adds an effect named **Neon Theme** (the file `Neon Theme.html` in `Documents\WhirlwindFX\Effects`).
* It adds a macro action (the file `Neon Theme Colors.js` in `Documents\WhirlwindFX\Macroscripts\Actions`). A macro is a small saved task in SignalRGB.
* It adds a cooler screen face (the file `Neon Windows Styler.html` in `Documents\WhirlwindFX\LCDFaces`), even while **Neon face on the screen** on the **LCD** tab is **OFF**.
* It makes a macro named **Neon Theme Sync** and runs it to switch SignalRGB to **Neon Theme**. This happens when SignalRGB starts and when your theme or these settings change.
* The mod writes these files again if they differ from its own copy, so your own edits to them do not last.

The settings of this tab are also on the page of the **Neon Theme** effect in SignalRGB, where **Spotify visualizer** is named **Visualizer**. A change you make there shows in the picker when you open it. The two theme colors always come from your theme.

### Go back to your own effect

1. If you use the mod's screen on a liquid cooler, turn it off first (see the **LCD** tab).
2. On the **RGB** tab, set **Follow the theme** to **OFF**. Do this first, or the mod can switch SignalRGB back to **Neon Theme**.
3. In SignalRGB, pick the effect you want. The mod does not pick your earlier effect for you.

The **Neon Theme** effect, the macro action and the macro stay in SignalRGB. They do nothing to your lights unless you choose the effect or run the macro.

### Every setting: Look

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Follow the theme** | The main switch of this tab. ON puts your lights on the mod's own SignalRGB effect, **Neon Theme**, in your theme colors, and OFF leaves SignalRGB alone. It needs SignalRGB, which you restart once after the first time you turn this on. | ON or OFF | OFF |
| **Look** | The moving pattern on the lights. A click opens a page with a small picture of each one. The choices are Slime (soft blobs), Sweep (sliding bands of color), Waves (wavy lines), Rings (growing circles), Scanner (a bar going back and forth), Rain (falling streaks), Plasma (flowing swirls), Fire (rising flames), Stars (twinkling dots), Grid (a floor of lines), Lightning (flashing bolts), Heartbeat (a double pulse from the middle) and Spotify visualizer (sound bars, which need the Spotify desktop app). | Slime, Sweep, Waves, Rings, Scanner, Rain, Plasma, Fire, Stars, Grid, Lightning, Heartbeat, Spotify visualizer | Slime |
| **Flow speed** | How fast the pattern moves: 1 is slowest and 10 is fastest. It does not change Lightning or Spotify visualizer. | 1 to 10 | 3 |
| **Brightness %** | How bright all the lights are, alerts included. 100 is full brightness and lower numbers are darker. | 5 to 100, step 5 | 100 |
| **Shape size %** | How large or thick the shapes are: low numbers give fine detail and high numbers give big shapes. In Spotify visualizer it only changes the thickness of the **Line** bar shape, chosen on the **RGB FX** tab. | 25 to 300, step 25 | 100 |
| **Shape amount %** | How many shapes there are, or for Lightning how often a bolt strikes. It works in Slime, Waves, Rings, Rain, Stars, Grid and Lightning, and Scanner gets a second bar from 150. It does nothing in Sweep, Plasma, Fire, Heartbeat and Spotify visualizer. | 25 to 300, step 25 | 100 |
| **Softness** | Blurs the whole picture. 0 is sharp and 20 is very soft. | 0 to 20 | 0 |
| **Direction** | Turns or flips the whole picture. Normal leaves it as drawn, Flip sideways swaps left and right, Upside down swaps top and bottom, and Turn left and Turn right rotate it a quarter turn. | Normal, Flip sideways, Upside down, Turn left, Turn right | Normal |
| **Mirror** | Shows the picture twice as a reflection. Off shows it once, Left and right mirrors it across the middle from side to side, Top and bottom mirrors it from top to bottom, and Both does the two together. | Off, Left and right, Top and bottom, Both | Off |

### Every setting: Colors

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Third color on** | ON mixes a third color of your own with the two theme colors. OFF uses only the two theme colors. | ON or OFF | OFF |
| **Third color** | The third color. Click it to choose it on the color wheel, or type its code there. It is dim while nothing uses it: turn **Third color on** ON or set **Halo color** to Third. | Any color | `#ff2fa0` |
| **Blending** | How one color fades into another. Smooth mixes them directly, which can look gray or brown between opposite colors, and Vivid goes around the color wheel so the middle stays colorful. You see it in Slime, Sweep, Plasma, Fire and Spotify visualizer, and while the colors pulse or swap. | Smooth, Vivid | Smooth |
| **Rainbow drift** | Slowly moves your colors through the rainbow. 0 is off, 1 is very slow and 10 is fastest. The background, black, white and gray do not change. | 0 to 10 | 0 |
| **Background** | The color behind the shapes. Click it to choose it on the color wheel, or type its code there. Sweep covers the whole picture, so you do not see it there. | Any color | `#000000` |

### Every setting: Glow

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Glow beat** | ON makes the lights fade darker and back to full in a steady beat, and OFF keeps them steady. It does not work in Spotify visualizer, and while Spotify plays with **Beat with Spotify** on the **RGB FX** tab the music's beat takes its place. | ON or OFF | ON |
| **Beat seconds** | How long one beat lasts: 1 is quick and 20 is very slow. It needs **Glow beat**. While the window border pulse is on (see the **WINDOWS** tab), the border's beat time is used instead. | 1 to 20 | 2 |
| **Beat depth %** | How dark the lights get between two beats. 0 means no visible beat and 100 goes fully dark. It needs **Glow beat**. | 0 to 100, step 5 | 55 |
| **Halo size %** | How far the soft light around the shapes reaches: 0 is off and higher is wider. It works in Waves, Rings, Scanner, Rain, Stars, Grid, Lightning and Spotify visualizer, and it also widens **Bloom %**. | 0 to 300, step 25 | 100 |
| **Halo strength** | How strong the soft light around the shapes is: 1 is gentle and 4 is strongest. It needs **Halo size %** above 0 and works in the same looks. | 1 to 4 | 1 |
| **Halo color** | The color of the soft light around the shapes. Match shape uses each shape's own color, First and Second use your theme colors, Third uses the **Third color** (even with **Third color on** OFF) and White is white. It needs **Halo size %** above 0. | Match shape, First, Second, Third, White | Match shape |
| **Bloom %** | Adds a glow over the whole picture, in every look. 0 is off and 100 is strongest. | 0 to 100, step 5 | 0 |

### If it does not work

* **The lights do not change.** Close SignalRGB completely and open it again. Then open the **HEALTH** page: the **SignalRGB** row should say **IN SYNC**.
* **HEALTH says RESTART SIGNALRGB ONCE.** Close SignalRGB completely and open it again.
* **HEALTH says NOT RUNNING.** Start SignalRGB and wait about half a minute.
* **HEALTH says NOT REACHED.** SignalRGB runs but does not answer yet. Wait a moment, and restart SignalRGB if it stays.
* **You installed SignalRGB after turning the switch on.** Open SignalRGB once, set **Follow the theme** to **OFF** and then **ON**, and restart SignalRGB.
* **You want another SignalRGB effect.** Turn **Follow the theme** off first.
* **A setting does nothing.** Some settings work only in some looks. The table above says which.

## 22. RGB FX

This tab adds extra effects to your computer's lights: they can move with your Spotify music, show the volume, warn you when the computer is hot and blink when a window wants you. The five features are separate, so use only the ones you like. The colors and the basic look of the lights are on the **RGB** tab. All changes here show at once, and you never need to restart Explorer. The Spotify beat, visualizer bar and blink settings are also on the page of the **Neon Theme** effect in SignalRGB. The volume and heat alert settings are only in the picker.

![RGB FX tab with the Spotify beat, visualizer bars, volume, heat alert and attention settings](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-rgb-beat.jpg)

**You need:** the SignalRGB program, running, with lights that it can control, and **Follow the theme** on the **RGB** tab switched on. Restart SignalRGB once after the first time you switch it on. While **Follow the theme** is on, a small live picture under this tab shows what the lights are doing. Some features need more; each one says so below.

### Spotify beat

The lights pulse in time with the bass of the music in Spotify. Sounds from other programs are ignored, and Spotify's volume setting does not change the effect.

#### Set it up

1. Install the Spotify desktop app. The web player in a browser does not work.
2. Open the picker, click **SETTINGS**, then **RGB FX**.
3. Set **Beat with Spotify** to **ON**.
4. Play a song and watch the lights.

#### Use it

* Just play music. While Spotify plays, its beat takes the place of **Glow beat** (**RGB** tab). The normal effect comes back about 2 seconds after the last beat.
* Try the **Beat style** choices while a song with clear bass plays.

#### Every setting: Spotify beat

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Beat with Spotify** | The lights react to the bass of the Spotify desktop app and to no other program. The Spotify visualizer look needs this switch too: with it off, its bars stay at rest. | ON or OFF | ON |
| **Beat style** | Flash dims the lights and brightens them on each hit. Swap colors trades the first and second color on each hit, Zoom enlarges the picture by up to 30% on each hit, and Flash and zoom does both Flash and Zoom. No effect on the Spotify visualizer look. | Flash, Swap colors, Zoom, Flash and zoom | Flash |
| **Beat power %** | How strongly a hit shows. Higher makes soft hits show more, up to the full effect; lower keeps every beat gentle. No effect on the Spotify visualizer look. | 25 to 200, step 25 | 100 |
| **Dim between %** | How dark the lights are between hits, with the styles Flash and Flash and zoom only. 0 is no dimming, so Flash then shows nothing, and 100 is black. No effect on the Spotify visualizer look. | 0 to 100, step 5 | 75 |
| **Beat fade (ms)** | How quickly a hit dies away; after this time about a third of it is left. Lower gives short sharp beats, higher gives long soft ones. No effect on the Spotify visualizer look. | 60 to 800, step 20 | 180 |

### Visualizer bars

The lights show the music in Spotify as moving bars, like the display on a stereo. These settings only change the **Spotify visualizer** look.

![The Spotify visualizer look: a row of bars of different heights](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/rgb-visualizer.jpg)

#### Set it up

1. Open the picker, click **SETTINGS**, then **RGB**.
2. Set **Look** to **Spotify visualizer**.
3. Click the **RGB FX** tab and check that **Beat with Spotify** is **ON**.
4. Play a song in the Spotify desktop app.
5. Change the settings under **Visualizer bars** until you like the picture.

#### Use it

* The tallest bar follows the loudness of the music, so the bars stay lively at a low Spotify volume.
* Without music the bars rest as short stubs.

#### Every setting: Visualizer bars

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Number of bars** | How many bars there are. The mod measures 16 bands of sound, so fewer bars combine bands and more bars add in-between steps. | 4 to 32 | 16 |
| **Width %** | How much of its place each bar fills. Lower leaves wider gaps and 100 makes the bars touch. It does not change the Line shape. | 10 to 100, step 5 | 80 |
| **Height %** | How far the loudest bar reaches. 100 uses the whole picture. | 25 to 100, step 5 | 100 |
| **Shape** | Bars are square-ended, Rounded have round ends, Blocks are stacks of small pieces, Dots show only the tip of each bar, and Line joins the tips into one line. The thickness of the line follows Shape size % on the RGB tab. | Bars, Rounded, Blocks, Dots, Line | Bars |
| **Grow from** | Bottom grows upward and Top grows downward. Middle grows both ways from the center line. Left grows to the right and Right grows to the left, with the bars stacked from top to bottom. | Bottom, Top, Middle, Left, Right | Bottom |
| **Bass position** | Start puts the low notes on the left, End on the right, and Middle in the center with the higher notes toward both sides. With Grow from set to Left or Right, Start means the top and End the bottom. | Start, End, Middle | Start |
| **Colors** | Across gives each bar one color, changing from the first theme color to the second across the row. Along each bar fades from the first color at the base to the second at full height, or from the center outward when the bars grow from the middle. | Across, Along each bar | Across |
| **Fall speed** | How fast the bars and the peak marks sink after a loud moment. 1 is slow and smooth, 10 is fast and jumpy. | 1 to 10 | 4 |
| **Peak marks** | Adds a small mark over each bar that stays at its recent high point and sinks slowly. The Line shape has no marks. | ON or OFF | OFF |

### Volume

When you change the Windows volume, the brightness of the lights shows how loud it is: half volume gives half brightness, and mute turns the lights off.

#### Set it up

1. Open the picker, click **SETTINGS**, then **THEME**, and set **Clock, idle screen, popups** to **ON**.
2. Click the **RGB FX** tab and set **Shows the volume** to **ON**.
3. Change the volume and watch the lights.

#### Every setting: Volume

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Shows the volume** | While you change the volume, the lights are as bright as the volume is loud, and off while muted. It needs Follow the theme on the RGB tab and Clock, idle screen, popups on the THEME tab; the Volume popup itself can be off. | ON or OFF | ON |
| **Time (ms)** | How long after the last volume change the normal brightness comes back, in thousandths of a second (1000 is one second). | 300 to 5000, step 100 | 1500 |

### Heat alert

The lights and window borders turn red when the processor (CPU) or the graphics card (GPU) gets too hot.

#### Set it up

1. Open the picker, click **SETTINGS**, then **RGB FX**.
2. Check that **Red when hot** is **ON**. It starts as **OFF**.
3. Set **CPU heat limit** and **GPU heat limit**. If you are not sure, keep the values it starts with.
4. For red window borders too, switch on **Window borders** on the **WINDOWS** tab.

#### Use it

* The warning starts after the temperature has been at or over a limit for two checks in a row, about 5 seconds apart, so a very short spike does not set it off.
* It ends when both temperatures have been more than 8 degrees under their limits for two checks. It also ends if SignalRGB closes or gives no temperature for a minute.
* The **HEALTH** page shows **(HEAT)** in the **SignalRGB** row while the warning is on.

#### Every setting: Heat alert

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Red when hot** | The lights and the window borders turn red while the processor or the graphics card is too hot. It needs Follow the theme on the RGB tab and SignalRGB running, which reads the temperatures; the borders also need Window borders on the WINDOWS tab. | ON or OFF | OFF |
| **CPU heat limit** | The processor temperature in degrees Celsius that starts the warning. Lower warns sooner, higher only when it gets hotter. | 60 to 105 | 90 |
| **GPU heat limit** | The graphics card temperature in degrees Celsius that starts the warning. Lower warns sooner, higher only when it gets hotter. | 60 to 100 | 83 |

### Attention

The lights blink when a window wants you, for example when its taskbar button flashes because of a new message.

#### Set it up

1. Open the picker, click **SETTINGS**, then **WINDOWS**. Switch on **Window borders** and that tab's **Blink on attention**.
2. Click the **RGB FX** tab and set **Blink on attention** to **ON**.

#### Use it

* Switch to the window that wants you and the blinking stops. A window you are already using does not make the lights blink.

#### Every setting: Attention

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Blink on attention** | The lights blink in the two theme colors when a window in the background asks for attention, until you switch to it. It needs Window borders and Blink on attention on the WINDOWS tab. | ON or OFF | ON |
| **Blinks per second** | How many times a second the lights change color while blinking. 1 is calm and 3 is quick; only 3 keeps time with the blinking window border. | 1 to 3 | 3 |

### If it does not work

* **None of these effects work.** Check that SignalRGB is running and that **Follow the theme** on the **RGB** tab is on. Open the **HEALTH** page: the **SignalRGB** row should say **IN SYNC**. If it says **RESTART SIGNALRGB ONCE**, close SignalRGB and start it again.
* **You picked another effect inside SignalRGB.** These features are part of the **Neon Theme** effect. Choose **Neon Theme** in SignalRGB again.
* **The lights never turn red.** The mod reads only the SignalRGB sensors named **CPU Package Temp** and **GPU Core Temperature**. If SignalRGB has no sensor with one of these names, that part never warns.
* **No beat.** Use the Spotify desktop app, not the web player, and check that **Beat with Spotify** is on. Right after SignalRGB starts, wait half a minute.
* **The beat style, power, dim or fade changes nothing.** The **Spotify visualizer** look shows bars instead and does not use these four.
* **The bar settings change nothing.** Set **Look** on the **RGB** tab to **Spotify visualizer**.
* **The volume does not change the brightness.** Check **Clock, idle screen, popups** on the **THEME** tab.
* **The heat warning is not fully red.** A third color stays as it is, and **Rainbow drift** turns the red into other colors. Switch off **Third color on** and set **Rainbow drift** to 0 on the **RGB** tab.
* **The lights do not blink.** Check both switches on the **WINDOWS** tab: **Window borders** and **Blink on attention**.

## 23. LCD

Many liquid coolers have a small screen that SignalRGB can control. This tab puts a neon face on it: a clock, two round gauges, a wide box with more readings, and your own photo, GIF or video. It uses your theme colors.

![The LCD tab with its seven pages and picture thumbnails, and a live view of the cooler screen under it](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-lcd.jpg)

**You need:** a cooler with a screen that SignalRGB controls, SignalRGB running, and **Follow the theme** set to **ON** on the **RGB** tab.

The tab has seven pages: **PICTURES**, **LAYOUT**, **GLOW**, **CLOCK**, **GAUGES**, **BOTTOM PANEL** and **ALERTS**. All changes show within a few seconds, and nothing here needs **RESTART EXPLORER TO APPLY**. While the tab is open, a live view of the cooler screen shows under the picker, or above it when there is too little room below. With two cooler screens, it shows only the first.

A dim setting has nothing to change at the moment, usually because its switch is off. While **Neon face on the screen** is **OFF**, all the settings on the other six pages are dim.

To change a number, click the minus or plus, or click the number and type a new one. To change a text, click it, type and press **Enter**; **Esc** cancels.

### PICTURES page

This page turns the face on and chooses the picture.

#### Set it up

![A photo under the clock on the cooler screen, with gauges and readings at the right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/lcd-photo.jpg)

1. Open the picker, open the **RGB** tab and set **Follow the theme** to **ON**.
2. Open the **LCD** tab. On the **PICTURES** page, set **Neon face on the screen** to **ON**.
3. Wait for **THE NEON FACE IS ON** at the bottom of the tab. If SignalRGB has just started, the line counts down from 90 seconds. Leave SignalRGB open: each restart begins the count again. If the line says **RESTART SIGNALRGB ONCE**, close SignalRGB completely and start it again.

In SignalRGB the face is called **Neon Windows Styler**. The settings of the **LAYOUT**, **GLOW**, **CLOCK**, **GAUGES**, **BOTTOM PANEL** and **ALERTS** pages can be changed there too, and the picker and SignalRGB stay the same. The picture is chosen only in the picker.

To get the earlier face back, set **Neon face on the screen** to **OFF**. Do this while **Follow the theme** is still **ON** and SignalRGB is running. If the earlier face is not known or was deleted, SignalRGB's plain screen shows.

#### Use it

1. Click **OPEN FOLDER**. It opens the folder **Neon Windows Styler** inside your **Pictures** folder.
2. Copy your files into it: PNG, JPG, JPEG, BMP, WebP, GIF, MP4, WebM or MOV.
3. Go back to the picker and click a small picture. This also turns the face on.

The list shows 12 files per page, in name order; turn pages with **<** and **>**. It shows the first 240 files and does not look into folders inside the folder. Small tags mark each **GIF** and **VIDEO**.

**Photos, GIFs and videos.** A still photo is stored inside the face, so it needs no extra permission, and a very large photo is made smaller automatically. GIFs, videos and animated pictures are played by SignalRGB under the face, and SignalRGB must be allowed to read them. A photo larger than 64 MB is handled the same way.

**Allow GIFs and videos.**

1. Click **ALLOW VIDEOS**. The picker hides and SignalRGB opens a folder window.
2. Select the folder **Pictures**, then **Neon Windows Styler**, and confirm.
3. The picker comes back. If it was not there yet, click your GIF or video.

**Which pictures look best.** On a wide screen, the picture's place has a different shape for each **Picture place**:

* **Under the clock**: a wide picture, about 3 wide by 2 high, with the subject in the middle. The top and right edges fade out.
* **Left side**: a square picture, with a dark top where the clock stands.
* **Whole screen**: a very wide picture, about 2.3 wide by 1 high, with a dark top left. Put the subject left of the middle, because the boxes cover most of the right half.

On a square or round screen, use a square picture with a dark top and the subject in the middle. Such a screen shows only the clock, the two temperatures, your text and the picture, without the boxes. The two temperatures there do not change color for a warning. Very flat strip screens are not supported.

#### Every setting: PICTURES

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Neon face on the screen** | **ON** puts the Neon face on every supported cooler screen and keeps the face that was there before. **OFF** brings the earlier face back. It needs **Follow the theme** on the **RGB** tab, so turn this off before you turn that off. | ON or OFF | OFF |
| **Picture, GIF or video** | The photo, GIF or video on the screen. Click a small picture under this row to choose it, or click this row to open the picture folder; the **X** removes it, and a neon sun shows instead. | A file from your picture folder | Empty |

### LAYOUT page

This page places, sizes and darkens the picture and adds your own text.

![A photo filling the whole cooler screen behind the clock and the boxes](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/lcd-full.jpg)

#### Set it up

1. Open the **LCD** tab and then the **LAYOUT** page.
2. Choose **Picture place** and **Picture fit** by clicking them until the live view looks right.
3. Adjust the size and position, and raise **Darken picture %** if text is hard to read.

These settings also work on the neon sun that shows when no picture is chosen.

#### Every setting: Picture

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Picture place** | Where the picture stands on a wide screen. **Under the clock**: the lower left, below the time. **Left side**: the whole left half, with the clock on top of it. **Whole screen**: everything, behind the clock and the boxes. Square and round screens always use the whole screen. | Under the clock, Left side, Whole screen | Under the clock |
| **Picture fit** | **Fill** covers the whole space and cuts off what sticks out. **Show all of it** shows the complete picture, which can leave empty strips at the sides or above and below. | Fill, Show all of it | Fill |
| **Picture size %** | 100 is the normal size. Higher zooms in and cuts off the edges; lower makes the picture smaller, with empty space around it. | 25 to 400, step 5 | 100 |
| **Picture left or right %** | 0 leaves the picture in the middle of its place. A positive number moves it to the right, a negative number to the left. | -100 to 100, step 5 | 0 |
| **Picture up or down %** | 0 leaves the picture in the middle of its place. A positive number moves it down, a negative number up. | -100 to 100, step 5 | 0 |
| **Darken picture %** | 0 leaves the picture as it is; higher makes it darker so that the text reads better. Where the clock lies on the picture, its top is darkened a bit more. | 0 to 90, step 10 | 0 |
| **Picture movement** | Slow movement for a still picture or the neon sun. **None**: it stands still. **Slow zoom**: it grows a little and shrinks again. **Drift**: it glides left and right. **Sway**: it tilts gently both ways. A GIF or video moves by itself, so the row is dim then. | None, Slow zoom, Drift, Sway | None |

#### Every setting: Text

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Text under the picture** | Your own word or two, in capital letters along the bottom left of the screen. Leave it empty for no text. | Any text | Empty |
| **Text size %** | Size of that text: below 100 is smaller, above 100 is larger. The row is dim while there is no text. | 25 to 200, step 5 | 100 |

### GLOW page

This page sets the soft light and the moving lights of the face.

![The face without a picture: a neon sun with a glow, a turning ring and lit boxes](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/lcd-none.jpg)

#### Set it up

1. Open the **LCD** tab and then the **GLOW** page.
2. Switch the lights on or off and watch the live view.

The glow is strongest without a picture. Over a photo it is only a hint, so that the photo stays clear.

#### Every setting: Glow

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Glow** | **ON** shows a soft cloud of light in the theme colors around the neon sun or faintly over your picture. **OFF** removes it. | ON or OFF | ON |
| **Glow strength** | **Low** is a faint light, **Medium** is in between, and **High** is bright. It needs **Glow**. | Low, Medium, High | Medium |
| **Glow breathes** | **ON** lets the light slowly grow and fade. **OFF** keeps it steady. It needs **Glow**. | ON or OFF | ON |
| **Breathes faster under load** | **ON** speeds up the breathing as the two load sensors rise, from one breath in 5 seconds to one in about 1.4 seconds. It needs **Glow**, **Glow breathes** and also **Show load under gauges** on the **GAUGES** page, or it stays slow. | ON or OFF | ON |
| **Glow turns red when hot** | **ON** turns the light orange when a gauge temperature reaches its CPU or GPU warning value and red at its critical value. It needs **Glow** and **Hot temperature colors** on the **ALERTS** page. | ON or OFF | ON |

#### Every setting: Lights

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Spinning ring** | A dashed ring that turns at the bottom left of the screen. | ON or OFF | ON |
| **Light around panels** | A short white streak that runs around the edge of each of the three boxes. | ON or OFF | ON |

### CLOCK page

This page sets the clock and date on the cooler screen. It is separate from the **CLOCK** tab.

#### Set it up

1. Open the **LCD** tab and then its **CLOCK** page.
2. Set **Show clock** to **ON** and choose the look of the time and date.

#### Every setting: Clock

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Show clock** | The time and date at the top left. **OFF** hides both. The picture keeps its place and size. | ON or OFF | ON |
| **Clock size %** | 100 is normal. Above 100 the clock grows to the right and down and can cover the boxes; square and round screens go no larger than 100. | 50 to 200, step 5 | 100 |
| **24-hour clock** | **ON** shows 14:00. **OFF** shows 2:00 with PM beside it. | ON or OFF | OFF |
| **Seconds** | **ON** adds the seconds to the time, in slightly smaller digits. | ON or OFF | OFF |
| **Seconds line** | **ON** draws a bright dot and bar that run along the line under the time once a minute. | ON or OFF | ON |

#### Every setting: Date

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Date** | **ON** shows the date above the time. It needs **Show clock**. | ON or OFF | ON |
| **Date style** | How the date is written; the picker shows today's date in each style. **Weekday month day** uses short English names, **Month/day/year** starts with the month, **Day/month/year** starts with the day, and **Year-month-day** starts with the year. | Weekday month day, Month/day/year, Day/month/year, Year-month-day | Weekday month day |

### GAUGES page

A gauge is a round meter with a number in it. A sensor is one reading of your PC, such as a temperature or a load.

![The GAUGES page with settings for the left and right gauge, and the live view](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-lcd-gauges.jpg)

#### Set it up

1. Open the **LCD** tab and then the **GAUGES** page.
2. Set **Show left gauge** or **Show right gauge** to **ON**.
3. Choose its sensor and type a label that matches it.

#### Use it

![The sensor list with each sensor's name and its reading](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-lcd-sensors.jpg)

1. Click a sensor setting. A list of all sensors that SignalRGB offers opens, with their readings.
2. Turn the pages with **EARLIER**, **MORE** or the mouse wheel.
3. Click a sensor to use it, or click **BACK** to keep the old one.

The same list is used on the **BOTTOM PANEL** page. Which sensors exist depends on your PC and SignalRGB. A sensor does not change its label, so change the label yourself. For a sensor that does not measure temperature, also set **full at** to a value that fits.

#### Every setting: Left gauge

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Show left gauge** | **ON** shows the left round gauge and its box. **OFF** leaves that space empty. | ON or OFF | ON |
| **Left gauge sensor** | What the left gauge measures. Click to choose from the sensors SignalRGB offers, with their readings; **None** shows two dashes. | A sensor from the list | `CPU Package Temp` |
| **Left gauge label** | The title above the left gauge, in capitals. With two or more words, the first one is colored. | Any text | `CPU TEMP` |
| **Left gauge full at** | The reading that lights the whole ring, in the sensor's own unit (°C for temperatures, also when **Fahrenheit** is on). A lower number fills the ring sooner. | 1 to 10000, step 10 | 100 |
| **Left gauge load sensor** | The sensor for the **LOAD** percentage under the left gauge, usually the processor load. It needs **Show load under gauges**. | A sensor from the list | `CPU Load` |

#### Every setting: Both gauges

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Show load under gauges** | **ON** shows a **LOAD** percentage under both gauges. | ON or OFF | ON |
| **Number size %** | Size of the big numbers in both gauges and the bottom box, and of the load numbers. Below 100 is smaller, above 100 is larger. | 50 to 120, step 5 | 100 |

#### Every setting: Right gauge

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Show right gauge** | **ON** shows the right round gauge and its box. **OFF** leaves that space empty. | ON or OFF | ON |
| **Right gauge sensor** | What the right gauge measures. Click to choose from the sensor list; **None** shows two dashes. | A sensor from the list | `GPU Core Temperature` |
| **Right gauge label** | The title above the right gauge, in capitals. With two or more words, the first one is colored. | Any text | `GPU TEMP` |
| **Right gauge full at** | The reading that lights the whole ring, in the sensor's own unit (°C for temperatures, also when **Fahrenheit** is on). A lower number fills the ring sooner. | 1 to 10000, step 10 | 100 |
| **Right gauge load sensor** | The sensor for the **LOAD** percentage under the right gauge, usually the graphics card load. It needs **Show load under gauges**. | A sensor from the list | `GPU Load` |

#### Every setting: Units

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Fahrenheit** | **ON** shows temperatures in °F. The warning, critical and "full at" values are still typed in °C. | ON or OFF | OFF |

### BOTTOM PANEL page

The bottom panel is the wide box under the gauges: a big number, a bar and three small values.

#### Set it up

1. Open the **LCD** tab and then the **BOTTOM PANEL** page.
2. Set **Show bottom panel** to **ON** and choose its sensor from the list.
3. Set **Bottom bar full at** to match the sensor, for example your graphics memory size.
4. For the small values, set **Show extra readouts** to **ON** and choose up to three sensors.

#### Every setting: Bottom panel

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Show bottom panel** | **ON** shows the wide lower box with its big number, bar and three small values. **OFF** removes all of it. | ON or OFF | ON |
| **Bottom panel sensor** | What the big number and the bar measure, for example graphics memory in use. **None** shows two dashes. | A sensor from the list | `GPU VRAM Usage` |
| **Bottom panel label** | The title of the wide box, in capitals. With two or more words, the first one is colored. | Any text | `GPU VRAM` |
| **Bottom bar full at** | The amount that fills the bar: choose the size of your graphics card's memory, from **2 GB**, **3 GB**, **4 GB**, **6 GB**, **8 GB**, **10 GB**, **11 GB**, **12 GB**, **16 GB**, **20 GB**, **24 GB**, **32 GB** or **48 GB**. A sensor that reads in percent fills the bar correctly with any choice. For a sensor that measures neither memory nor percent, choose **100 (Percent)**, so that a reading of 100 fills the bar. | 100 (Percent), 2 GB, 3 GB, 4 GB, 6 GB, 8 GB, 10 GB, 11 GB, 12 GB, 16 GB, 20 GB, 24 GB, 32 GB, 48 GB | 6 GB |

#### Every setting: Extra readouts

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Show extra readouts** | **ON** shows up to three small values under the bar. A value whose sensor does not exist is left out. | ON or OFF | ON |
| **Extra readout 1 sensor** | The sensor of the first small value, at the left. **None** hides it. | A sensor from the list | `CPU Package Power` |
| **Extra readout 1 label** | The short name before the first small value. It may be empty. | Any text | `CPU` |
| **Extra readout 2 sensor** | The sensor of the second small value. **None** hides it. | A sensor from the list | `Board VRM Temp` |
| **Extra readout 2 label** | The short name before the second small value. It may be empty. | Any text | `VRM` |
| **Extra readout 3 sensor** | The sensor of the third small value. A sensor with RPM or pump in its name is checked against the pump alarm. | A sensor from the list | `AIO Pump RPM` |
| **Extra readout 3 label** | The short name before the third small value. It may be empty. | Any text | `PUMP` |

### ALERTS page

This page sets when parts of the face turn orange for a warning or red for critical.

#### Set it up

![The cooler face twice: orange temperature gauges at the warning level, red ones at the critical level](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/lcd-alerts.jpg)

1. Open the **LCD** tab and then the **ALERTS** page.
2. Switch the colors on and type the limits that suit your hardware.

#### Every setting: Gauges

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Hot temperature colors** | **ON** turns a hot gauge orange at its warning value and red at its critical value, where its box also blinks. The name of the sensor decides which values count. A sensor with GPU in its name uses the GPU values, for example GPU Hot Spot. Every other sensor uses the CPU values, also a temperature that is neither CPU nor GPU. This also covers small temperature values that are not named VRM. These values only color the cooler screen. The heat limits on the **RGB FX** tab are separate and are for the PC lights. | ON or OFF | ON |
| **CPU warning at °C** | The temperature at which the orange warning starts for the CPU and every sensor without GPU in its name. A lower number warns sooner. | 40 to 110, step 5 | 75 |
| **CPU critical at °C** | The temperature at which the red, blinking alarm starts for those sensors. If it is set below the CPU warning value, the warning value is used for both. | 40 to 110, step 5 | 85 |
| **GPU warning at °C** | The temperature at which the orange warning starts for a sensor with GPU in its name. It starts with your CPU warning value. | 40 to 110, step 5 | 75 |
| **GPU critical at °C** | The temperature at which the red, blinking alarm starts for a sensor with GPU in its name. It starts with your CPU critical value. If it is set below the GPU warning value, the warning value is used for both. | 40 to 110, step 5 | 85 |

#### Every setting: Bottom bar

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Bottom bar colors when high** | **ON** turns the bottom box orange and then red as the bar gets full. | ON or OFF | ON |
| **Bottom bar warning at %** | How full the bar must be, in percent, for the orange warning. | 50 to 100, step 5 | 80 |
| **Bottom bar critical at %** | How full the bar must be, in percent, for red and blinking. A value below the warning value counts as the warning value. | 50 to 100, step 5 | 90 |

#### Every setting: Extra readouts

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **VRM warning at °C** | Orange from this temperature for a small value whose sensor has VRM in its name. VRM means the parts of the mainboard that feed the processor. | 40 to 120, step 5 | 70 |
| **VRM critical at °C** | Red and blinking from this temperature for that VRM value. A value below the warning value counts as the warning value. | 40 to 120, step 5 | 75 |
| **Pump alarm below RPM** | A small value with RPM or pump in its sensor name turns red and blinks when it reads less than this. 0 turns the alarm off; RPM means turns per minute. | 0 to 5000, step 100 | 500 |

### If it does not work

The line at the bottom of the tab says what is going on.

* **THE NEON FACE IS ON.** All is well.
* **TURN ON THE NEON FACE TO USE THESE.** Set **Neon face on the screen** to **ON** on the **PICTURES** page.
* **TURN ON FOLLOW THE THEME ON THE RGB TAB.** Set **Follow the theme** to **ON** there.
* **SIGNALRGB IS NOT RUNNING.** Start SignalRGB.
* **SIGNALRGB IS STARTING, LEAVE IT OPEN.** SignalRGB has just started. The number is the seconds left. A restart of SignalRGB begins the wait again.
* **WAITING FOR SIGNALRGB.** The face shows in a few seconds.
* **SIGNALRGB NOT REACHED.** The mod could not talk to SignalRGB or change the screen. It tries again by itself; if the line stays, close SignalRGB completely and start it again.
* **RESTART SIGNALRGB ONCE.** SignalRGB finds a new face only when it starts. Close it completely and start it again.
* **NO COOLER SCREEN FOUND.** SignalRGB reports no usable screen. Check that SignalRGB shows your cooler's screen and that the screen is turned on there.
* **PICTURE NOT FOUND.** The chosen file was moved, deleted or cannot be read. Choose a picture again.
* **CLICK ALLOW VIDEOS AND SELECT THE FOLDER: PICTURES, NEON WINDOWS STYLER.** SignalRGB refused the GIF or video. Follow the steps under **Allow GIFs and videos** above.
* **FACE NOT SAVED.** The face file could not be written, or the video was too much for the memory. Choose a smaller file, or choose the file again.
* **WAITING FOR SIGNALRGB in the sensor list.** The list is empty so far. Check that SignalRGB is running and open the list again.
* **The face is not on the screen, although the line says it is on.** You may have picked another face in SignalRGB since. Set **Neon face on the screen** to **OFF** and then **ON**.
* **A gauge shows two dashes.** Its sensor is **None** or does not exist. Choose another one.
* **A small value is missing.** Its sensor does not exist on your PC. Choose another one.

## 24. Things without a setting
These things happen by themselves and have no switch of their own.

* **Theme name:** when you change the theme with the keys, a tile or the color wheel, its name shows for about 1.5 seconds near the bottom of the main screen.
* **Live changes:** all parts of the mod watch the picker. Most changes show without a restart.
* **Retry:** a part on the HEALTH page that failed to start is tried again each time a setting changes.
* **The picker remembers:** its place on the screen, and while the mod keeps running, the last tab you opened. After a visit to HEALTH, **SETTINGS** starts at **THEME**.

## 25. The setting that is only in Windhawk
One switch is not in the picker: **Theme hotkeys switch the color theme**. It is on at the start.

| Value | What happens |
|---|---|
| On | The theme switch keys change the theme, and the picker keys open the picker. |
| Off | Both keys stop working, and you cannot open the picker. The keys of the launcher wheel and the sound switcher still work. |

It is not in the picker because turning it off there would close the picker for good. You could not turn it on again from the picker.

While it is off, your other settings stay as they are. You change them on Windhawk's **Settings** tab, including **Color theme**.

### Reach the Settings tab
1. Open **Windhawk**.
2. Find **Neon Windows Styler v2** and click **Details**.
3. Click the **Settings** tab.
4. Find **Theme hotkeys switch the color theme** in the color settings at the top.
5. Change it and click **Save settings**.

## 26. All hotkeys and mouse actions

The keys below are the ones the mod starts with. A feature must be on for its keys and mouse actions to work. **None** in the last column means you cannot change it.

To type your own keys, use **Ctrl**, **Alt**, **Shift** or **Win**, then a letter, a digit or **F1** to **F24**. An example is `Ctrl+Alt+P`.

### Everywhere

| Press | What happens | Changed on |
|---|---|---|
| **Ctrl+Win+Alt+P** | Opens the theme picker, or brings it to the front. | **PICKER** tab |
| **Ctrl+Alt+P** | Goes to the next starred theme. With no star, goes to the next theme. | **PICKER** tab |
| Hold the mouse **Back** side button | Opens the launcher wheel after a short moment, or at once when you move the mouse. A short click still goes back. It does not open over a fullscreen program. | **START** tab |
| Hold **Ctrl+Alt+Z** | Opens the launcher wheel. | **START** tab |
| **Ctrl+Alt+S** | Switches to the next sound device. | **POPUPS** tab |
| Volume up, volume down and mute keys | Change the volume and show the neon volume popup. | **POPUPS** tab |
| **Caps Lock**, **Num Lock**, **Scroll Lock** | Show a popup with the new state. | **POPUPS** tab |

The two theme picker hotkeys also need the switch that is only in Windhawk. See the chapter about that setting.

### In the launcher wheel

| Do this | What happens | Changed on |
|---|---|---|
| Point at an app and let go | Starts the app, or brings its last window to the front. | **START** tab |
| Point at a running app, move further out to a window, let go | Brings that window to the front. **New window** starts another one. | **START** tab |
| Point at **Tools**, move further out, let go | Screenshot, Calculator, Quick note, or a timer of 5, 15 or 30 minutes. While a timer runs, **Stop timer** is there. | **START** tab |
| Let go in the middle, or press **Esc** | Closes the wheel and does nothing. | None |

### Windows

| Do this | What happens | Changed on |
|---|---|---|
| Hold **Shift** while you drag a window | Shows the snap zones. Let go of the mouse button over a zone to drop the window into it. | None |
| Hold **Shift**, press the left mouse button inside a window, move | Moves the window from any point inside it. | **WINDOWS** tab |
| Press **Esc** during that drag | Puts the window back where it was. | None |
| Hold the key and the left button still for one second, then drag | The program gets a normal drag, for example to select text. | None |

If you swapped your mouse buttons in Windows, drag from anywhere uses the right button.

### Taskbar

| Do this | What happens | Changed on |
|---|---|---|
| Move the mouse along the icons | The icons grow near the mouse. | **DOCK** tab |
| Middle-click an app's button | Ends the program, if **End task** is on in Windows (**Settings**, **System**, **For developers**). Unsaved work is lost. Steam is asked to close instead. | **TASKBAR** tab |
| Right-click an app's button | The menu has **Run as administrator**. | **TASKBAR** tab |
| Rest the mouse in the tray corner while a window covers it | Shows the hidden tray and clock. This is for **Apps beside the dock**. | **TASKBAR** tab |

### On the desktop

| Do this | What happens | Changed on |
|---|---|---|
| Drag the desktop clock | Moves it. **Drag to move** must be on and **Back to start** off. | **CLOCK** tab |
| Drag the now-playing card | Moves it. **Drag to move** must be on and **Back to start** off. | **MUSIC** tab |
| Click a button of the now-playing card | Previous song, play or pause, next song. | **MUSIC** tab |
| Drag the visualizer | Moves it. **Drag to move** must be on and **Back to start** off. | **MUSIC** tab |
| Click the Recycle Bin button | Opens the Recycle Bin. | **DESKTOP** tab |
| Right-click the Recycle Bin button | Empties the bin after Windows asks you. | **DESKTOP** tab |
| Click shut down or restart | Shuts down or restarts. With **Click twice** on, click a second time after a short pause, within 3 seconds. | **DESKTOP** tab |
| Drag a power button | Moves the buttons while **Drag to move** is on. They do not click then. | **DESKTOP** tab |
| Click the minus on a download card | Shrinks the cards to a small pill. Click the pill to bring them back. | **POPUPS** tab |
| Click a download card | Opens Steam's download page or your Downloads folder. A card marked **DONE** shows the file. | **POPUPS** tab |
| Click the Windows notice of a finished download | Shows the file. | **POPUPS** tab |
| Move the mouse or press a key on the idle screen | Leaves the idle screen. | **IDLE + INTRO** tab |
| Press a key or click during the boot intro | Skips it. Moving the mouse does not. | **IDLE + INTRO** tab |

### In the theme picker

| Do this | What happens |
|---|---|
| Click a theme tile | Uses that theme. |
| Click the star on a theme tile | Makes the theme a favorite, or removes it. The **CUSTOM** tile has no star. |
| Click the X on a tile of **MY THEMES**, two times | Deletes that saved theme. |
| Turn the mouse wheel on **MY THEMES** | Turns the page. |
| Drag the top of the picker | Moves it. It opens there next time. |
| Click the **X** in the corner | Closes it. |
| Press **Esc** | Goes one page back. While you type, it cancels the typing. |
| Click a number and type | Sets that number after a short pause, or at once with **Enter**. |
| Type in the list of wheel apps | Searches. **Backspace** deletes a letter. **Esc** clears the search. |
| Type on the **SEARCH** page | Finds settings. **Enter** opens the first one. **Esc** empties the text. |
| Turn the mouse wheel in a long list or in the search results | Goes to the next or previous page. |
| Click or drag on the color wheel and the bar | Picks your own color. |

## 27. Troubleshooting

Problems with one feature are at the end of that tab's chapter. Start with the **HEALTH** page: open the picker and click **HEALTH**. The chapter about that page explains every row.

| What you see | Why | What to do |
|---|---|---|
| Nothing changed after the install. | Explorer has not loaded the mod yet, or Windhawk could not get the Windows symbols it needs. It downloads them from the internet. | Connect to the internet and restart the PC. Check that the mod is on in Windhawk. |
| The picker does not open. | The switch **Theme hotkeys switch the color theme** is off, another program uses the keys, or the mod is off. | In Windhawk, turn the mod on, open its **Settings** tab and turn that switch on. If it is on, type other keys in **Theme picker keys** on the same tab. |
| A hotkey does nothing, and **HEALTH** says **TAKEN BY ANOTHER APP**. | Another program already uses these keys. | Type other keys. The table of hotkeys shows which tab. |
| **HEALTH** says **OFF** for a part. | Its switch is off. | Turn it on. |
| **HEALTH** says **FAILED TO START** for a part. | The part is on but did not start. | Turn it off and on again. If that does not help, restart the PC and read the mod's log in Windhawk. |
| The taskbar, Start or File Explorer looks wrong. | **HEALTH** cannot check these three. Another mod may change the same thing, or a Windows update changed them. | Turn off the mods listed in the install chapter. Restart the PC while online. Read the mod's log in Windhawk. |
| A new setting does not show. | Some looks change only after Explorer restarts. | Click **RESTART EXPLORER TO APPLY** if it shows. Otherwise restart the PC. |
| A setting is dim. | It cannot change anything right now. | Turn on the switch it depends on. To change the two color rows, set **Theme** to **Custom**. |
| The clock, popups, snap zones and hotkeys all stopped at once. | These run through Windhawk. | Check that Windhawk is running. Restart the PC. |
| The lights or the cooler screen do not follow. | SignalRGB is not running, or has not loaded the mod's files yet. | Start SignalRGB, or close and open it once. |
| SignalRGB restarts by itself every few hours. | The install kit adds a script that restarts it every 3 hours and when it stops answering. | This is expected. To stop it, delete the task **Neon Theme RGB sync** in Windows Task Scheduler and restart the PC. The script also rebuilds blank cooler faces, so that stops too. |

### Programs that run as administrator

Windows does not let the mod touch the windows of a program that was started as administrator. So snap zones, **Drag from anywhere** and the free space beside the taskbar icons (**Apps beside the dock**) ignore these windows. The title bar still moves them as usual.

They do work in **Argus** (a task manager) and in Windhawk's own window.

To add another program:

1. Open **Windhawk** and open this mod with **Details**.
2. Click the **Advanced** tab.
3. In **Custom process inclusion list**, add the file name of the program, such as `program.exe`.
4. Save, then close the program and start it again.

Or start the program without administrator rights. A few programs, such as the Claude app, do not let Windhawk in. For them this is the only way.

* The mod is then also loaded inside that program. If the program misbehaves, take its name off the list.
* Do not add games that have anti-cheat protection.

## 28. Questions and answers

**Does it slow the PC down?**
The mod does some work all the time, such as drawing the desktop parts you turn on. A desktop part that is off is not started. If your PC feels slower, turn off what you do not use. The visualizer, glow and light effects are good ones to try first.

**What happens in games?**
Game mode can hide the desktop clock, power buttons, window borders, visualizer and now-playing card. See the **GAME** tab. Download cards hide over fullscreen games and videos. The mouse button of the launcher wheel keeps its own job in fullscreen, but the wheel's hotkey still opens the wheel. Drag from anywhere leaves a window that fills the screen alone. The mod's code is not loaded into games.

**Does it work with several monitors?**
Yes. The desktop clock, idle screen, volume popup, visualizer, now-playing card and boot intro each have a **Monitor** setting. Snap zones can be different on each of up to three screens. Download cards are on the main screen.

**Does it send data anywhere?**
The mod's own network requests go only to SignalRGB on your own PC. Once a day it also asks GitHub for the newest version number, and it sends nothing about you or your PC. **Look for updates** on the UPDATES page turns that off. Windhawk itself downloads Windows symbols from the internet.

**Does it change Windows files?**
No. It changes Windows' programs only while they run, and it keeps its settings in Windhawk. Turn the mod off and restart the PC to get the normal look back. The install kit also adds a cursor scheme, listed under **Remove** below.

**Which other programs does it change?**
Only Windows' own parts, Windhawk's window, the task manager Argus, if you have it, and any program that you add yourself (see **Programs that run as administrator**). It can also control SignalRGB, when you turn that on.

**Do I need SignalRGB or a cooler with a screen?**
No. Only the **RGB**, **RGB FX** and **LCD** tabs need them.

## 29. Back up, update and remove

### Back up and restore

**BACKUP** and **RESTORE** are on the **HEALTH** page of the picker. The HEALTH chapter explains both, step by step.

### Update

From version 2.24.0 the mod updates itself: see the UPDATES page chapter.

Versions before 2.24.0 need the newer install kit once. The kit also brings new cursors, pictures and SignalRGB helper files, which the update in the picker leaves alone.

1. Open the picker, click **HEALTH**, then **BACKUP**.
2. Run **Neon Setup** from the new kit, as in the install chapter.
3. Restart the PC.
4. If you use SignalRGB, close and open it once.

The installer keeps your settings and your theme. It adds only the settings that are new, and it selects the kit's cursor scheme again. The backup of step 1 is for safety: if something is not as before, click **RESTORE** on the **HEALTH** page.

### Remove

1. Open Windows **Settings** > **Apps** > **Installed apps**.
2. Find **Neon Windows Styler**, click the three dots, then **Uninstall**.
3. Windows asks for permission. Choose **Yes**.
4. Type **Y** and press **Enter**.
5. Wait for the line that starts with `Done.`, then restart the PC.

**Neon Uninstall** in the kit folder does the same. Its icon is a red cross. If Windows says **Windows protected your PC**, click **More info**, then **Run anyway**. If **Neon Windows Styler** is not in the list, run **Neon Uninstall** from the newest kit.

Do not install again before the restart.

| What | What happens to it |
|---|---|
| The mod, its settings, the updater's notes and the downloaded updates | Removed |
| The neon cursors | Removed. The pointer you had before comes back. |
| The lights effect, its macros, the cooler face and the helper task | Removed. SignalRGB goes back to the effect you used before. |
| The eight sounds of the mod and the shortcuts in `Documents\Neon Windows Styler` | Removed |
| Your own pictures and videos for the cooler, your own sounds, your settings backups and your profiles | Moved to the folder **Neon Windows Styler - your files** on your desktop |
| Windhawk | Removed only if Neon Setup installed it and no other mod is in it. Otherwise it stays. |
| Your other mods, SignalRGB and your other effects | They stay as they are. SignalRGB closes until you restart. |

Windows, Windhawk and SignalRGB keep their own history, such as recently opened folders and log files. The name can still appear there, but nothing of the mod runs any more.

## 30. What's new

### 2.26.26
* **Updates:** one click on **UPDATE TO** now always brings the newest version. Before, it could install an older one first.

### 2.26.25
* **Your own pictures:** the new page **FIX THE SCAN** lets you paint over what the scan got wrong, such as sky, water or lights. The movement changes at once.
* **Learning:** the mod uses your marks as examples and gets better at new pictures that look alike. Everything stays on your PC.
* **SYNTHWAVE:** the rain runs down every window now, to the end of the hall and under the pinball machine.

### 2.26.24
* **Themes:** a theme can have its own look. Set up the style of your lights, clock, visualizer, taskbar and cooler screen, and click **REMEMBER LOOK FOR** on the **THEME** tab. The look then comes and goes with that theme.
* **Profiles:** they are on the **HEALTH** page now, with the names **PROFILE 1** to **PROFILE 4**. Your own names and saved profiles stay.

### 2.26.23
* **My themes:** a new button, **CREATE NEW THEME**, opens the color wheel, where you choose two colors and save them as a theme.

### 2.26.22
* **Themes:** the picker opens on a new page, **FAVORITES**, once you have starred a theme. It shows only your starred themes. **ALL THEMES** and **MY THEMES** open the others, and **RESET** takes all stars away.
* **Themes:** the first tile always says **CUSTOM**. A tile of its own, after the ready themes, shows the saved theme you used last. One click brings it back.
* **Wallpaper:** the files that describe the movement of your pictures no longer show in the folder, also when File Explorer shows hidden files.

### 2.26.21
* **Wallpaper** and **My themes:** a click on **SURE?** deletes now. Before, only a second click on the small X did.

### 2.26.20
* **Wallpaper:** your own pictures come alive. The mod looks at each one once and moves the sky, water, mist, lamps and fire it finds. The row **MOVES IN IT** turns each of them on or off.
* **Wallpaper:** **ADD PICTURES** adds your own pictures, and you can drop picture files on the page. An **X** on a picture moves it to the Recycle Bin.
* **Wallpaper:** the folder holds only your own pictures now. The theme pictures have moved to the mod's own folder, where they cannot be deleted while the mod runs.

### 2.26.19
* **Themes:** **CUSTOM** opens a page of its own, and **MY THEMES** there keeps all your saved themes, each with a star and an X. Save as many as you like: when a page is full, buttons turn the pages. **CUSTOM** itself has no star any more.
* **Themes:** the color rows on the **THEME** tab show the real colors of the theme in use.
* **Themes:** **Theme**, **Day theme** and **Night theme** open a page with all themes, instead of one more click for each.
* **Wallpaper:** it has its own tab now, **WALLPAPER**.
* **RGB:** **Look** opens a page with a picture of each look.
* **LCD:** the CPU and the GPU have their own warning and critical temperatures. The GPU starts with the values you had.

### 2.26.18
* **Themes:** **Vaporwave** is hot pink and gold now, like its picture.
* **Themes:** deleting a saved theme that is in use brings your own two **CUSTOM** colors back.
* **Wallpaper:** new pictures: a glowing ice cave for **Ice**, an arcade in the rain for **Synthwave**, an icebreaker for **Arctic** and a sharper valley for **Sakura**.
* **Wallpaper:** a picture file made by somebody else can no longer make the screen flash at normal speed and strength.

### 2.26.17
* **Themes:** save your two custom colors as a theme of your own. Click **CUSTOM**, then **SAVE AS THEME**, and type a name. Up to eight fit.
* **Wallpaper:** the pictures of **Ice**, **Synthwave**, **Arctic**, **Sakura** and **Vaporwave** are sharper.
* **Wallpaper:** the street of **Miami Nights** moves calmly and without dark spots, the city lights of **Taillight** glow, haze drifts over the moon of **Night Vision**, and **Royal** has a clearer moon.

### 2.26.16
* **Wallpaper:** the blue lamp in the **Police** picture stays blue when it dims.

### 2.26.15
* **Wallpaper:** every theme has its own picture now, and all of them are alive: lava runs, water glitters, smoke and clouds drift, lamps flicker.
* **Wallpaper:** turn the movement on or off for each screen, with **MOVES** and **STILL** on the wallpaper page.
* **Wallpaper:** two new movements: **Embers**, and **Auto**, the one made for the picture.
* **Themes:** a new theme, **Miami Nights**, in hot pink and cyan.

### 2.26.14
* **Wallpaper:** a new movement, **Petals**: cherry blossom drifts across the picture, with a gust of wind every half minute. A picture of your own for the **SAKURA** theme has it from the start.

### 2.26.13
* **Wallpaper:** the pictures move: rain, light trails, fireflies, snow, a neon grid or bubbles. Each theme picture has its own movement, and you can choose one for each of your pictures on the wallpaper page. Strength, speed and the pauses are on the **DESKTOP** tab.
* **Wallpaper:** the mod downloads the pictures of six themes by itself: NEON, TAILLIGHT, NIGHT VISION, ICE, SYNTHWAVE and TOXIC.
* **Mouse pointers:** choose between your own pointers, a new set in the theme's colors and the ones of Windows.
* **Picker:** the settings tabs have a new order, so that the settings that work together are on the same tab.

### 2.26.12
* **Wallpaper:** the **WINDOWS BACKGROUND** tile shows your real background instead of an empty page.
* **First-start setup:** a part that you only looked at stays off, also when you close the picker with the X.

### 2.26.11
* **Styles:** a click on the clock style, the boot intro style, the visualizer style or the taskbar style opens a page with a picture of each one, in your theme's colors. One click chooses it.
* **Wallpaper:** you can give each theme your own picture, with **USE FOR** on the wallpaper page.
* **Wallpaper:** the page shows your real Windows background, and the screens are in order.

### 2.26.10
* **Wallpaper:** each screen can show one of your own pictures or the picture of the theme. The switch is on the **DESKTOP** tab, under **Wallpaper**. Your Windows background is not changed, and it shows while a theme has no picture yet.

### 2.26.9
- **Updates:** the switch **Also test versions** is now called **Get beta versions (may be unstable)**. Your choice stays.
- **Windhawk:** the mod's own settings page in Windhawk reads its list of settings again.

### 2.26.8
- **Taskbar styles:** the tile of the active app is whole again. In Capsule, Tube, Hexagon and Shelf its right side was cut off on a larger taskbar.
- **Taskbar styles:** the faint line beside an app with several windows is gone.

### 2.26.6

* **Capsule taskbar:** closing a program no longer moves the bar to the right.

### 2.26.5

* The lists of apps show the right icon for every app. Some, such as 7-Zip, had a blank one.
* A sound that you add twice is no longer copied twice.

### 2.26.4

* **Sounds for the boot intro:** eight sounds come with the mod. **Sound file** opens a page where a click plays one, and your own sounds go into `Music\Neon Windows Styler`.
* **Programs left alone**, **Always a game** and **Never a game** show all your apps with icons and a search, as **Wheel apps** does.
* **FIND IN FILE EXPLORER** adds a program that is not in the list and keeps a shortcut to it in `Documents\Neon Windows Styler`.

### 2.26.3

* **Lists instead of typing:** **Sound devices** shows your devices, and **Programs left alone**, **Always a game** and **Never a game** show your open programs. Turn each one on or off.
* **Sound file** opens a window to choose the file, and says when the file is gone.
* **Colors** open the color wheel. You can still type a code there, and a wrong one is no longer taken.
* A dim row says which switch it needs, and the **Classic look** parts no longer say ON while **Classic look** is OFF.

### 2.26.2

* The taskbar no longer flickers when you change a setting that has nothing to do with its look.
* **Slide-in** no longer cuts off the end of the taskbar when you switch it on.

### 2.26.1

* The sensor list for the cooler screen shows pump and fan speeds in RPM, no longer in °C.

### 2.26.0

* **First-start setup:** choose the styles, positions and fonts right there, and see the clock and the visualizer change. At the end it offers to restart the PC. See the theme picker chapter.
* **Flip cards** really flip when the time changes.
* **Font lists:** **Font** and **Weekday font** open a list of your installed fonts.
* **Wheel apps** can be emptied; the pinned apps no longer come back by themselves.
* The **LCD** tab counts down while SignalRGB starts.
* **Snap zones** have their own page: pick a ready layout for each screen, or drag, split and remove zones. See the **WINDOWS** tab.
* **Administrator windows:** snap zones, drag from anywhere and the space beside the dock can now work in programs that run as administrator. You add such a program yourself. See Troubleshooting.
* A number that you type takes effect one second after you stop typing.
* The cooler screen no longer stays black after SignalRGB starts.
* The icons and the clock in the tray have the two theme colors. Icons that a program draws itself keep their own colors.

### 2.25.1

* The install and remove chapters describe the new Neon Setup and the entry in Windows' installed apps.

### 2.25.0

* **Eight new clock styles:** Analog, Rings, Stacked, Neon tube, Digital, Flip cards, One line and Words, for the desktop clock and the idle screen. See **Clock style** in the CLOCK chapter.
* **Random theme:** a tile in the theme grid picks a theme for you.

### 2.24.0

* **Updates in the picker:** the grid shows your version at the bottom right. When a newer one is ready, the mod tells you what is new and installs it after one click. See the UPDATES page chapter.
* **Go back:** one button brings back the version before, and the mod does it by itself when a new version does not start.
* **Report a problem:** opens a page on GitHub with your version filled in.

### 2.23.0

* **Scale together:** **Height** now sets the app icons, the tray icons and the clock as well, in the same proportions in every taskbar style. It is **ON** at first. To choose the sizes yourself again, set **Scale together** to **OFF** on the **TASKBAR** tab under **Size**.
* **Taskbar at the left or right:** **Height** now sets its width, from 48 up. Before, Windows kept it at 48 and cut off larger icons.
* **TASKBAR tab:** the clock size and the tray icon sizes now stand under **Size**, with the other sizes.

### 2.22.3

* **Taskbar at the left or right:** an icon that grows under the mouse stays whole inside the taskbar. Its hop, **Launch jump** and **Dance to music** now go up instead of sideways.
* **Position in the Windows settings:** when you pick one there and then set **Position** to **As in Windows**, the taskbar no longer comes up empty.
* **Full taskbar:** the running light and the glow now go around the **...** button, Search and Task view as well.
* **Clock at the left or right:** a time such as 10:05 stays on one line.
* **Taskbar clock:** on a low taskbar, such as at the default height of 48, the clock is no longer cut off. It gets smaller to fit.

### 2.22.2

* **Islands and Neon tube at the left or right:** the line that marks running apps now lies on the edge of the icon with a dark rim, so you can see it clearly.

### 2.22.1

* **Taskbar at the left or right:** the line that marks running apps now stands upright beside the icon. Before, it lay half hidden behind the icon.

### 2.22.0

* **Taskbar animations:** eight new switches on the **DOCK** tab. All are off at first.
* **Desktop visualizer:** it now rests on the desktop in silence. Only game mode takes it away.
* **Drag to move** replaces **Lock position** for the desktop clock, visualizer and now-playing card. It is off at first, so turn it on to move them.
* **Hidden icon size:** the size of the icons in the popup of hidden tray icons. See the **TASKBAR** tab.

### 2.21.0

* **Taskbar style:** nine new shapes for the neon taskbar.
* **Position** and **Monitors:** put the taskbar on any edge, and choose which monitors have one.
* **Apps beside the dock** now works on every edge and every monitor.
* **Taskbar at the top** is gone. The dock effect finds the edge itself.

See the **TASKBAR** tab.

### 2.20.0

* **Classic look:** the shine and shapes of Windows 7 in the colors of your theme: right-click menus, taskbar, Start button, Start menu, app windows and notifications. It is off at first, and each part has its own switch. See the **THEME** tab.
* **Font** moved from the **TASKBAR** tab to the **COLORS** tab.

### 2.19.0

* **First-start setup:** a few questions the first time the mod runs. See the theme picker chapter.
* **Search:** type a word to find any setting. See the theme picker chapter.
* **Profiles:** save up to four whole setups and bring them back with a click. See the HEALTH page chapter.
* **Themes by time of day:** one theme for the day and one for the night. It is off at first. See the **THEME** tab.
* **Now-playing card:** the song, artist and cover on the desktop, with buttons. It is off at first. See the **MUSIC** tab.
* **MUSIC tab:** the visualizer moved here from the **SOUND** tab.
* **HEALTH page:** it now shows every part of the mod.
* After you turned a part on or off that needs a new Explorer, other changes from the picker now show at once again.
* Two sound outputs on the same hardware can be told apart in **Sound devices**.
* **Run as administrator** is placed above **End task** in every Windows language, and above **End all tasks** too.
* The lights and borders no longer blink on when a window that asked for attention has been closed.

### 2.18.1

* This page is now a complete guide: installation, every tab in the order of the picker, and every setting with its values and start value.
* The **-** and **+** buttons of nine settings now stop at the limits the mod really uses.
* The sample of the numeric date in the picker shows the same leading zeros as the clock.
* The lists of games and of programs that are not games also take screen saver files (`.scr`).

### 2.18.0

* **Apps beside the dock:** windows left and right of the taskbar icons reach the bottom of the screen. A window behind the icons still stops above them. The tray and clock hide only while a window covers their corner, and show again while the mouse rests there. It is off at first. See the **TASKBAR** tab.
* **Drag from anywhere:** hold **Shift** and drag a window from any point inside it. Snap zones are also faster. See the **WINDOWS** tab. Turn off the separate AltDrag mod first.
* Drag from anywhere and snap zones also work on the windows of Argus and of Windhawk.
* **Start menu size:** your own width and height for Start and search, and how many pinned apps show. See the **START** tab.
* **Desktop visualizer:** moving shapes that follow your PC's sound, in eight styles. You can move it and lock its position. See the **MUSIC** tab.

### Earlier versions

* **2.17.0:** the task manager Argus gets your theme.
* **2.16.0:** choose the launcher wheel's apps from a list with icons. Store apps show their open windows on the wheel.
* **2.15.0:** the wheel opens with a held mouse button, and shows open windows and tools.
* **2.14.1:** the desktop clock and the idle screen share one set of clock settings. **Boot intro** moved to the **IDLE** tab.
* **2.14.0:** every tab has titled columns. Date styles show today's date.
* **2.13.0:** every cooler screen setting is in the picker, with a picture folder. You can click a number to type it.
* **2.12.1:** every cooler screen option changes the screen, and no picker click is missed.
* **2.12.0:** you can drag the picker, and it opens where you left it.
* **2.11.0:** your own picture, GIF or video on the cooler screen.
* **2.10.0:** a live view of the lights in the picker.
* **2.9.0:** every option of the SignalRGB effect is in the picker.
* **2.8.0:** 32 new light effect options.
* **2.7.0:** the lights can show Spotify's sound as bars.
* **2.6.0:** the lights beat to Spotify's bass.
* **2.5.0:** download cards, middle-click to end task, more light looks and a glow beat.
* **2.4.0:** light brightness follows the volume, and a boot intro.
* **2.3.0:** the theme picker, the launcher wheel, game mode, the **HEALTH** page, and backup and restore.

## 31. Credits

Neon Windows Styler is by BoostdSierra. The source code is published under the GNU General Public License v3.0.

* The styling engines come from mods by **m417z**: Windows 11 Taskbar Styler, Windows 11 Start Menu Styler and Windows 11 File Explorer Styler, among others.
* The taskbar size and tray icon code comes from mods by **m417z**: https://github.com/m417z/my-windhawk-mods
* The Start menu size comes from the Start Menu Size mod by **m417z**.
* The full classic right-click menu comes from the "Classic context menu on Windows 11" mod by **m417z** (MIT).
* The plain menus without the shell's own drawing come from the "Disable Immersive Context Menus" mod by **ItsProfessional** (MIT).
* Following a menu while it is open, and leaving it to Windows when needed, comes from the "Explorer Translucent Menus" mod by **alkali210** (GPL-3.0-or-later).
* The classic taskbar buttons with titles come from the "Taskbar Labels for Windows 11" mod by **m417z** (GPL-3.0).
* Moving the taskbar to another edge comes from the "Taskbar on top" mod by **m417z** (GPL-3.0).
* Taking the taskbar off single monitors comes from the "Taskbar Disable Per Monitor" mod by **eprilx** (GPL-3.0).
* Drag from anywhere uses the idea and lessons of the AltDrag mod by **m417z**.
* The jump list plumbing is based on "Taskbar Jump List Volume Control" by **Ara**: https://github.com/ara-hwang/windhawk-taskbar-jump-list-volume-control
* Some window effects in the styling code are based on the Translucent Windows mod.
* The blur background code comes from TranslucentTB.
