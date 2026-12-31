# Neon Windows Styler

Neon Windows Styler makes Windows 11 look dark, with glowing neon edges in two colors. It also adds handy things, such as a big clock on the desktop and a round menu for your apps. You change almost everything in one window. You never have to type any code.

![Desktop with a large clock in the middle, taskbar icons centered at the bottom, and three round power buttons at the bottom right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/desktop.jpg)

### How it all fits together

Think of a TV. **Windhawk** is the power plug. **The mod** is the TV. **The picker** is the remote control in your hand. **SignalRGB** is a second box that you only need for lights.

![How the parts work together: Windhawk runs the mod, you use the picker to tell the mod what you want, and the mod changes the desktop, the taskbar and windows, and through SignalRGB the lights and the cooler screen](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/how-it-works.jpg)

| Part | What it is | Do you need it? |
|---|---|---|
| **Windhawk** | A free program that runs the mod. After the install you hardly ever open it. | Yes. Neon Setup installs it for you. |
| **Neon Windows Styler** | The mod. It draws the neon look, the clock, the popups and all the rest. It has no icon. It just works in the background. | Yes. This is what you install. |
| **The picker** | The neon window of the mod. Here you choose colors and turn things on or off. | It comes with the mod. |
| **SignalRGB** | A separate free program for the lights in your PC. | Only for lights and a cooler screen. |

**What happens when you click a theme?**

1. You press **Ctrl+Win+Alt+P**. The picker opens.
2. You click a color tile, such as **SYNTHWAVE**.
3. The mod paints the taskbar, the Start menu, windows and the clock in the two colors of that theme.
4. If **Mod wallpaper** is on, the picture behind your icons changes too.
5. If **Follow the theme** is on, SignalRGB gets the colors, and your lights change with them.

That is the whole idea: one click, and everything matches.

**Four things to remember**

* **Ctrl+Win+Alt+P** opens the picker. It is the only key combination you need to know.
* Almost every part has its own switch. Do you not like something? Set it to **OFF**. Nothing breaks.
* Is there something you want to change? Open the picker, click **SEARCH** and type a word, such as `clock`.
* Click **HEALTH** and then **BACKUP** before you try many new things. **RESTORE** brings your settings back.

**How to read this guide.** New here? Read **Install** and then **Your first ten minutes**. After that you know enough to use it. The other chapters are there to look things up. There is one chapter for each tab of the picker, in the same order.

## 2. Contents

1. How it all fits together: the text above.
2. Contents: this list.
3. Install: what you need, what to turn off, and each step.
4. Your first ten minutes: what to check and turn on first.
5. The theme picker: the window where you change things.
6. The HEALTH page: what is running, what each message means, backups and profiles.
7. The UPDATES page: your version, what is new, and how to install it.
8. THEME: theme, colors, glass, font, day and night theme, Classic look, shared theme files and which Windows apps get the neon look.
9. WALLPAPER: the pictures of the mod on each screen, and their movement.
10. DESKTOP: mouse pointers and power buttons.
11. CLOCK: desktop clock.
12. IDLE + INTRO: idle screen, its clock size and boot intro.
13. POPUPS: volume popup, sound device switching, lock key popup, microphone popup and download watcher.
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
* **Windhawk 1.7.3**, the free program that runs the mod. The mod is called Neon Windows Styler. You do not need to get Windhawk first: Neon Setup installs it when it is missing.
* The **kit**: a ZIP file named `Neon-Windows-Styler-` with a version number behind it. It is not on a public page yet. The person who shares the mod with you gives it to you. The mod is not in Windhawk's list of mods, so searching in Windhawk does not find it.
* An account that is an **administrator**, which means it may install programs. Use the account you work in every day.
* **Internet** for the install, if Windhawk is missing, and for the first start. Windhawk downloads information about your version of Windows, called symbols.

Optional, for extra features:

| What | What it adds |
|---|---|
| SignalRGB | A separate free program that controls the lights in the PC. Gives them your theme colors. See the **RGB** and **RGB FX** tabs. |
| A liquid cooler with a screen that SignalRGB controls | Shows a neon clock, temperatures and your pictures on that screen. See the **LCD** tab. |
| Spotify, the desktop app | Makes your lights beat to the music. See the **RGB FX** tab. |
| Argus, a task manager (argustask.com) | Argus gets your theme. See the **THEME** tab. |

The kit already has the neon mouse pointers, also called cursors. You do not need to get them.

### Turn these mods off first

Neon Windows Styler does the job of these mods, and two mods for one job fight each other. Skip this part if Windhawk is not on your PC yet.

1. Open Windhawk. You see a card for each of your mods.
2. On the card of each mod in this table, turn its switch off.

| Turn off | Because this mod has its own |
|---|---|
| Windows 11 Taskbar Styler | Look for the taskbar |
| Windows 11 Start Menu Styler | Look for Start and search |
| Windows 11 File Explorer Styler | Look for File Explorer |
| Windows 11 Settings Styler | Look for the Settings app |
| Taskbar height and icon size | Size for the taskbar |
| Taskbar tray system icon tweaks | Options for the tray, the small icons beside the time |
| Start Menu Size | Size for the Start menu. This part of Neon Windows Styler waits while that mod is on. |
| AltDrag | Drag from anywhere. This part of Neon Windows Styler waits while that mod is on. |
| Download Watcher | Download watcher |
| Middle-Click to End Task | Middle-click to force a program to close |
| Taskbar on top | Choice of where the taskbar is |
| Taskbar Disable Per Monitor | Choice of which monitors show the taskbar |
| Any other taskbar dock animation mod | Effect that makes taskbar icons grow |

### Install with the kit

The installer changes your mouse cursors to the neon set. It saves your old choice to the file `cursors-backup.reg`. It is in the folder `Cursors\BoostdNeon` in your user folder.

1. If you want the lights or the cooler screen, first install **SignalRGB** and open it once.
2. Right-click the ZIP file. Click **Extract All**, then **Extract**. You get a folder with **Neon Setup** in it. This is the kit folder.
3. Open the kit folder and double-click **Neon Setup**. Its icon is a green arrow. If you do not have SignalRGB, read "Install without SignalRGB" below first.
4. If Windows says **Windows protected your PC**, click **More info**.
5. Then click **Run anyway**. Windows shows this warning for programs that are not signed, and these are not signed yet.
6. Windows asks for permission to run as administrator. Click **Yes**.
7. Wait for the line that starts with `Done.`
8. A setup window opens by itself. Go through it.
9. Restart the PC.

If Windhawk is missing, Neon Setup installs Windhawk 1.7.3 itself. It takes it from Windhawk's official release. This needs internet and takes a minute or two. You do not need `winget`, the installer command of Windows: without it, Neon Setup downloads Windhawk itself. If Windhawk is there already, it and your other mods stay as they are.

If Neon Setup cannot install Windhawk, it says so and opens windhawk.net. Install Windhawk by hand. Choose the normal installation, not the portable one. Then run Neon Setup again.

You can delete the ZIP file and the folder right after the install.

**Install without SignalRGB.** Do these steps in place of step 3. Then go on with step 4.

1. Click the address bar at the top of the kit folder.
2. Type `powershell` and press **Enter**. A window for typed commands opens.
3. Type `& ".\Neon Setup.exe" -NoSignalRgb` and press **Enter**.

**Smart App Control** is a Windows safety feature. If it blocks Neon Setup, there is no **Run anyway** button. This was not tested yet.

Do not install the mod by pasting its source text, which is its program code, into Windhawk's editor. The mod is very large. Windhawk's compiler, which turns the code into a program, runs out of memory on the 64-bit build. The kit has the finished files.

### What the installer puts where

| What | Where |
|---|---|
| The mod and its source text | `C:\ProgramData\Windhawk` |
| The mod's settings | The Windows registry, where Windows keeps settings, under `HKEY_LOCAL_MACHINE\SOFTWARE\Windhawk\Engine` |
| The neon cursors | `Cursors\BoostdNeon` in your user folder |
| Windhawk 1.7.3, only if it was missing | `C:\Program Files\Windhawk` |
| The uninstaller | `C:\Program Files\Neon Windows Styler` |
| The entry **Neon Windows Styler** | Windows **Settings** > **Apps** > **Installed apps** |

If you did not use `-NoSignalRgb`, the installer also adds these:

| What | Where |
|---|---|
| The lights effect and its macro | `Documents\WhirlwindFX` |
| Pictures for the cooler screen | `Pictures\Neon Windows Styler` |
| A helper script for SignalRGB | `NeonThemeSync` in your user folder |
| A task named **Neon Theme RGB sync** | Windows Task Scheduler, which starts things by itself. It runs the helper each time you sign in. |

The helper script does more than copy your theme colors:

* It restarts SignalRGB every 3 hours.
* It restarts SignalRGB when it stops answering.
* It reloads the cooler screen after each start of SignalRGB.
* It puts your theme colors on other cooler screen designs, called faces, that have accent colors.
* It writes what it did to the file `sync.log` in its folder.

You can run the installer again. It keeps your settings and adds only the ones that are missing. It selects the neon cursors again and turns the mod on.

### The first start

* The first start needs internet. Some parts of the new look can appear late while Windhawk downloads symbols. If they do not appear, restart the PC once more.
* The mod starts in purple and blue, and asks a few questions. The next chapter goes through them.

### Check that it works

The picker is the neon window where you change everything. In it you can check that the mod works.

1. Hold **Ctrl**, **Win** and **Alt**, then press **P**. **Win** is the key with the Windows logo. The picker opens.
2. Click **HEALTH** at the top left.
3. Each part that is on says **RUNNING**. A part that is turned off says **OFF**.
4. **Taskbar, Start, Explorer** always says **SEE WINDHAWK LOG**. That is normal. Explorer is the part of Windows that draws the taskbar, desktop and folders.
5. If a part says **FAILED TO START**, restart the PC. The HEALTH chapter explains every message.

If the picker does not open, open Windhawk. Check that **Neon Windows Styler v2** is there and turned on. If it is, restart the PC.

### Set up SignalRGB, the lights and the cooler screen

This makes your lights and cooler screen match your theme colors. Skip it if you do not use SignalRGB. Do the steps in this order.

1. Get SignalRGB from https://signalrgb.com if you do not have it. Open it and check that it controls your lights.
2. Restart the PC. This closes SignalRGB completely.
3. Open SignalRGB again, so that it loads the new effect. You do this only once.
4. Press **Ctrl+Win+Alt+P** to open the picker. If you do not see the color tiles, click **BACK**.
5. Click **SETTINGS**. You see tabs, pages along the top.
6. Click the **RGB** tab.
7. Set **Follow the theme** to **ON**. Your lights now use the theme colors.
8. Click **BACK**.
9. Click **HEALTH**. The **SignalRGB** row should say **IN SYNC**. The **RGB restart script** row should say **INSTALLED**.
10. Only if your cooler has a screen: open the **LCD** tab and turn on **Neon face on the screen**.
11. Only if you want GIFs or videos on that screen: see the **LCD** tab.

If you install SignalRGB later, you do not need to run the installer again.

1. Open SignalRGB once.
2. In the picker, turn on **Follow the theme** on the **RGB** tab.
3. Restart SignalRGB.

If you installed with `-NoSignalRgb`, the helper script is not there. Then nothing restarts SignalRGB or reloads the cooler screen for you.

## 4. Your first ten minutes

The picker is the neon window where you change everything in the mod. The mod is this program, Neon Windows Styler.

1. Press **Ctrl+Win+Alt+P**. The picker opens.
2. Click **SETTINGS**. You see the tabs. A tab is one of the pages along the top.
3. When you are done, click the **X** in the corner. The picker stays open until you do.

Your changes work at once. Sometimes the button **RESTART EXPLORER TO APPLY** appears. If you see the button, click it. The taskbar goes away for a few seconds and comes back. Your open folder windows close when you do this.

**First, answer the questions.** The first time the mod runs, it opens a short setup. It asks about your theme, the desktop parts, the taskbar, the app windows and the lights. A theme is a pair of colors for the whole mod. Each ready theme also has its own picture. Click what you want, or click **SKIP**. You can run the setup again from the **HEALTH** page.

**Then check what can surprise you.** These things are on from the start. A switch is a line that is **ON** or **OFF**.

1. **Volume popup:** a small neon volume window takes the place of the Windows one. To get the Windows popup back, set **Volume popup** to **OFF** on the **POPUPS** tab.
2. **Idle screen:** leave the PC alone for a while, and a dark screen with a clock appears. It covers the main screen. Press a key or move the mouse to close it. You can change it on the **IDLE + INTRO** tab.
3. **Power buttons:** round buttons stand at the bottom right of the desktop. They are for the bin, shut down and restart. **Click twice** is on, so one click by accident does nothing. Keep it on.
4. **Snap zones:** these are places where a window fits neatly. Put the mouse on the title bar, the strip at the top of a window. Hold the left mouse button and move. While you move, also hold **Shift**. Three equal zones show on the main screen. Let go over a zone. To change the zones, open the **WINDOWS** tab and click **SET UP** beside **Zones of each screen**.
5. **Launcher wheel:** this is a round menu for opening things. Hold the **Back** button on the side of your mouse to open it. You can change the button on the **START** tab.

**Good things that are off at first.** Turn them on when you want them.

| What | Where |
|---|---|
| The mod's pictures behind the desktop icons | **WALLPAPER** tab, **Mod wallpaper** |
| Your lights follow the theme | **RGB** tab, **Follow the theme** |
| The neon face on a cooler screen | **LCD** tab, **Neon face on the screen** |
| A card with the song that plays | **MUSIC** tab, **Now-playing card** |
| Shapes that move with the sound | **MUSIC** tab, **Visualizer** |
| A day theme and a night theme | **THEME** tab, **Change by time** |
| Drag a window from any point inside it | **WINDOWS** tab, **Drag from anywhere** |
| Windows beside the dock, the group of app icons on the taskbar | **TASKBAR** tab, **Apps beside the dock** |
| End an app with a middle click | **TASKBAR** tab, **Middle-click ends task** |
| A neon title when you sign in | **IDLE + INTRO** tab, **Boot intro** |

**Then make it yours.**

1. Press **Ctrl+Win+Alt+P**. If you see tabs, press **Esc** to go back to the color tiles. Then click a tile to choose its colors. The **THEME** tab has more about themes.
2. Set the clock on the **CLOCK** tab. Set the idle screen on the **IDLE + INTRO** tab.
3. Set the taskbar size on the **TASKBAR** tab. Set the growing icons on the **DOCK** tab.
4. Try the launcher wheel. Hold the **Back** button on the side of your mouse, or hold **Ctrl+Alt+Z**. You find its settings on the **START** tab.
5. Do you want a middle click to end an app? A middle click is a press on the mouse wheel. Turn on **Middle-click ends task** on the **TASKBAR** tab. Also turn on **End task** in Windows: **Settings**, **System**, **For developers**.
6. When you are happy, click **BACK**, then **HEALTH**, then **BACKUP**. This saves a spare copy of your settings.

## 5. The theme picker
The theme picker is the mod's own window. You choose colors and change settings in it. It stays on top of other windows.

![Theme picker: a grid of named color tiles with stars, HEALTH at the top left, SEARCH and SETTINGS at the top right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/themes.jpg)

### Open it
Three keys and a letter open the picker.

1. Hold **Ctrl**, **Win** and **Alt**, then press **P**.
2. The picker opens and shows many color themes side by side.

If the picker is already open, the same keys bring it to the front. They do not close it. You can change the keys on the **PICKER** tab.

If the picker does not open:

* Windhawk is the free program that runs the mod. Check that the mod is on in Windhawk.
* Check **Theme hotkeys switch the color theme** in Windhawk. See "The setting that is only in Windhawk" below.
* Another program may use the same keys. In Windhawk, open the **Settings** tab for this mod. Type other keys into **Theme picker keys**.

### Move and close it
You can put the picker where you like, or close it.

* **Move:** drag the picker by the strip with its title. It opens at the same place next time. Until you move it, it opens on the main screen.
* **Close:** click the **X** in the top right corner. A click outside the picker does not close it.
* **Esc:** goes one step back, for example from a tab to the color tiles. It does not close the picker.

### The first screen
This is what the picker shows first. A starred theme is one you marked with its star, as a favorite. If you have starred a theme, you see **FAVORITES**. If you have not, you see all themes.

#### Favorites
This page shows only your starred themes.

![The FAVORITES page: the starred themes as color tiles, ALL THEMES and MY THEMES at the bottom left, the version and RESET at the bottom right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/favorites.jpg)

| Click | What it does |
|---|---|
| A color tile | Uses that theme at once. |
| The star on a tile | Takes the theme off this page. |
| **ALL THEMES** | Shows all the ready themes. |
| **MY THEMES** | Shows the themes you saved yourself. |
| **RESET** | Takes all stars away. First it asks **SURE?** for 3 seconds. Click it again to say yes. Your saved themes stay. |
| **<** and **>** | Turn the page. They show when you have more than 24 favorites. |

**HEALTH**, **SEARCH**, **SETTINGS** and **VERSION** work the same as on the page with all themes.

#### All themes
This page shows every ready theme.

| Click | What it does |
|---|---|
| A color tile | Uses that theme at once. The theme's name shows for a moment near the bottom of the main screen. The chosen tile glows. |
| The **CUSTOM** tile | Opens the CUSTOM page. It has a color wheel for your own two colors, and **MY THEMES**. This tile has no star. |
| The tile after the last ready theme | Shows the saved theme you used last. One click uses it again. It glows while you use it. With no saved themes, it says **MY THEMES** and opens that page. |
| The star on a tile | Marks or unmarks the theme as a favorite. It does not change the colors. Every tile but **CUSTOM** has one. |
| **HEALTH** | Opens the HEALTH page. Your profiles (saved copies of your setup) are there too. |
| **SEARCH** | Finds a setting by its name. A setting is one line that you can change. |
| **SETTINGS** | Opens the tabs with all settings. |
| **RANDOM THEME** | Picks another theme for you. It never picks **CUSTOM** or the one you have now. |
| **FAVORITES** | Shows only your starred themes. |
| **VERSION** at the bottom right | Opens the UPDATES page. It says **UPDATE TO** when a newer version is ready. |
| **X** | Closes the picker. |

### The first-start setup
The setup is a few questions that help you choose how things look. It comes the first time the mod runs. It opens by itself a few seconds after the install or after you sign in. After a new install, answer the questions first. Then restart the PC. The setup waits while a fullscreen program (one that fills the whole screen) is showing. It also waits during the boot intro, the neon title at sign-in.

![The first page of the setup: a grid of themes to choose from, and the buttons SKIP and NEXT](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/setup.jpg)

| Page | What you choose |
|---|---|
| 1 Choose a theme | One of the 26 ready themes. It shows at once. |
| 2 The desktop | Desktop clock and its style, the weekday and its font, the date and how it is written, 24-hour clock, visualizer (shapes that move with sound) and its style, now-playing card (shows the song), idle screen. |
| 3 Taskbar and windows | Neon taskbar with its style and position, dock animation (growing icons) and its curve (how they grow), apps beside the dock, classic look, window borders, snap zones, drag from anywhere and its key. The button **SET UP ZONES** opens the **SNAP ZONES** page. |
| 4 Font and windows | The font (letter style) of the names, the look of Start, File Explorer, Settings, Task Manager and notifications, and the color of the Start button. |
| 5 Lights, popups and power | Lights that follow the theme and their look, the neon face on a cooler screen, boot intro and its style, volume popup and its position, the power buttons and their corner, and **Click twice** for them. |

Every line already shows what is set now. Nothing changes unless you click.

1. Click **ON** or **OFF** beside a name to change it.
2. To choose a look, click a name at the right. This also turns that part on.
3. For a font, a style or the look of the lights, click **CHANGE**. It opens a list of fonts or a set of pictures. In the font list, try the fonts, then click **BACK**. With pictures, one click chooses.
4. Click **NEXT**, and **DONE** on the last page. **BACK** goes one page back. **SKIP** leaves the other pages out and keeps what you chose so far. The **X** and **Esc** also end the setup.
5. Save your open work. Then click **RESTART NOW**. The PC restarts at once. **LATER** closes the setup without a restart. Then restart the PC yourself when it suits you.

On page 2, the clock and the visualizer come to the front, so you see each choice. Without music, the visualizer shows sample bars there. If the picker covers them, drag the picker by its title.

On page 5, a live picture under the picker shows what your lights do. Click the button beside **Look of the lights**. It shows the name of the look and **CHANGE**. Then click a picture. The lights change. This needs SignalRGB and **Follow the theme** on **ON**. SignalRGB is a separate free program that controls the lights in the PC.

![Page 5 of the setup with the look Rings chosen, and the live picture of the lights under it](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/setup-lights.jpg)

All of these are normal settings. You can change them later on their own tabs. To run the setup again, click **HEALTH**, then **RUN SETUP**. To turn it off, set **First-start setup** to **OFF** on the **PICKER** tab.

The setup does not open by itself on a PC where you already changed something in the picker.

### Search
Search finds a row for you. Use it when you do not know which tab it is on. A tab is one of the settings pages in the picker.

1. Click **SEARCH** on the first screen or above the tabs.
2. Type part of a name, for example `clock size`. The results show while you type.
3. Click a result, or press **Enter** for the first one. The picker opens its tab, and the row lights up for a moment.

![The search page: the typed words at the top and results with their tab, group and name](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/search.jpg)

* You can type several words in any order. A word may also be a tab or a group title, for example `idle` or `lcd date`.
* The search also finds the pages Health, Profiles and First-start setup.
* **Backspace** deletes a letter. **Esc** empties the text, and a second **Esc** goes back.
* If there are more than 12 results, turn the mouse wheel or click **<** and **>**.

To turn search off, set **Setting search** to **OFF** on the **PICKER** tab.

### Stars and the theme keys
Stars let you switch between only the themes you like.

The theme switch keys, **Ctrl+Alt+P**, go to the next theme. You do not need to open the picker.

* If some tiles have stars, the keys go through the starred themes only.
* If no tile has a star, they go through all themes.
* You can star the ready themes on the page with all themes.
* You can star your saved themes on **MY THEMES**.
* **CUSTOM** cannot have a star.

### Your own colors
You can pick your own two colors if no ready theme suits you. The picker is the neon window where you change everything.

1. If the picker shows **FAVORITES**, click **ALL THEMES** first.
2. Click the **CUSTOM** tile.
3. Click **FIRST** or **SECOND** to choose which color you change.
4. Click or drag in the color wheel. To drag, hold the left mouse button, move, then let go. Around the wheel changes the color. Toward the edge makes it stronger.
5. Drag on the bar beside the wheel to make the color brighter or darker.
6. Click **APPLY**. The mod (Neon Windows Styler) now uses the **Custom** theme with your two colors.

![The Custom colors page: a color wheel, a brightness bar, the first and second color, FROM A PICTURE, APPLY, SAVE AS THEME, MY THEMES and BACK](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/color-wheel.jpg)

**FROM A PICTURE** takes the two colors from a picture of yours, instead of steps 3 to 5:

1. Click **FROM A PICTURE**. Windows' file window opens.
2. Choose a `.jpg`, `.jpeg`, `.png` or `.bmp` file and click **Open**.
3. The picture's two strongest colors appear as **FIRST** and **SECOND**. You can still change them.

A gray picture keeps your colors, and a note says so. A file that cannot be read, or one over 100 MB or 200 megapixels, shows **COULDN'T READ THE PICTURE**.

**BACK** or **Esc** leaves without changing the theme. You can also type a color for the chosen place:

* A color is written as a `#` and six characters, for example `#b026ff`. This is called a hex code. Many websites and drawing programs show this code for any color.
* The first two characters set the amount of red. The next two set green, and the last two blue. Each pair goes from `00` (none) to `ff` (full). `#ff0000` is red and `#ffffff` is white.
* Use the digits `0` to `9` and the letters `a` to `f`. You can leave out the `#`.
* Type the code. Pasting does not work. The wheel shows the color when you type the sixth character.
* Then click **APPLY** or press **Enter**.

### Your saved themes
You can save your own pairs of colors as themes. Then you can get them back with one click. There is room for 999.

1. Click **CREATE NEW THEME** on **MY THEMES**. Or click the **CUSTOM** tile on the page with all themes.
2. Choose your two colors.
3. Click **SAVE AS THEME**.
4. Type a name of up to 14 characters.
5. Press **Enter** or click **SAVE**. **Esc** cancels.

The new theme is in use at once, and the **MY THEMES** page opens with it. If you used **FROM A PICTURE**, the theme also gets that picture as its own wallpaper, also if you changed the colors afterwards. If you leave the page without saving, the picture is forgotten. Later, click **MY THEMES** on the CUSTOM page or on **FAVORITES**. On the CUSTOM page, the number on the button says how many themes you saved.

![The MY THEMES page: saved themes as color tiles with a star and an X, BACK, SHARE THIS THEME, OPEN THEME FILE and CREATE NEW THEME](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/my-themes.jpg)

| Click | What it does |
|---|---|
| A theme tile | Uses that theme at once. The tile of the theme in use glows. |
| The star on a tile | Makes the theme a favorite, or takes the star away again. |
| The X on a tile | Deletes the theme. The tile first asks **SURE?** for 3 seconds. Click **SURE?** or the X again to delete it. |
| **<** and **>** | Turn the page. They show if you have more than 24 themes. The mouse wheel turns pages too. |
| **CREATE NEW THEME** | Opens the color wheel. Choose your two colors there and click **SAVE AS THEME**. |
| **SHARE THIS THEME** | Writes the theme in use to a file in your Documents folder. |
| **OPEN THEME FILE** | Adds the theme of such a file to your saved themes. |
| **BACK** | Goes back to the page you came from. **Esc** does the same. |

A saved theme works like any other theme. You can use it with the theme switch keys, or as day or night theme. You can use it with your own picture and with **RANDOM THEME**. The saved theme you used last has its own tile on the page with all themes. Backups hold your saved themes. Profiles (saved copies of your setup) do not.

### Share a theme as one file
1. Use the theme you want to share. It can be a ready theme, a saved one or your **CUSTOM** colors.
2. Click **MY THEMES**, then **SHARE THIS THEME**. The page says **SAVED TO DOCUMENTS**.
3. Send the file from your Documents folder. It has the theme's name and ends in `.neontheme`. An older file of that name stays: the new one gets (2), (3) and so on.

To get a theme from such a file:

1. Click **MY THEMES**, then **OPEN THEME FILE**.
2. Choose the file.
3. The theme is added to your saved themes. It is not in use yet. Click its tile to use it.

The file holds the name, the two colors and the theme's own look, if it has one. It holds no picture, no file path and nothing you typed, apart from the theme's name.

### The settings tabs
The tabs hold all the settings you can change. A setting, or row, is one line on a tab.

1. Click **SETTINGS**.
2. Click a tab name at the top.
3. Change a row.
4. Click **BACK** to return to the color theme tiles.

The settings are grouped under short titles. The **LCD** tab has a second row of page names. Some pages can show a live picture: the **RGB**, **RGB FX** and **LCD** tabs, and the last setup page. The picture shows under the picker, or above it if there is no room below. The chapters for those pages explain it.

### How each kind of row works
Rows do not all work the same way. Find the kind of row here to see what to click. A switch is a row that is ON or OFF.

| Row | How you use it |
|---|---|
| Switch, shows **ON** or **OFF** | Click the row to change it. |
| Number, with a minus and a plus | Click minus or plus to go one step. Or click the number and type a new one. It takes effect one second after you stop typing. **Enter** takes it at once. **Esc** puts the old number back. If your number is too low or too high, you get the nearest allowed one. |
| Choice | Each click shows the next value. After the last one it starts again. |
| Choice with a page | Opens a page that shows every value. One click chooses it. **BACK** or **Esc** keeps the old one. The rows are **Theme**, **Day theme**, **Night theme**, **Look**, **Pointers** and the styles of the clock, the boot intro, the visualizer and the taskbar. A page of themes shows each theme's name and two colors. With many themes, **<** and **>** or the mouse wheel turn the pages. |
| List (some rows on the **LCD** tab, **Wheel apps**, **Monitors**, **Sound devices**, the program lists and the fonts) | Opens a page. Click what you want. Rows with **ON** or **OFF** switch one by one. **BACK** returns. The mouse wheel turns the pages. Each font is written in its own letters and shows at once when you click it. |
| Color | Opens the color wheel. Choose a color or type its code, then click **APPLY**. **BACK** or **Esc** leaves it as it was. |
| Text or keys | Click the row and type. **Backspace** deletes. **Enter** keeps it. **Esc** cancels. |
| Picture file | See the **LCD** tab. |
| Sound file | Opens a page of sounds. Click one to choose it and hear it. The X at the right of the row takes it away. |
| Dim row | It can't do anything now. Often it says which switch it needs. |

* Pasting does not work in the picker. Type the text.
* If you click somewhere else in the picker while typing, the text is kept. It is also kept if you close the picker.
* Keys are written like `Ctrl+Alt+P`. Use one or more of `Ctrl`, `Alt`, `Shift` and `Win`. Then add a letter, a digit or `F1` to `F24`.
* Text that is not a valid key is ignored. **TAKEN** beside keys means another program already uses them.

### Dim rows
A dim row is faded because it cannot change anything right now. Clicks on it do nothing. For example, the two color rows are dim unless the theme is **Custom**. While they are dim, they are named **Theme color 1** and **Theme color 2**. They show the colors of the theme in use.

### RESTART EXPLORER TO APPLY
Most changes show at once. A few need Explorer to start again. After such a change, the button **RESTART EXPLORER TO APPLY** appears at the bottom. Each tab's chapter names its settings that need it.

1. Save your work in open Settings windows.
2. Click **RESTART EXPLORER TO APPLY**.

The taskbar disappears for a moment and comes back. Open folder windows and the Settings app close. Start and search restart too. Task Manager is not closed: close it and open it again yourself.

### The picker and Windhawk's Settings tab
Windhawk is the free program that runs the mod. It has its own **Settings** tab for this mod. Use the picker for daily changes.

* A change in the picker wins over the value in Windhawk.
* Windhawk's **Settings** tab keeps showing its own value. It does not show what you chose in the picker.
* If you later give that setting a new value in Windhawk and save, the Windhawk value wins again.
* You may set everything in Windhawk back to default. A picker choice still stays if that setting's Windhawk value did not change.
* Favorites and the picker's position exist only in the picker.

The picker itself stays almost solid, so you can read it. This is true even with a low **Glass darkness**.

A portable copy of Windhawk runs from its own folder, without being installed. With it, a picker change may not reach all parts of Windows at once. It does once the settings are saved in Windhawk or the PC restarts.

## 6. The HEALTH page
The HEALTH page shows which parts of the mod are running and which are not. You can also save your settings here and get them back. The page updates every second.

![The HEALTH page: two columns of rows with their states, RUN SETUP and PROFILES at the top left, and the BACKUP, RESTORE and BACK buttons](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/health.jpg)

1. Open the picker.
2. Click **HEALTH**.

Click **BACK** to return to the grid, the first view of the picker. A click on a tab name opens that tab. **RUN SETUP** shows the questions from the first start again. **PROFILES** opens the page with your saved setups. It is explained below.

### SignalRGB
SignalRGB is a separate free program that controls the lights in the PC. This row shows if the mod can reach it.

| State | Meaning | What to do |
|---|---|---|
| **OFF** | **Follow the theme** is off. | Nothing, if you do not use SignalRGB. If you do, turn it on, on the **RGB** tab. |
| **NOT RUNNING** | SignalRGB is not running. | Start SignalRGB. |
| **NOT REACHED** | SignalRGB runs, but does not answer the mod. | Wait a little, because the mod tries again. Then close SignalRGB and start it again. |
| **STARTING** | SignalRGB has just started. | Wait until the row changes. |
| **IN SYNC** | SignalRGB has your colors. | Nothing. |
| **RESTART SIGNALRGB ONCE** | SignalRGB has not loaded the mod's newest files yet. | Close SignalRGB fully and start it again. |

**(HEAT)** after the state means a part of the PC is too hot. It is the processor or the graphics card. It is over its heat limit, and the red warning is on. See the **RGB FX** tab.

### RGB restart script
This is a small helper program for people who use SignalRGB. The install kit, the package that installs the mod, adds it. It restarts SignalRGB every 3 hours and when SignalRGB stops answering. Afterward it rebuilds the designs on the cooler screen, called faces. The cooler screen is a small screen on the part that cools the processor.

| State | Meaning | What to do |
|---|---|---|
| **INSTALLED** | The script file is on the PC. This does not show whether it is running. | Nothing. |
| **NOT INSTALLED** | The script file is not there. The rest of the mod works without it. | Nothing, unless you want it. Then see "Install". |

### The five key rows
Key shortcuts are keys you press together to do something fast. The rows **Theme**, **Picker**, **Wheel**, **Sound** and **Microphone** show the keys you have set.

| State | Meaning | What to do |
|---|---|---|
| **OK** | The keys work. | Nothing. |
| **OFF** | The feature is off. For **Sound** and **Microphone**, it can also mean that no keys are set. | Turn the feature on. **Theme** and **Picker** need the setting that is only in Windhawk. **Wheel** is on the **START** tab. **Sound** needs **Clock, idle screen, popups** on the **THEME** tab and keys on the **POPUPS** tab. **Microphone** also needs **Microphone popup** on the **POPUPS** tab. |
| **TAKEN BY ANOTHER APP** | Another program uses the same keys. | Choose other keys. **Theme** and **Picker** keys are on the **PICKER** tab, **Wheel** keys on **START**, **Sound** and **Microphone** keys on **POPUPS**. |

### Taskbar, Start, Explorer
This row is about how the taskbar, the Start menu and Explorer look. The row always says **SEE WINDHAWK LOG**. This is not an error. The page cannot check the look of these parts.

If they look wrong, open this mod's log in Windhawk. Windhawk is the free program that runs the mod. The log is its list of notes about what happened.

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
| **Theme hotkeys** | Only in Windhawk. See "The setting that is only in Windhawk". |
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
A backup is a saved copy of your settings, so you can get them back later. **BACKUP** saves your settings, custom colors, saved themes, favorites and the looks of your themes. A theme is a pair of colors for the whole mod. Each ready theme also has its own picture. The copy goes into the file `Neon Windows Styler backup.txt` in your **Documents** folder.

1. Click **BACKUP**.
2. Wait for **SAVED TO DOCUMENTS**. **COULDN'T SAVE** means the file could not be written.

There is only one backup file. Each **BACKUP** replaces it. To keep an older one, copy the file and give the copy another name.

**RESTORE** puts the saved settings back.

1. Click **RESTORE**.
2. The page shows **RESTORED** and the number of settings. **NO BACKUP IN DOCUMENTS** means there is no backup file.
3. If **RESTART EXPLORER TO APPLY** appears, click it. The taskbar goes away briefly. Open folders close.

Before it restores, the mod saves your current settings to `Neon Windows Styler backup (before restore).txt`. To go back to them, follow these steps.

1. Give your `Neon Windows Styler backup.txt` another name.
2. Rename the "(before restore)" file to `Neon Windows Styler backup`. If you see `.txt` at the end of the file names, keep it at the end.
3. Click **RESTORE** again.

The backup does not hold these things.

* your picture files
* the places you dragged things to (dragged means moved with the left mouse button held)
* the setting that is only in Windhawk
* the picker's position
* your profiles, which have files of their own

### Profiles
A profile is a saved copy of your whole setup under one name. Save one before you try new things. If you do not like the result, load the profile to get your setup back. There are four profiles. All four work the same way.

![The profiles page: four empty places, each with a name, WITH, LOAD and SAVE](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/profiles.jpg)

1. Set up the mod the way you like it.
2. Open the picker, click **HEALTH**, then **PROFILES**.
3. Click **SAVE** beside a name.
4. To bring it back later, click **LOAD** beside it.
5. When it shows **SURE?**, click once more.
6. If **RESTART EXPLORER TO APPLY** shows, click it.

* **Names:** click a name, type a new one of up to 20 letters and press **Enter**. If you leave the name empty, the first name comes back.
* **SURE?** is a safety question. It shows for 3 seconds when a click would replace something. That is when you load, and when you save over a profile that is not empty.
* **LAST LOADED** marks the profile you loaded last. It stays there when you change settings afterwards.
* A profile leaves out the picker tools, the switches for updates and the themes by time of day. It also leaves out all shortcut keys and the **Back to start** switches. All of these stay as they are.
* A profile does hold the theme, your own two colors, your favorites and the looks of the ready themes. It does not hold your saved themes or their looks.
* Before it loads, the mod saves your current settings to `Neon Windows Styler backup (before profile).txt` in **Documents**.
* The profiles are files in your **Documents** folder: `Neon Windows Styler profile 1.txt` to `profile 4.txt`. You can copy them to another PC.

#### A profile that loads by itself

1. Save the profile you want for a program.
2. On the **PROFILES** page, click **WITH: NONE** beside it.
3. Choose the program's `.exe` file. The button then shows its name.
4. Start the program. Its profile loads when its window comes to the front.
5. Close the program. Your setup from before comes back.

* To switch it off, click the button again. It shows **WITH: NONE**.
* The first program wins until it ends, also when another chosen program comes to the front.
* Settings that need a restart of Explorer stay as they are.
* What you change while the program runs stays.
* If you click **LOAD** or **RESTORE** while the program runs, nothing comes back when it ends.
* If the PC or the mod restarts in between, your setup comes back at the next start, unless the program runs.
* An empty profile never loads.
* Some protected programs, such as games with anti-cheat, may not switch the profile.
* The mod keeps its own files for this in **Documents**: `Neon Windows Styler backup (before automatic profile).txt`, `(automatic profile)` and `(automatic return)`.

To turn profiles off, set **Profiles** to **OFF** on the **PICKER** tab. The files stay. No profile then loads by itself.

## 7. The UPDATES page
An update is a newer version of the mod. The UPDATES page shows your version and tells you what is new. It also installs the newer version for you.

![The UPDATES page: the switches at the top, your version, the button CHECK NOW, and the buttons BACK TO, REPORT A PROBLEM and BACK](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/updates.jpg)

### Open it
1. Open the picker.
2. Click the version number at the bottom right of the grid.

When a newer version is ready, that place glows and shows **UPDATE TO** and the number. Windows also shows one message for each new version. A click on the message opens this page.

### Install an update
1. Save your work.
2. Read the list of what is new.
3. Click **UPDATE TO** and the number. The mod looks once more for the newest version and downloads it.
4. Windows asks for permission for **Windhawk**. Click **Yes**.
5. Wait while the picker closes. The taskbar can look plain for a few seconds.
6. Wait for the message that the new version is installed. This takes up to two minutes.

* **What stays:** your themes, choices, profiles and pictures. The update replaces only the mod and adds the settings that are new.
* **If the new version does not start:** the mod puts your version back by itself and tells you. If Explorer crashed, which means it stopped suddenly, a small window **Windhawk toolkit** can appear as well. Click **Close toolkit** there.
* **If you click No:** nothing is changed. You can click the button again at any time.

### Go back to the version before
If you do not like an update, you can return to the version you had before. After an update, the button at the bottom left says **BACK TO** and that version number.

1. Click it.
2. Click **Yes** when Windows asks.

The mod does not tell you again about the version you left. You can still install it from this page. Only the last version before yours is kept.

### Every setting: New versions
This is about looking for new versions.

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Look for updates** | ON makes the mod look for a newer version a minute after it starts, and then once a day. OFF makes it look only when you click **CHECK NOW**. | ON or OFF | ON |

### Every setting: Beta versions
A beta version is an early version that is still being tested. You choose here if you get such versions.

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Get beta versions (may be unstable)** | ON also offers beta versions. They are still being tested and may be unstable. OFF offers only finished versions. | ON or OFF | OFF |

### What the messages mean
GitHub is the website where the mod is published.

| Message | Meaning | What to do |
|---|---|---|
| **YOU HAVE THE NEWEST VERSION** | There is nothing newer. | Nothing. |
| **NOT REACHED. CHECK YOUR INTERNET CONNECTION** | GitHub did not answer, or the download stopped. | Check your connection and click the button again. By itself the mod tries again after an hour. |
| **THE UPDATE IS DAMAGED OR NOT GENUINE** | A file is not exactly as the author put it online. Nothing was installed. | Try again later. If it stays, report it. |
| **WINDOWS WAS NOT ALLOWED TO INSTALL** | You clicked **No**, or did not answer Windows in time. | Click the button again if you want the update. |
| **THIS VERSION IS NOT NEWER** | You already have this version or a newer one. | Nothing. |
| **THE FILES COULD NOT BE SAVED** | The mod could not write the new files. | Try again. |
| **THE PREVIOUS VERSION IS NO LONGER THERE** | The version from before was removed. You cannot go back to it. | Nothing. |
| **IT DID NOT WORK** | The update failed. Nothing was changed. | Try again. If it stays, report it. |
| **THE OTHER VERSION DID NOT START** | Your version from before is back. | Click **REPORT A PROBLEM**. |
| **A PORTABLE WINDHAWK NEEDS THE NEW KIT** | A portable Windhawk runs from a folder, without being installed. The update works only with an installed Windhawk. | Install the newer kit. See "Back up, update and remove". |

### Report a problem
Use this to tell the author about a problem.

1. Click **REPORT A PROBLEM**. A page on GitHub opens in your browser, the program you use for websites.
2. Write what happened. The versions of the mod and of Windows are filled in already.
3. Read everything.
4. Send it yourself.

You need a free GitHub account. The page is public, so do not write anything private.

### Safety and privacy
* The mod asks GitHub for a small file with the newest version number. It sends nothing about you or your PC. GitHub sees your internet address, as every website does.
* The author signs every update. A signature is a digital seal that shows the update really comes from the author. The mod checks it before it shows an update, and again before it installs one.
* An older version is refused. The one exception is the version you go back to with the button.

## 8. THEME

This tab changes how the mod looks. You set the theme, text, dark glass and font here. A theme is a pair of colors for the whole mod. Each ready theme also has its own picture. You can also set day and night themes and the Classic look. And you choose which parts of Windows get the neon look.

![The THEME tab with the groups Theme, Themes by time of day, Classic look and Neon look on](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-theme.jpg)

**You need:** Nothing else.

Most changes show at once. A change by time of day can take up to 20 seconds. Some rows may need the button **RESTART EXPLORER TO APPLY**. These are **Start and search**, **File Explorer**, **Settings app**, **Task Manager** and **Notifications** under **Neon look on**. **Classic look** and **Right-click menus** can need it too. The button appears when you click one of these rows. It restarts Explorer, the part of Windows that draws the taskbar. Your open folder windows and the Settings app close. The task manager Argus is different. Close it and open it again to see a new theme or text color.

### Set up a theme

A theme changes the colors of every part of the mod in one step. The picker is the neon window where you change everything.

1. Press **Ctrl+Win+Alt+P**. The picker opens.
2. Click a tile on the first screen. This sets that theme.

There is also another way.

1. Click **SETTINGS**. You see the tabs, the pages along the top.
2. Click **THEME**.
3. Click the **Theme** row.
4. Click the theme you want.

Here are the themes in order. Each has a first and a second color.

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

The **Custom** theme uses two colors that you choose. "Your own colors" in the chapter "The theme picker" shows how, step by step.

While **Theme** is **Custom**, the **THEME** tab has the rows **Custom color 1** and **Custom color 2**. Click one to open the color wheel. **Text color** and **Glass color** open a wheel of their own.

### Set up the glass and corners

The glass is the dark, see-through background of the mod. You can make it darker or clearer. The corners give the glass its shape.

1. Click the **THEME** tab.
2. Find **Glass darkness**.
3. Click its plus or minus. You can also click the number and type a new one.
4. Click **Angled corners** to switch between the two corner shapes.

A lower number shows more of what is behind. A higher number makes text easier to read. **Glass darkness** changes the tint on the taskbar, Start and other themed parts. It also changes the themed app windows. You choose the themed apps under **Neon look on**. The theme picker and some small popups of the mod keep their own darkness.

### Give a theme its own look

A theme changes the colors and the wallpaper. It can also bring its own style. For example, **Joker** can have one RGB (colored lights) look and **Ice** another.

1. Choose the theme.
2. Set up the style on the tabs. Examples are **Look** on the **RGB** tab and **Clock style** on the **CLOCK** tab.
3. Click the **THEME** tab.
4. Click **REMEMBER LOOK FOR** with the name of your theme.

Now this look comes with this theme. It does not matter how you switch to it. You can click, use the theme keys, use **RANDOM THEME** or let the time of day switch. When you switch to another theme, the look goes back to how it was before you switched to this theme.

* **Later changes:** if you change the style while you use this theme, the change stays with it. You do not need to click again.
* **FORGET LOOK OF** takes the look away from the theme. It first shows **SURE?** for 3 seconds. This is a safety question. Click again to say yes. The theme then uses the normal look of the other themes.

The table shows what changes with the theme. A visualizer is a set of shapes that move with sound.

| Comes with the theme | Stays the same for all themes |
|---|---|
| The **RGB** tab, and the beat style and visualizer bars on the **RGB FX** tab | **Follow the theme**, **Beat with Spotify**, blinking, volume and heat alert |
| **Clock style**, weekday color and font, glow and shadow of the desktop clock | The sizes and the place of the clock, and what it shows |
| **Style**, glow and peak marks of the desktop visualizer | Its size and place |
| **Taskbar style** and the taskbar animations | The size, the position and the icons of the taskbar |
| The picture of the cooler screen with its place, size and movement, and its glow and lights | The clock, the gauges and the readouts on the cooler screen |

All switches that turn a whole part on or off also stay as they are. A switch is a row that is ON or OFF.

### Set up themes by time of day

The mod can use one theme in the day and another at night. It then switches for you.

1. Click the **THEME** tab.
2. Set **Change by time** to **ON**.
3. Set **Day starts at (hour)**.
4. Set **Night starts at (hour)**. Hours go from 0 to 23, so 20 is 8 in the evening.
5. Click **Day theme**.
6. Click the theme you want for the day.
7. Click **Night theme**.
8. Click the theme you want for the night.

* The theme changes when the day or the night starts. If the PC was off or asleep, the theme is set when the PC runs again.
* You can still pick any theme yourself. Your pick stays until the next change between day and night.
* The night can go past midnight, for example from 20 to 7. The day can too. If you work at night, it can be from 22 to 6.
* If both hour rows have the same hour, it is always day.
* When the time changes the theme, no name shows on the screen. So it does not disturb a game or a film.
* If you turn **Change by time** off, the theme you have now stays.

### Classic look

The Classic look makes Windows shiny, with the shapes of Windows 7. Use it if you like how that older Windows looked. It uses the colors of your theme. A theme is a pair of colors for the whole mod. Each ready theme also has its own picture.

The Classic look is not another theme. It works with every theme and with your own **Custom** colors. It is off at the start.

![The Classic look: a glossy right-click menu with an icon strip, a jump list, the round Start button and a taskbar button with its title](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/classic.jpg)

#### Set it up

The picker is the neon window where you change everything. A tab is one of the pages along the top of its settings.

1. Press `Ctrl+Win+Alt+P`. The picker opens.
2. Click **SETTINGS**. The tabs show.
3. Click **THEME**. You see the rows of this tab.
4. Set **Classic look** to **ON**.
5. If the button **RESTART EXPLORER TO APPLY** appears, click it.

The button restarts Explorer. The taskbar goes away for a few seconds and comes back. Your open folder windows close.

You can also turn the Classic look on in the first-start setup, on page **3 OF 5**.

#### What each switch does

A switch is a row that is ON or OFF. **Classic look** is the main switch. While it is off, everything looks as before. The other Classic switches are then dim, which means greyed out.

The other switches are on already, and **Start menu** is set to **Glossy** (shiny). So the main switch alone shows you the whole look at once.

* **Right-click menus** (**THEME** tab): right-click the desktop, a file or a folder. The full classic menu opens, shiny and with a neon edge. A neon edge is a thin glowing border.
  * Other menus of Windows itself get the look too.
  * Jump lists get a neon edge and shiny rows. These are the menus of the taskbar buttons.
* **Notifications** (**THEME** tab): notifications, Quick Settings and the calendar get classic corners and a bright upper edge.
* **Start menu** (**THEME** tab): **Glossy** adds the shine and the classic corners to Start and search. **None** leaves them as they are.
* **Classic taskbar** (**TASKBAR** tab): a shiny bar from edge to edge. Its buttons are at the left. Each open window has a title beside its icon.
* **Start orb** (**START** tab): a round glass Start button with a neon ring.
* **App windows** (**THEME** tab): File Explorer, Settings and Task Manager get classic corners, shiny buttons and rows.

A switch is also dim while its neon part is off. For example, **Classic taskbar** needs **Neon taskbar**. **Start orb** needs **Dock and Start** on the **DOCK** tab. **App windows** needs at least one of **File Explorer**, **Settings app** and **Task Manager**.

**Right-click menus** needs **RESTART EXPLORER TO APPLY**. **Classic look** also needs it while **Right-click menus** is on. The other Classic switches change without it.

#### The short menu of Windows 11

Windows 11 has its own short right-click menu. You can still get it. Hold **Ctrl** while you right-click.

#### While the classic taskbar is on

The classic taskbar has no dock, which is the group of app icons on the neon taskbar. So these rest, and their rows are dim:

* **Apps beside the dock**
* the zoom that makes dock icons grow
* **Taskbar style**

The mod keeps your choices. They come back when you turn **Classic taskbar** off. You do not have to change the taskbar settings of Windows.

#### What stays unchanged

* The menus that other programs draw themselves. This includes the menus of their icons near the clock.
* The window frames and title bars of other programs.
* The layout of the Windows 11 Start menu. **Glossy** changes only how it looks.

### Neon look

The Neon look is dark glass with a neon edge. You choose it app by app, so only the apps you pick change. The colors come from the theme. The taskbar has its own switch on the **TASKBAR** tab.

#### Set it up

1. Set the switch of each app you want to **ON**. These switches are on the **THEME** tab.
2. If **RESTART EXPLORER TO APPLY** appears, click it. Your open folder windows close.
3. Open the app to see the result.

#### Use it

* **Task Manager** with Argus: Argus is another task manager (argustask.com). Close and reopen it after you turn the switch on or change the theme. Its see-through background shows only when Argus uses its dark theme.
* **Clock, idle screen, popups** is the main switch for the extras on the desktop. These are the clock, the idle screen, the volume popup, the lock key popup, the microphone popup and sound switching.

### Every setting: Theme

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Theme** | The two neon colors that the whole mod uses. Click it to see every theme, your saved ones too. Click a theme to choose it. **Custom** uses your own two colors. Every other choice is a ready-made pair. | **Custom**, or a theme from the table under "Set up a theme" | Custom |
| **Custom color 1** | The first neon color of the **Custom** theme. For example, the start of each neon edge. Click it to open the color wheel for both colors. With another theme, the row is named **Theme color 1**. It then shows the first color of that theme. It is dim and you cannot click it. | A color such as `#b026ff` | `#b026ff` |
| **Custom color 2** | The second neon color of the **Custom** theme. For example, the end of each neon edge. Click it to open the color wheel for both colors. With another theme, the row is named **Theme color 2**. It then shows the second color of that theme. It is dim and you cannot click it. | A color such as `#2f8bff` | `#2f8bff` |
| **Text color** | The color of the text the mod draws. Click it to choose on the color wheel, or type the color code there. It is used with every theme. So pick a light color that is easy to read on your glass color. | A color such as `#f4f2ff` | `#f4f2ff` |
| **Glass color** | The color of the dark glass behind the parts of the mod. Click it to choose on the color wheel, or type the color code there. It is used with every theme. | A color such as `#0b0616` | `#0b0616` |
| **Glass darkness** | How much the glass color hides what is behind it. This counts for the taskbar, Start and the themed app windows. 0 is clear with no color and 100 is solid. The picker itself always stays almost solid. | 0 to 100, step 5 | 72 |
| **Angled corners** | **ON** gives two small and two large corners. Top left and bottom right are small, the other two are large. **OFF** rounds all four corners the same. | ON or OFF | ON |
| **Font** | The style of the letters on the neon taskbar. It is also used by the picker, the launcher wheel, the download cards and the power and uptime widget. Click the value and choose from the list. | A list of the installed fonts | `Bahnschrift` |

### Every setting: Themes by time of day

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Change by time** | ON changes the theme when your day and your night start. OFF leaves the theme alone, so you keep the one you have now. | ON or OFF | OFF |
| **Day starts at (hour)** | The hour when the day theme starts, on the 24-hour clock. 7 is 7 in the morning. | 0 to 23 | 7 |
| **Day theme** | The theme for the day. Click it to see every theme with its two colors. **Custom** uses your own two colors. | **Custom**, or a theme from the table under "Set up a theme" | Neon (purple and blue) |
| **Night starts at (hour)** | The hour when the night theme starts, on the 24-hour clock. 20 is 8 in the evening. | 0 to 23 | 20 |
| **Night theme** | The theme for the night. You choose it the same way as the day theme. | **Custom**, or a theme from the table under "Set up a theme" | Deep sea (deep blue and aqua) |

### Every setting: Classic look

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Classic look** | ON gives Windows the shine and shapes of Windows 7 in your theme colors. OFF keeps the normal look of the mod. It needs **RESTART EXPLORER TO APPLY** while **Right-click menus** is on. | ON or OFF | OFF |
| **App windows** | ON gives File Explorer, Settings and Task Manager classic corners and shiny buttons and rows. OFF leaves them as before. It needs **Classic look** and the neon look of at least one of the three. | ON or OFF | ON |
| **Right-click menus** | ON opens the full classic right-click menu. It also makes the menus and jump lists of Windows shiny. Hold **Ctrl** while you right-click for the short Windows 11 menu. OFF leaves the menus as before. It needs **Classic look** and **RESTART EXPLORER TO APPLY**. | ON or OFF | ON |
| **Notifications** | ON gives notifications, Quick Settings and the calendar classic corners and a bright upper edge. OFF leaves them as before. It needs **Classic look** and **Notifications** of the Neon look. | ON or OFF | ON |
| **Start menu** | **Glossy** adds the shine and classic corners to Start and search. The layout stays. **None** leaves them as before. It needs **Classic look** and **Start and search**. | None, Glossy | Glossy |

### Every setting: Neon look on

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Start and search** | Gives the Start menu and Windows search the neon look. OFF leaves them as Windows draws them. Needs **RESTART EXPLORER TO APPLY**. | ON or OFF | ON |
| **File Explorer** | Gives your folder windows (File Explorer) the neon look. OFF leaves them as Windows draws them. Needs **RESTART EXPLORER TO APPLY**. | ON or OFF | ON |
| **Settings app** | Gives the Windows Settings app the neon look. OFF leaves it as Windows draws it. Needs **RESTART EXPLORER TO APPLY**. | ON or OFF | ON |
| **Task Manager** | Neon look for Task Manager, the Windows list of running programs. It covers the side menu, search box, toolbar and a see-through background. If the task manager Argus is installed, this row reads **Task Manager (Argus)** and colors Argus too. Click **RESTART EXPLORER TO APPLY**, then close and reopen the task manager. | ON or OFF | ON |
| **Notifications** | Gives notifications and Quick Settings (the network and volume panel) dark glass and a neon edge. OFF leaves them as Windows draws them. Needs **RESTART EXPLORER TO APPLY**. | ON or OFF | ON |
| **Clock, idle screen, popups** | Main switch for the desktop clock, idle screen, volume popup, lock key popup, microphone popup and sound switching. OFF turns all of them off, whatever their own switches say. | ON or OFF | ON |

### If it does not work

* **An app keeps the old look.** Click **RESTART EXPLORER TO APPLY** if it shows. Close the app and open it again, or restart the PC.
* **Menus look like normal Windows menus.** In these cases Windows draws the menus itself:
  * High contrast is on. This is a Windows setting with very strong colors.
  * You use this PC from another computer (a remote desktop session).
  * Another menu tool is running, such as StartAllBack or TranslucentFlyouts.
* **Classic look turned itself off.** This is a safety stop. It happens when the desktop starts three times within two minutes. Turn it on again. If it happens again, leave it off.
* **The theme changes by itself.** **Change by time** is **ON**. Turn it off, or choose other themes for the day and the night.
* **The day or night theme does not come.** Wait 20 seconds. Check the hours. They use the 24-hour clock, and your PC's own time counts.
* **The two color rows are dim.** They show the colors of the theme in use. Choose the **Custom** theme to change them.
* **A color you typed does not show.** Type all six characters. Only `0` to `9` and `a` to `f` count. The color changes after the sixth one.

## 9. WALLPAPER

A wallpaper is the picture behind your desktop icons. On this tab you choose the wallpaper of the mod and how it moves.

![The WALLPAPER tab: the pictures at the left, their movement in the middle and the pauses at the right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-wallpaper.jpg)

**You need:** Nothing else. All changes on this tab show at once.

The mod can show a picture on each screen. It sits between the Windows background and the desktop icons. Your Windows wallpaper setting stays as it is. When you turn **Mod wallpaper** off, your Windows background shows again.

1. On the **WALLPAPER** tab, click **SET UP** beside **Pictures**. A page with the pictures opens.
2. At the top, click the screen you want to change. The main screen is already chosen when the page opens.
3. Click **WINDOWS BACKGROUND**, **THEME PICTURE** or one of your own pictures. It shows at once.

* **ADD PICTURES** adds your own pictures. They can be PNG, JPG, JPEG, BMP or WebP files, up to 100 MB each. You can also drag picture files onto the page. The mod copies them and leaves your files where they are. It shows the first one at once.
* The **X** on one of your pictures removes it. Click the **X**. **SURE?** then shows below the picture for 3 seconds. Click **SURE?** to say yes. The picture goes to the Recycle Bin, where Windows keeps deleted files.
* **OPEN FOLDER** opens the folder `Pictures\Neon Windows Styler\Wallpapers`. It holds only your own pictures. You can also put pictures there yourself.
* The theme pictures are in the folder `%LOCALAPPDATA%\Neon Windows Styler\Themes`. That folder belongs to the mod. While the mod runs, these pictures cannot be deleted or changed. The uninstaller, the tool that removes the mod, removes them.
* Each theme picture has the name of its theme, such as `neon.jpg`. Files such as `neon.map.png` and `neon.map.txt` tell the movement what is where.
* The installer copies these files to your PC. They are about 45 MB. If one is missing, the mod downloads it after you turn **Mod wallpaper** on.
* You can give a theme your own picture. Choose that theme and open the page with the pictures. Click your picture, and then **USE FOR** at the bottom right. Every screen on **THEME PICTURE** then shows your picture with that theme.
* **RESET**, at the same place, brings the mod's picture back. Your file is not changed.
* **THEME PICTURE** changes with the theme. The **Custom** theme shows the Windows background, unless you gave it your own picture.
* A picture fills the screen. What does not fit is cut off at the sides or at the top and bottom.

### Movement

The pictures can move, so they look alive. Lava runs, water glitters, clouds and smoke drift, and lamps flicker. Rain, snow, petals or embers (glowing sparks) fall. Each theme picture has its own movement.

![The theme pictures, one for each theme](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/wallpapers.jpg)

* To stop or start the movement on one screen, open the page with **SET UP**. Click **MOVES** or **STILL** beside the name of that screen.
* **Movement** on the **WALLPAPER** tab is the switch for all screens. When it is off, no screen moves. A screen on **STILL** stays still when you turn it on again.
* To choose another movement, choose the screen and its picture. Then click a name in the row **MOVEMENT**.
* Your choice belongs to that picture. So each of your own pictures can have a different movement. **Nothing** keeps the picture still.
* **Auto** is the movement made for the picture. For your own pictures, the mod makes this movement itself.
* The movement stops by itself during games and full-screen programs. It stops on a screen that a maximized window (one that fills the screen) covers. It also stops while the PC is locked or not in use.
* A stopped picture stands still. It then uses almost none of the PC's computing power (processor time).

### Your own pictures come alive

The mod can find things in your own pictures and make them move. It looks at each picture once, when it shows it for the first time. This look is called the scan. It takes a second or two and happens on your PC. Nothing is sent anywhere.

The mod looks for sky, water, mist and smoke, lamps and fire, and the sun or the moon. Then it moves what it found.

![The WALLPAPER page with the row MOVES IN IT for one of your own pictures](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/wallpaper-moves.jpg)

The row **MOVES IN IT** shows what moves in the picture. Click a name to turn it off or on:

* **SKY**: clouds and northern lights drift.
* **WATER**: waves and glitter.
* **MIST**: mist, smoke and curtains of light.
* **LIGHTS**: lamps glow, fire flickers.
* **SUN**: the sun or the moon glows and has rays.
* **AIR**: snow, petals, sparks, fireflies or dust.

A dark name means it was not found, or you turned it off. You can also turn on things that were not found. The row is there while the screen is on **MOVES** and **Auto** is chosen.

The mod knows colors, shapes and mirror images, but not objects. So it can be wrong. Then click **FIX THE SCAN**, turn that part off, or choose another movement.

### Fix the scan

Here you show the mod what is really in your picture. Use this when the wrong things move.

1. On the page with the pictures, click your picture to choose it.
2. Click **FIX THE SCAN**. Colors on the picture show what the scan found.
3. Click the button for what the wrong place really is, for example **WATER**.
4. Click a brush size. It sets how thick you paint.
5. Drag the mouse over the wrong place to paint it. When you let go, the mod looks at the picture again. That takes a second or two.

You do not have to paint exactly. The mod finds the edges by itself. Places in the picture that look the same often change along with it.

| Color | Button | What moves there |
|---|---|---|
| Blue | **SKY** | Clouds and northern lights |
| Green | **WATER** | Waves and glitter |
| Yellow | **LIGHTS** | Bright things there glow and flicker |
| Violet | **SMOKE** | It drifts like smoke or mist |
| Red | **KEEP STILL** | Nothing |
| None | **ERASE** | Removes your paint there, and the scan decides again |

* Your painted spots are called marks. A stroke is one paint move, from pressing the mouse button to letting go.
* **UNDO** takes back the last stroke. It can take back up to 30 strokes.
* **CLEAR MARKS** removes all marks from this picture. Click it, then click **SURE?**.
* **The mod learns from it.** Your marks are examples for the next pictures you add. A place that looks like one you marked will more likely be judged the same way.
* Pictures that look different hardly change. The mod uses the marks of up to 20 pictures.
* Pictures that the mod already knows stay as they are. To let it look at one again, paint a mark on it.
* **SMOKE** marks count for this picture only.
* Marks and examples stay on your PC, in the folder `%LOCALAPPDATA%\Neon Windows Styler\Movement`.
* When you remove a picture, its marks and what the mod learned from them are removed too.
* The **FIX THE SCAN** button is only there for your own pictures. It is not there for theme pictures. It is also not there for a picture with a movement made by hand.

### Make the movement of a picture by hand


This part is for experts. You do not need it to use the mod. You can describe the movement yourself, in two files called map files.

Put the two files beside the picture, and give them its name. For `lake.jpg`, the files are `lake.map.png` and `lake.map.txt`. The mod then uses them and never changes them. It hides them, so that the folder shows only pictures.

To see the hidden files, open the folder options of File Explorer (the folder window). There, turn off **Hide protected operating system files**.

The mod keeps its own files for your pictures in `%LOCALAPPDATA%\Neon Windows Styler\Movement`. The uninstaller removes that folder. The files of the theme pictures are good examples. They are in the folder `Themes`.

* `lake.map.png` shows where things are. It can be up to 4096 pixels (picture dots) wide.
* It has two halves, one above the other, each with the shape of the picture.
* In the upper half, red is what shines. Green is what is near, and black is the sky. Blue is water.
* In the lower half, red and green give the direction in which something flows. 128 stands still. More is right or down, and less is left or up. Blue is mist or smoke.
* `lake.map.txt` says what moves, one thing on each line. Examples are `water= 1 0.9 0.3` or `move= snow 0 1 0 1 1 1 1 1 1`.
* Without the text file, a map has only the upper half. The movements in the row then use it to hide what is behind something near.

### Every setting: Wallpaper

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Mod wallpaper** | ON shows the pictures you chose. OFF shows your Windows background. Clicking a picture or a movement on the page also turns it on. | ON or OFF | OFF |
| **Pictures** | Opens the page where you choose the picture for each screen. | SET UP | The theme's picture on every screen |

### Every setting: Movement

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Movement** | ON lets the pictures move. OFF keeps them still. | ON or OFF | ON |
| **Strength %** | How strong the movement is. 0 shows no movement, and 200 is twice as strong. | 0 to 200, step 10 | 100 |
| **Speed %** | How fast the pictures move. | 25 to 200, step 25 | 100 |

### Every setting: Pauses

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Pause in games** | Stops the movement on every screen while a game or a full-screen program runs. | ON or OFF | ON |
| **Pause when covered** | Stops the movement of a screen that a maximized window covers. Windows side by side do not count. | ON or OFF | ON |
| **Pause when idle** | Stops the movement while nobody uses the PC. It waits the time of **Start after (min)** on the **IDLE + INTRO** tab. With the idle screen off, it waits 5 minutes. It always stops while the PC is locked. | ON or OFF | ON |

## 10. DESKTOP

This tab changes the mouse pointers and the power buttons on your desktop. Pointers are the arrow or hand you see when you move the mouse.

![The DESKTOP tab: the mouse pointers at the left and the power buttons beside them](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-desktop.jpg)

**You need:** Nothing else. Each change on this tab shows at once.

### Mouse pointers

* Press **Ctrl+Win+Alt+P**. Click **SETTINGS**, then **DESKTOP**.
* Click **Pointers** to open a page with three sets: your own pointers, the theme pointers and the Windows pointers. Click a set to choose it. The mod downloads its theme pointers by itself. The first time, this takes a moment.
* With **Your own**, the mod changes only the blue and purple parts of a pointer. This choice is made for a blue and purple set, such as **Boostd Neon**. The install kit adds that set. With the **NEON** theme, you see the colors of the set itself.

### Power buttons

The power buttons are three round buttons on the desktop: **Recycle Bin**, **Shut down** and **Restart**. A line under them shows the uptime. The uptime is how long the PC has been running. Use the buttons to shut down, restart or clear out deleted files without opening Start.

#### Set up the power buttons

The three buttons form a small triangle. The bin is on top. Shut down is at the lower left. Restart is at the lower right.

![Desktop with a large clock in the middle and the three round power buttons with the uptime line at the bottom right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/desktop.jpg)

1. Open the picker, click **SETTINGS**, then click the **DESKTOP** tab.
2. Set **Power buttons** to **ON**.
3. Look at the bottom right corner of your main screen. If you want the buttons somewhere else, pick another **Corner**.

#### Use the power buttons

* Point at a button to see its name. The bin also shows how many items it holds, or that it is empty.
* Click the bin to open the Recycle Bin. Right-click the bin to empty it. Windows asks you first.
* Save your work first. Then click shut down or restart. If **Click twice** is ON, the button changes color and shows **Click again**. Click the same button once more within 3 seconds.
* To cancel, wait 3 seconds or move the pointer away. A very fast double-click does not count as the second click.
* A restart sets the uptime back to zero. Windows has a setting called fast startup, which makes the PC start faster. With it on, a shut down may not do that.
* The buttons use the colors of your theme. They also use the **Font** from the **THEME** tab.

To move the buttons by hand:

1. Set **Drag to move** to **ON**.
2. Drag the buttons. To drag, hold the left mouse button, move the mouse, and let go.
3. Set **Drag to move** to **OFF**.

The place you dragged to is kept until you change **Corner**, **X position** or **Y position**. If you set all three back to what they were when you dragged, the dragged place comes back.

### Every setting: Mouse pointers

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Mouse pointers** | Shows the pointers chosen below, instead of the pointers you chose in Windows. OFF brings back the pointers you chose in Windows. Your pointer files and your Windows choice are not changed. | ON or OFF | ON |
| **Pointers** | **Your own** gives the blue and purple parts of your pointers the theme colors. This works for animated pointers too. **Theme pointers** are the mod's own set. They always use the theme colors. **Windows pointers** are the white pointers that come with Windows. | Your own, Theme pointers, Windows pointers | Your own |

### Every setting: Power buttons

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Power buttons** | The main switch for the power buttons. ON shows the three round buttons on the desktop. OFF removes them. | ON or OFF | ON |
| **Show uptime** | Shows a line under the buttons with the time since Windows started, such as Up 5h 33m. After 24 hours, days are added. OFF shows only the buttons. | ON or OFF | ON |
| **Click twice** | ON: shut down and restart need a second click on the same button within 3 seconds. So one click by mistake does nothing. OFF: one click shuts down or restarts at once. This does not change the Recycle Bin button. | ON or OFF | ON |
| **Confirm color** | The color of a button and its label while it waits for the second click. It is also the color of the message when an action fails. Click it to choose the color on the color wheel, or type its code there. | Any color | `#ff5a6e` |
| **Size %** | How big the buttons and their text are. 100 is normal. Lower numbers make them smaller. Higher numbers make them bigger. | 50 to 300, step 10 | 100 |
| **Opacity %** | How solid the buttons and text look. 100 is fully solid. Lower numbers let the wallpaper show through. | 10 to 100, step 5 | 100 |

### Every setting: Power buttons place

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Corner** | Where the buttons sit on the main screen. Bottom right, Bottom left, Top right and Top left put them in that corner, where the taskbar does not cover them. Custom puts them where X position and Y position say. Those are counted from the left and top of the screen. | Bottom right, Bottom left, Top right, Top left, Custom | Bottom right |
| **X position** | Side-to-side place in pixels. A pixel is one dot on the screen. With a corner, a higher number moves the buttons further from that side. With Custom, it is the left edge of the buttons, so a higher number moves them right. | 0 to 4000, step 8 | 24 |
| **Y position** | Up-and-down place in pixels. With a corner, a higher number moves the buttons further from the top or bottom. With Custom, it is about where the shut down and restart row starts. The bin is above that row. So a higher number moves them down. | 0 to 2000, step 8 | 24 |
| **Layer** | Desktop keeps the buttons behind your windows, on the desktop. On top keeps them above your windows, so they are always in reach. | Desktop, On top | Desktop |
| **Drag to move** | ON lets you drag the buttons with the mouse. A faint dark box shows the area to drag. The buttons do not click. Set it to OFF when they are where you want them. | ON or OFF | OFF |

### If it does not work

* **The pointers keep their old color.** With **Your own**, only the blue and purple parts change color. For a set that always has the theme colors, choose **Theme pointers**. Windows can also reload the pointers, for example after you change their size. If they then show their old colors, turn **Mouse pointers** off and on.
* **There are no buttons.** Check that **Power buttons** is **ON**. With **Layer** on **Desktop**, open windows cover the buttons. Show the desktop to see them.
* **The buttons are hidden while a game or fullscreen program runs.** This is game mode. See the **GAME** tab.
* **They are in the wrong place.** Pick a **Corner**. Then set **X position** and **Y position** to small numbers, such as 24 and 80. With a corner, these numbers are distances from its sides. They count in place of the spot you dragged them to. If the saved place is on no screen, the buttons show in the middle of the main screen.
* **A click does nothing.** Set **Drag to move** to **OFF**. If **Click twice** is ON, shut down and restart need the second click.
* **A button shows that it failed or did not open.** Windows refused the action. Use the Start menu instead.

## 11. CLOCK

This tab gives you a large clock on your desktop. It shows the weekday, the date and the time. You can read them without looking down at the taskbar.

Part of this tab also sets the clock of the idle screen. The idle screen is the screen saver of the mod. Both clocks get their colors from your theme. A theme is a pair of colors for the whole mod. Each ready theme also has its own picture. You choose it on the **THEME** tab.

The settings are in groups. Each group changes these clocks:

* **Desktop clock**: only the clock on the desktop.
* **Desktop and idle clock**: both clocks.
* **Desktop clock place**: only the clock on the desktop.

The idle screen has its own clock sizes. You find them under **Idle clock size** on the **IDLE + INTRO** tab.

All changes on this tab show at once. You never need **RESTART EXPLORER TO APPLY** here. The cooler screen has its own clock settings, see the **LCD** tab.

![The CLOCK tab with the groups Desktop clock, Desktop and idle clock, Desktop clock place, and Timer](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-clock.jpg)

**You need:** **Clock, idle screen, popups** on the **THEME** tab set to **ON**.

### Set up the desktop clock

The desktop clock shows the weekday, the date and the time on your wallpaper. The wallpaper is the picture behind your desktop icons.

![A desktop with the large neon clock above the taskbar](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/desktop.jpg)

1. Press `Ctrl+Win+Alt+P`. The picker opens. It is the neon window where you change everything.
2. Click **SETTINGS**. You see tabs along the top.
3. Click the **THEME** tab.
4. Set **Clock, idle screen, popups** to **ON**.
5. Click the **CLOCK** tab.
6. Set **Desktop clock** to **ON**.
7. Close the picker to see the clock. It starts near the middle of the main screen.

### Use the desktop clock

At the start you cannot move the clock. This is because **Drag to move** is **OFF** and **Back to start** is **ON**. To drag means: hold the left mouse button, move, let go.

To move the clock:

1. On the **CLOCK** tab, set **Back to start** to **OFF**. If you moved the clock before, it jumps back to that place.
2. Set **Drag to move** to **ON**. A faint dark box shows the area you can drag.
3. Close the picker, so it does not cover the clock.
4. If other windows cover the clock, press **Windows+D** to show the desktop.
5. Drag the clock to where you want it. The new place is saved when you let go.

To keep the clock there:

1. Open the picker and click the **CLOCK** tab.
2. Set **Drag to move** to **OFF**. The clock stays where it is, and your clicks go through it.
3. Leave **Back to start** at **OFF**. If you set it to **ON**, the clock goes to its starting place.

To put the clock back in its starting place:

1. On the **CLOCK** tab, set **Back to start** to **ON**. The clock goes there at once, even if **Drag to move** is **OFF**.
2. Leave it **ON** to keep the clock there.

**Back to start** does not erase the place you dragged the clock to. If you set it to **OFF** again, the clock returns to that place. To replace the saved place, drag the clock somewhere else.

The mod remembers the place as a distance from the middle of the screen. That screen is the one you choose with **Monitor**. If you choose another screen, the clock takes the same place on that screen.

### See the timer on the desktop

A timer of the launcher wheel can show the time left on your desktop. It is there only while a timer runs.

1. Click the **CLOCK** tab.
2. Set **Timer on the desktop** to **ON**.
3. Start a timer with the launcher wheel. The time left counts down below the clock, with a bar that gets shorter.

With the visualizer under the clock, the timer stands below the visualizer. If there is no room below, the timer stands above the clock. If **Desktop clock** is **OFF**, the timer stands alone at the clock's place. The timer needs **Clock, idle screen, popups** on the **THEME** tab.

### Pick a clock style

A style is the way the clock looks. The desktop clock and the idle screen's clock share one style, in your theme's colors.

![The eight clock styles besides Neon: Analog, Rings, Stacked, Neon tube, Digital, Flip cards, One line and Words](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/clock-styles.jpg)

1. On the **CLOCK** tab, find **Clock style** under **Desktop and idle clock**.
2. Click it. A page opens with a picture of each style. The pictures use your theme, your clock options and the time now.
3. Click the style you want. To keep the old one, click **BACK** instead.

| Style | What it looks like | Its seconds |
|---|---|---|
| **Neon** | The weekday above the date and a large time. | A bar under the time. |
| **Analog** | A round clock with hands and the date inside. | A thin hand. |
| **Rings** | Three rings around the time: hours, minutes and seconds. | The outer ring. |
| **Stacked** | Large hours above large minutes, with the date at the right. | The upright line. |
| **Neon tube** | Hollow numbers, like a neon sign. | A line under the time. |
| **Digital** | Numbers made of glowing bars. | A line under the time. |
| **Flip cards** | Each number has its own card. A card flips over when its number changes. | A line under the cards. |
| **One line** | The time with the weekday and date next to it. | The upright line. |
| **Words** | The time in English words, such as TWENTY-FOUR PAST TEN. | A line under the words. |

The settings on this tab are described for **Neon**. The other styles use them like this:

* **Time size %** and **Overall size %** both change the size of the whole clock.
* **Weekday size** and **Date size** set how big these two are compared with the rest of the clock.
* **Analog** and **Rings** make the weekday and date smaller if they do not fit inside. These two styles do not use **Space below weekday**.
* **Analog**, **Rings**, **Stacked**, **Digital** and **Words** shorten the weekday, such as SAT.
* **Neon tube** draws the weekday in the second theme color. With **Gradient** it draws it faded.
* **Analog** and **Words** do not change with **24-hour clock**.
* **Seconds bar** turns the seconds of every style on or off.

### Every setting: Desktop clock

These settings change only the clock on the desktop. Use them to turn it on and set its size and looks. A setting with ON or OFF is a switch.

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Desktop clock** | Puts the clock on your desktop or takes it away. It needs **Clock, idle screen, popups** on the **THEME** tab. It does not change the idle screen. | ON or OFF | ON |
| **Overall size %** | Makes the date, time and seconds bar bigger or smaller together. It does not change the weekday, which has **Weekday size**. | 50 to 300, step 10 | 150 |
| **Time size %** | Changes the size of only the time, AM or PM, seconds bar and small slanted marks. It works on top of **Overall size %**. | 30 to 200, step 5 | 75 |
| **Weekday size** | Makes the weekday name bigger or smaller. **Overall size %** does not change it. | 40 to 200, step 5 | 100 |
| **Weekday color** | **Text color** draws the weekday in the theme's text color. **Gradient** fades it from a light shade of the first theme color to a light shade of the second. | Text color, Gradient | Text color |
| **Space below weekday** | The gap between the weekday and what is under it. 0 is the smallest gap. A higher number moves them apart. | 0 to 100, step 5 | 30 |
| **Date size** | Makes the date bigger or smaller. | 14 to 70, step 2 | 34 |
| **Glow %** | How strong the colored light around the text is. It uses the first theme color. 0 is no glow and 100 is the strongest. | 0 to 100, step 10 | 90 |
| **Shadow %** | A dark shadow and thin dark edge around the clock. It helps you read it on a bright wallpaper. 0 is none and 100 is the darkest. | 0 to 100, step 10 | 80 |

### Every setting: Desktop and idle clock

These settings change both clocks. Use them to choose the style and what the clocks show.

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Clock style** | The look of both clocks. See "Pick a clock style" above. | Neon, Analog, Rings, Stacked, Neon tube, Digital, Flip cards, One line, Words | Neon |
| **24-hour clock** | **ON** shows 14:00. **OFF** shows 2:00 with PM. | ON or OFF | OFF |
| **Seconds bar** | A bar under the time that fills up once a minute. **OFF** removes the moving bar and its dot. The thin line and slanted marks stay. | ON or OFF | ON |
| **Show weekday** | Shows or hides the weekday name. | ON or OFF | ON |
| **Weekday font** | The font, or letter shape, of the weekday. Click the value and choose from the list of fonts on your PC. The pictures in this guide show the font Anurati, which does not come with the mod. | The name of an installed font | `Bahnschrift` |
| **Letter spacing** | Room between the letters of the weekday. 0 is normal. A higher number spreads the letters out. | 0 to 100, step 5 | 40 |
| **Show date** | Shows or hides the date. | ON or OFF | ON |
| **Date style** | How the date is written. The picker shows each choice with today's date. You can pick short month and day (DEC 25). You can pick full month, day and year (DECEMBER 25, 2026). You can pick numbers as month/day/year (12/25/2026). | like DEC 25, like DECEMBER 25, 2026, like 12/25/2026 | like DECEMBER 25, 2026 |

### Every setting: Desktop clock place

These settings say where the desktop clock sits and if you can move it.

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Monitor** | The screen the clock is on. 0 is the main screen. 1 to 4 are the numbers that Windows uses inside. They can differ from the numbers in the Windows display settings. If that screen is not connected, the main screen is used. | 0 to 4 | 0 |
| **Layer** | **Desktop** keeps the clock on the desktop, behind your program windows. **On top** keeps it in front of your windows. | Desktop, On top | Desktop |
| **Drag to move** | ON lets you drag the clock with the mouse, if **Back to start** is OFF. A faint dark box shows the area to drag. OFF keeps it in place, and your clicks go through it. | ON or OFF | OFF |
| **Back to start** | **ON** holds the clock at its starting place, and you cannot drag it. **OFF** returns it to the place you last dragged it to. | ON or OFF | ON |

### Every setting: Timer

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Timer on the desktop** | While a timer of the launcher wheel runs, shows the time left below the desktop clock, in the clock's style and colors. | ON or OFF | ON |

### If it does not work

* **There is no clock on the desktop.** Set **Clock, idle screen, popups** on the **THEME** tab to **ON**. Then set **Desktop clock** on the **CLOCK** tab to **ON**.
* **The clock cannot be dragged.** Set **Back to start** to **OFF**. Then set **Drag to move** to **ON**.
* **The clock is hidden behind windows.** Press **Windows+D**, or set **Layer** to **On top**.
* **The clock is on the wrong screen.** Change **Monitor**. If it is still not where you expect, set **Back to start** to **ON**.
* **The clock is gone while you play a game.** Game mode hides it, see the **GAME** tab.
* **The weekday is in a different font than you chose.** The font may be gone from Windows. Click **Weekday font** and choose another one.

## 12. IDLE + INTRO

This tab has two separate things. The **idle screen** is a large clock that covers one screen when you leave the PC alone. The **boot intro** is a neon title that greets you when you sign in to Windows. You can use one without the other. The tab also sets the size of the idle screen's clock.

![The IDLE + INTRO tab: idle screen, background, idle clock size and boot intro settings, with PLAY INTRO at the bottom](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-idle.jpg)

**You need:** for the idle screen, **Clock, idle screen, popups** ON on the **THEME** tab. For the boot intro, you need nothing else.

All changes on this tab work at once. None of them needs **RESTART EXPLORER TO APPLY**.

### Idle screen

The idle screen shows the time on a dark, softly glowing background in the theme colors. Use it for a nice big clock while you are away. The clock moves slowly, so nothing stays lit in the same place.

![The idle screen: the day, the date and the time in glowing letters on a dark background](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/idle-screen.jpg)

#### Set it up

1. Press `Ctrl+Win+Alt+P` to open the picker.
2. Click **SETTINGS**, then the **THEME** tab.
3. Set **Clock, idle screen, popups** to **ON**.
4. Click the **IDLE + INTRO** tab.
5. Set **Idle screen** to **ON**.
6. Set **Start after (min)** to the number of minutes you want.

#### Use it

* It appears by itself. To leave it, move the mouse, click or press a key.
* To see it now, set **Idle screen** to **ON**. Then change one of its settings on this tab. It shows for about 5 seconds.
* On the main screen it covers the picker. Wait before you click again.
* When you switch **Ignition startup** from OFF to ON, you see the ignition. That is the clock lighting up.
* The clock's sizes are under **Idle clock size** on this tab.

#### Every setting: Idle screen

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Idle screen** | Turns the idle screen on or off. It is a full screen clock that shows when you leave the PC alone. It needs **Clock, idle screen, popups** on the **THEME** tab. | ON or OFF | ON |
| **Start after (min)** | How long you must leave the mouse and keyboard alone before the idle screen shows. In minutes. A low number brings it up after a short pause. A high number waits much longer. | 1 to 120 | 2 |
| **Screen on (min)** | How long the mod stops Windows from turning the screen off. In minutes, counted from when the idle screen appears. 0 leaves that to Windows. A higher number keeps the clock visible longer. | 0 to 240, step 5 | 0 |
| **Not in video/games** | ON keeps the idle screen away while a video plays, or a program keeps the screen awake. It also stays away while a full screen program or game runs. OFF lets the idle screen cover them. Even then, it never starts while the PC is locked or the screen is off. | ON or OFF | ON |
| **Ignition startup** | ON makes the idle screen's clock light up like a car dashboard when you sign in. This lasts a few seconds. It needs **Idle screen** ON and **Boot intro** OFF. **Not in video/games** can hold it back. | ON or OFF | ON |
| **Monitor** | Which screen shows the idle screen. Only that screen is covered. 0 is the main screen. 1 to 4 are the numbers that Windows uses inside. They can differ from the numbers in the Windows display settings. If that number is not connected, the main screen is used. | 0 to 4 | 0 |

#### Every setting: Background

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Darkness %** | How solid the whole idle screen is, clock included. 100 hides the desktop completely. A lower number lets the desktop show through and makes the clock fainter. | 20 to 100, step 5 | 100 |
| **Glow %** | How strong the colored light in the background is. This light slowly brightens and fades. 0 removes it, 100 is normal, higher is brighter. The glow right around the clock does not change. | 0 to 200, step 10 | 100 |
| **Pulse seconds** | How long the glow takes to brighten and fade one time. A low number pulses fast, a high number slowly. | 2 to 60 | 9 |

### Set up the idle screen's clock

The idle screen has its own copy of the clock, with its own sizes. So you can make it bigger without changing the desktop clock.

1. Click the **IDLE + INTRO** tab.
2. Set **Idle screen** to **ON**.
3. Change the settings under **Idle clock size**. While **Idle screen** is **ON**, a new size shows the idle screen for about 5 seconds.
4. To change what the clock shows, click the **CLOCK** tab. Change the settings under **Desktop and idle clock**. You see these changes the next time the idle screen appears.

Some desktop clock settings do nothing to this clock. These are **Weekday color**, **Space below weekday**, **Date size**, **Glow %** and **Shadow %**. Its weekday is always in the text color. This clock works even if **Desktop clock** is **OFF**.

#### Every setting: Idle clock size

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Overall size %** | Makes the idle screen's date, time and seconds bar bigger or smaller together. It does not change the desktop clock or the weekday. | 50 to 300, step 10 | 190 |
| **Time size %** | Changes the size of only the idle screen's time, AM or PM, seconds bar and slanted marks. It works on top of **Overall size %**. | 30 to 200, step 5 | 100 |
| **Weekday size** | Makes the weekday name bigger or smaller, on the idle screen's clock only. | 40 to 200, step 5 | 110 |

### Boot intro

The boot intro is a short welcome when you sign in. It fills one screen with your title and a smaller line under it. Then it fades away.

![Boot intro in the Ignition style: a large title, a two-color line and a small line of text on a black screen](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/intro.jpg)

#### Set it up

1. Press `Ctrl+Win+Alt+P` to open the picker.
2. Click **SETTINGS**, then the **IDLE + INTRO** tab.
3. Set **Boot intro** to **ON**.
4. Change **Title** and **Subtitle** if you like.
5. Click **Style** and pick one of the pictures.
6. Click **PLAY INTRO** at the bottom of the tab to see the result.

#### Use it

* It plays once each time you sign in.
* While **After unlock** is **ON**, it also plays after each unlock. Unlock means getting back into a locked PC.
* To skip it, press a key or click. Moving the mouse does not skip it.
* It does not play at sign-in over a full screen game or a presentation (a slide show).
* It also does not play at sign-in if the mod starts more than 5 minutes after you signed in.
* **PLAY INTRO** shows it at any time, also while **Boot intro** is **OFF**.

#### Every setting: Boot intro

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Boot intro** | ON shows a full screen neon title in the theme colors once when you sign in. It replaces **Ignition startup**. It does not need the idle screen. | ON or OFF | OFF |
| **After unlock** | ON also plays the intro each time you unlock the PC. It does not play over a full screen game or a presentation. This switch does nothing while **Boot intro** is OFF. | ON or OFF | ON |
| **Title** | The large word in the middle of the intro. Click the value, type, and press **Enter**. If it is empty, no title shows. | Any text | `NEON` |
| **Subtitle** | The small line under the title. Click the value, type, and press **Enter**. If it is empty, no line shows. | Any text | `SYSTEMS ONLINE` |
| **Style** | The moving picture behind the words. Ignition: a two-color line opens across under the title. Scanline: a beam moves down the screen and leaves a grid. Pulse: rings spread from the middle. | Ignition, Scanline, Pulse | Ignition |
| **Seconds** | How long the intro stays before it fades out. A low number is a quick flash. A high number keeps the title longer. | 2 to 20 | 5 |
| **Sound** | ON plays a sound when the intro starts. The sound stops when the intro ends or you skip it. Windows may also play its own sign-in sound. | ON or OFF | OFF |
| **Sound file** | The sound (a .wav file) that plays with the intro when **Sound** is ON. Click it to see the sounds. Click one to choose it and hear it. **ADD A SOUND FILE** copies your own file into the folder `Music\Neon Windows Styler`. The page shows every .wav file in that folder. The X at the right of the row goes back to the Windows sign-in sound. **Not found** means the file was moved or deleted. Then nothing plays. | A .wav file | Windows sign-in sound |
| **Monitor** | Which screen shows the intro. 0 is the main screen. 1 to 4 are the numbers that Windows uses inside. They can differ from the numbers in the Windows display settings. If that number is not connected, the main screen is used. | 0 to 4 | 0 |

The mod brings eight sounds: Neon Arcade, Drop, Glass, Ignition, Pulse, Rise, Scan and Welcome. It makes them when you first open the page of sounds. If you delete one from the folder, it stays gone. To get all eight back, delete the whole folder.

### If it does not work

* **The idle screen never appears.** Check two switches and set both to **ON**. They are **Clock, idle screen, popups** on the **THEME** tab, and **Idle screen**.
* **The idle screen stays away although the PC is idle.** Idle means nobody is using it. With **Not in video/games** ON, some things hold the idle screen back. These are a video, a full screen program, or a program that keeps the screen awake. Close it, or turn the switch off.
* **The screen turns off or locks before the idle screen appears.** Set **Start after (min)** lower than the Windows screen-off and lock times.
* **The idle screen appears, then the screen soon turns off.** Raise **Screen on (min)**.
* **No ignition startup when you sign in.** Turn **Boot intro** off. Check that **Idle screen** and **Ignition startup** are **ON**.
* **The boot intro does not appear right after you turn it on.** This is normal. Click **PLAY INTRO**, or sign out and back in.
* **The boot intro makes no sound.** Set **Sound** to **ON**. If **Sound file** shows **Not found**, choose another sound. Or click the X in that row to use the Windows sign-in sound. If Windows has no sign-in sound set, that choice is silent.
* **It shows on the wrong screen.** Change **Monitor** in the settings of the idle screen or the boot intro. Try the next number.

## 13. POPUPS

This tab sets the small things that pop up on your screen. These are the volume popup, sound device switching, the lock key popup, the microphone popup and the download cards. A popup is a small box that shows for a moment. What moves with your music is on the **MUSIC** tab. Every change on this tab shows at once. You do not need to restart Explorer, the part of Windows that draws the taskbar.

![The POPUPS tab: the volume popup at the left, sound devices and the lock key popup in the middle, downloads and the microphone at the right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-popups.jpg)

**You need:** **Clock, idle screen, popups** set to **ON** on the **THEME** tab. This is for the volume popup, sound device switching, the lock key popup and the microphone popup. The download watcher needs nothing else.

### Volume popup

This is a neon popup in your theme colors. It shows how loud the sound is, or that the sound is muted (turned off).

![The volume popup with a speaker sign, a bar and the number 22](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/volume-popup.jpg)

#### Set it up

The picker is the neon window where you change everything.

1. Press `Ctrl+Win+Alt+P` to open the picker.
2. Click **SETTINGS**. You see the tabs, which are pages along the top.
3. Click the **THEME** tab.
4. Set **Clock, idle screen, popups** to **ON**.
5. Click the **POPUPS** tab.
6. Set **Volume popup** to **ON**.
7. Press a volume key. The popup appears.

#### Use it

* Press the volume up, volume down or mute key. Volume up also turns mute off.
* You can change the volume another way too, for example with a slider. The popup shows that too.
* Click the popup to get a slider for each program that plays sound, up to 8 of them. Those playing now come first. The volume of the whole PC stays on top.
* Click or drag on a slider, or turn the mouse wheel over a row. Click the small speaker to mute a program. The popup closes about 2 seconds after the mouse leaves it, or when you click somewhere else.
* Keep **Volume popup** set to **ON**. Then change **Click for each program**, **Volume key step %**, **Time on screen (ms)**, **Size %**, **Position**, **Distance from edge** or **Monitor**. A preview appears, so you see how it looks.

#### Every setting: Volume popup

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Volume popup** | ON shows the neon volume popup when the volume or mute changes, from the keys or any other way. OFF leaves only the Windows popup. The lock key popup and sound device switching still work. | ON or OFF | ON |
| **Replace Windows popup** | ON hides the Windows volume popup, and the mod handles the volume up, down and mute keys. The mod is this program, Neon Windows Styler. OFF leaves the keys to Windows, so both popups show. It only works while **Volume popup** is ON. | ON or OFF | ON |
| **Click for each program** | ON lets you click the volume popup to get a slider for each program that plays sound. OFF makes clicks go through the popup to what is behind it. It only works while **Volume popup** is ON. | ON or OFF | ON |
| **Volume key step %** | How far one press of a volume key moves the volume. Low numbers give small steps. High numbers give big jumps. It only works while **Volume popup** and **Replace Windows popup** are both ON. It is also the step of the mouse wheel over the unfolded popup. | 1 to 20 | 2 |
| **Time on screen (ms)** | How long the popup stays before it fades away. It counts in thousandths of a second: 1000 is one second. It also sets this time for the lock key and sound device popups. | 300 to 5000, step 100 | 1300 |
| **Size %** | A higher number makes the popup bigger, a lower number makes it smaller. It also sizes the other small popups, such as lock keys and sound device. | 40 to 200, step 5 | 75 |
| **Position** | **Bottom** shows the popup in the middle, at the bottom of the screen, clear of the taskbar. **Top** shows it in the middle, at the top of the screen. The other small popups follow it. | Bottom, Top | Bottom |
| **Distance from edge** | The gap between the popup and the edge you chose in **Position**. This is the edge of the free screen area, without the taskbar. 0 is right at that edge. A higher number moves it toward the middle of the screen. | 0 to 300, step 4 | 24 |
| **Monitor** | Which screen shows the popup. 0 is the main screen. Other numbers are the numbers Windows gives your screens. If that screen is not connected, the main screen is used. | 0 to 4 | 0 |

### Sound device switching

A sound device is what you hear sound from, such as speakers or a headset. With one shortcut (keys pressed together), Windows moves to the next sound device. A popup shows its name.

![Popup with a headset sign and the name of the sound device now in use](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/sound-popup.jpg)

#### Set it up

1. Press `Ctrl+Win+Alt+P` to open the picker.
2. Click **SETTINGS**.
3. Click the **THEME** tab.
4. Set **Clock, idle screen, popups** to **ON**. **Volume popup** can be on or off.
5. Click the **POPUPS** tab.
6. Click **Sound devices**. A list opens.
7. Click **All devices**.
8. Click **BACK**.
9. Press **Ctrl+Alt+S** a few times. The popup shows the name of each device.

To use only some devices:

1. Click **Sound devices**.
2. Turn **ON** the devices you want.

**Switch keys** starts as `S`, which means **Ctrl+Alt+S**. To change the keys:

1. Click **Switch keys**.
2. Delete the old text.
3. Type the new keys.
4. Press **Enter**.

#### Use it

* Press **Ctrl+Alt+S**, or your own keys. Each press takes the next device in the list.
* Windows then uses that device for sound and for calls. A program set to its own device may not follow.

#### Every setting: Switch sound device

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Sound devices** | The devices the shortcut goes through, in the order you turned them on. Click it and turn devices on or off in the list. The names come from your sound hardware, as the popup shows them. A device that is on but not connected stays in the list and is skipped. **All devices** means every connected output device (one that plays sound). | Any of your devices | All devices |
| **Switch keys** | The shortcut that switches to the next device. One letter or digit means Ctrl+Alt and that key. You can also type keys such as Ctrl+F9. If you leave it empty, switching is off. | A letter such as `S`, or keys | `S` |

### Lock key popup

Caps Lock, Num Lock and Scroll Lock are keys that stay on until you press them again. This short popup tells you when one of them changes, so you are not surprised.

![The lock key popup with a lock sign, the words CAPS LOCK and ON](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/capslock-popup.jpg)

#### Set it up

1. Press **Ctrl+Win+Alt+P**. Click **SETTINGS**, then **THEME**.
2. Set **Clock, idle screen, popups** to **ON**.
3. Click the **POPUPS** tab.
4. Set **Lock key popup** to **ON**.
5. Press **Caps Lock** to see the popup.

The popup uses the size, screen position and time of the volume popup above.

#### Every setting: Lock key popup

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Lock key popup** | Shows a short popup when Caps Lock, Num Lock or Scroll Lock changes. Needs **Clock, idle screen, popups** on. | ON or OFF | ON |

### Microphone popup

One shortcut (keys pressed together) mutes your microphone, which means turns it off, and turns it on again. A popup shows **MIC OFF** or **MIC ON**.

#### Set it up

1. Press **Ctrl+Win+Alt+P**. Click **SETTINGS**, then **THEME**.
2. Set **Clock, idle screen, popups** to **ON**.
3. Click the **POPUPS** tab.
4. Set **Microphone popup** to **ON**.
5. Press **Ctrl+Win+Alt+M**. The popup appears.

#### Use it

* Press **Ctrl+Win+Alt+M**, or your own keys. It works on the microphone Windows uses by default, also the one for calls.
* The popup also shows when the microphone is muted some other way, such as in the Windows settings or with a button on a headset.
* After you muted it with the shortcut, a small **MIC OFF** sign stays at the top of the screen until the microphone is on again.
* With no microphone, the popup shows **NO MICROPHONE**.

The popup uses the size, screen position and time of the volume popup above.

#### Every setting: Microphone

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Microphone popup** | ON turns on the microphone shortcut, popup and sign. Needs **Clock, idle screen, popups** on. | ON or OFF | ON |
| **Microphone key** | The shortcut that mutes and unmutes the microphone. If you leave it empty, the shortcut is off. The popup still shows changes made elsewhere. | Keys such as `Ctrl+Win+Alt+M` | `Ctrl+Win+Alt+M` |
| **Sign while muted** | ON keeps a small red **MIC OFF** sign at the top of the screen while the microphone is muted by the shortcut. | ON or OFF | ON |

### Download watcher

A download is a file you get from the internet. Small cards above the taskbar clock show your downloads. You are also told when one finishes. If your taskbar is not at the bottom, the cards stand at the bottom right of the main screen.

![Two browser download cards above the taskbar clock, each with file name, size so far and speed](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/dl-cards.jpg)

#### Set it up

1. Press **Ctrl+Win+Alt+P**. Click **SETTINGS**, then **POPUPS**. Set **Download watcher** to **ON**.
2. If you also want a Windows notification (a small message from Windows), set **Notify when done** to **ON**.
3. Start a download. You see a card.

#### Use it

* A browser card shows the size so far and the speed. A browser is the program you use for websites.
* A Steam card shows the size of the whole download. Steam and Epic Games are programs for getting games.
* No card shows a percent. Epic Games shows only a notice when done.
* Browser downloads are seen only in your **Downloads** folder. A new file that something else puts there is reported too.
* At most three cards show. The last one says how many more there are.
* Click the minus on a card to shrink the cards to a small pill, a small rounded shape.
* Click the pill to bring the cards back.
* Click a card to open the Steam downloads page or your **Downloads** folder.
* For a browser download, click its **DONE** card or its notification. You see the file in its folder.
* The cards are on the main screen. They hide during fullscreen games, videos and presentations. Fullscreen means it fills the whole screen.

![The download cards shrunk to a small pill above the clock that shows the downloaded size](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/dl-pill.jpg)

![A download card marked DONE behind a Windows notification that names the file](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/dl-done.jpg)

#### Every setting: Downloads

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Download watcher** | Shows a card for Steam and browser downloads. Tells you when a Steam, Epic Games or browser download finishes. When off, there are no cards and no notices. | ON or OFF | ON |
| **Notify when done** | When on, a Windows notification names each finished download. When off, only the short **DONE** card shows. Needs **Download watcher** on. | ON or OFF | ON |

### If it does not work

* **No volume popup.** Check that **Clock, idle screen, popups** on the **THEME** tab is **ON**. Check that **Volume popup** is **ON** too.
* **The Windows popup still shows.** Set **Replace Windows popup** to **ON**.
* **A volume key does not move by your step while an administrator window is in front.** An administrator window belongs to a program with extra rights. Windows does not pass those key presses to the mod. Click another window first.
* **The shortcut does nothing.** Check **Clock, idle screen, popups** and **Switch keys**. If the row shows **TAKEN**, another program uses those keys. Type other keys. The **HEALTH** page shows the same as **TAKEN BY ANOTHER APP**.
* **New keys are not accepted.** Use **Ctrl**, **Alt**, **Shift** or **Win** with a letter, a digit or F1 to F24, joined by `+`. If the mod cannot read your text, the old keys stay.
* **The popup says Not found. Check the settings.** No connected device matches **Sound devices**. Click **Sound devices** and check which devices are on. Or click **All devices**.
* **A device is skipped.** It is not connected, or its name is not in **Sound devices**.
* **The popup says Windows couldn't switch.** Windows refused the change. Choose the device in the Windows sound settings.
* **No download card shows.** Save the file to your **Downloads** folder. Leave fullscreen.
* **No notification shows.** Set **Notify when done** to **ON**. Check that Windows notifications are not turned off.
* **The microphone shortcut does nothing.** Check **Clock, idle screen, popups**, **Microphone popup** and **Microphone key**. If the row shows **TAKEN**, type other keys.
* **No lock key popup.** **Lock key popup** on this tab must be **ON**. **Clock, idle screen, popups** on the **THEME** tab must be **ON** too.

## 14. MUSIC

This tab is about what you see while music plays. It has a card that shows the song. It also has a visualizer, which is a picture that moves with the sound. You can use either one without the other. Every change on this tab shows at once.

![The MUSIC tab: the now-playing card at the left, the visualizer in the middle and the places of both at the right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-music.jpg)

**You need:** Nothing else. A cooler screen is a small screen on the part that cools your PC. To see the song there, you also need SignalRGB. You also need **Follow the theme** on the **RGB** tab and **Neon face on the screen** on the **LCD** tab. The neon face is what the mod draws on that screen.

### Now-playing card

A small glass card on the desktop that shows what is playing. It has the song, the artist and the cover (the song's picture). Some programs show their song in the Windows volume and media panel. That is the Windows box with the volume and the play buttons. The card works with every such program, such as Spotify and most web browsers.

![The now-playing card: cover, song, artist, a progress bar and three buttons](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/now-playing.jpg)

#### Set it up

1. Press `Ctrl+Win+Alt+P`. The picker, the mod's neon window, opens.
2. Click **SETTINGS**. You see the tabs.
3. Click the **MUSIC** tab. You see its settings.
4. Set **Now-playing card** to **ON**.
5. Play a song. The card appears at the bottom left of your main screen.

#### Use it

* The round button pauses and plays. The buttons beside it go to the previous and the next song. A dim button means that the player does not allow it right now.
* The card fades out when nothing plays. With **Keep while paused** on, it stays while a song is paused.
* When several programs play, it shows the one that Windows shows in its own media panel.
* A song without a cover shows a music note instead. A player that does not tell the time shows no progress bar.
* A long title ends in three dots.

To move the card, you drag it. To drag, hold the left mouse button, move, and let go.

1. Set **Back to start** to **OFF**.
2. Set **Drag to move** to **ON**.
3. Play a song, so that the card shows.
4. Drag the card to a new place. Hold it anywhere but on its three buttons. It remembers the spot.
5. Set **Drag to move** to **OFF**. The three buttons still work.

**The song on a cooler screen:** set **Song on the cooler** to **ON**. While a song plays, the neon face shows its title and artist. They take the place of your own text under the picture. Your text comes back when the music stops. The cover does not show there.

To turn the card off, set **Now-playing card** to **OFF**. To hide it only in games, use **Now-playing card** on the **GAME** tab.

#### Every setting: Now-playing card

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Now-playing card** | ON shows the card while a song plays. OFF removes it. | ON or OFF | OFF |
| **Show the cover** | ON shows the picture of the song or album. OFF leaves it out, and the card gets narrower. | ON or OFF | ON |
| **Progress bar** | ON shows a bar with the time played and how long the song is. OFF leaves it out. | ON or OFF | ON |
| **Buttons** | ON shows the buttons for the previous song, play or pause, and the next song. OFF leaves them out. | ON or OFF | ON |
| **Keep while paused** | ON keeps the card on the screen while a song is paused. OFF hides it until the song goes on. | ON or OFF | ON |
| **Size %** | A higher number makes the whole card bigger. A lower number makes it smaller. | 50 to 300, step 10 | 100 |
| **Opacity %** | How solid the card is. 100 is solid. A lower number lets you see more of what is behind it. | 10 to 100, step 5 | 100 |
| **Song on the cooler** | ON shows the song on the neon face of a cooler screen while it plays. It takes the place of your own text under the picture. OFF leaves your text there. **Now-playing card** must be ON for this. | ON or OFF | OFF |

#### Every setting: Card place

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Monitor** | Which screen the card starts on. 0 is the main screen. Other numbers are the numbers Windows gives your screens. If that screen is not connected, the main screen is used. | 0 to 4 | 0 |
| **Layer** | **Desktop** draws the card on the desktop, behind your windows. **On top** draws it in front of all windows. | Desktop, On top | Desktop |
| **Drag to move** | ON lets you drag the card by any place but its three buttons, if **Back to start** is OFF. OFF keeps it in place. The buttons work either way. | ON or OFF | OFF |
| **Back to start** | ON puts the card at the bottom left of the screen, and you cannot drag it. OFF returns it to the spot you last dragged it to, if there is one. | ON or OFF | OFF |

### Desktop visualizer

Moving shapes on the desktop, in your theme colors. A theme is a pair of colors for the whole mod. Each ready theme also has its own picture. The shapes move with everything your PC plays. There are eight styles, or looks, to choose from.

![The eight visualizer styles: Bars, Mirror, Wave, LED blocks, Skyline, Dots, Reflection and Ring](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/visualizer-styles.jpg)

#### Set it up

1. Press `Ctrl+Win+Alt+P` to open the picker.
2. Click **SETTINGS**.
3. Click the **MUSIC** tab.
4. Set **Visualizer** to **ON**. It appears under the desktop clock. Without the desktop clock, it appears near the middle of the screen.
5. Play any sound. You see the shapes move.
6. Click **Style**. You see small pictures of the styles.
7. Click the picture you like.

#### Use it

How it behaves:

* It listens to the sound device that Windows uses by default (the default output device). If you switch devices, it follows.
* In silence it rests on the desktop. **Wave** and **Reflection** keep moving. Silence does not make it go away.
* A full screen program on the same screen stops the drawing, unless **Layer** is **On top**. To hide the visualizer in games, use **Audio visualizer** on the **GAME** tab.

To move it:

1. Set **Back to start** to **OFF**.
2. Set **Drag to move** to **ON**. A faint dark box shows the area you can drag.
3. Drag it with the left mouse button. It remembers the spot.
4. Set **Drag to move** to **OFF**.

While **Drag to move** is **ON**, you cannot click desktop icons under that area. The area takes those clicks.

To turn it off, set **Visualizer** to **OFF** on the **MUSIC** tab.

#### Every setting: Desktop visualizer

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Visualizer** | ON draws the sound of your PC as moving shapes on the desktop. OFF removes them. | ON or OFF | OFF |
| **Style** | The shape drawn. **Bars**: upright bars, low tones on the left and high tones on the right. **Mirror**: bars growing up and down from a middle line, with low tones in the middle. **Wave**: glowing waves. **LED blocks**: stacked lights like on a stereo. **Skyline**: one filled shape with a bright edge. **Dots**: floating dots with trails. **Ring**: bars in a circle, made to go around the clock, with low tones at the bottom. **Reflection**: bars mirrored in moving water. | Bars, Mirror, Wave, LED blocks, Skyline, Dots, Ring, Reflection | Bars |
| **Bars** | How many parts the sound is split into, from low to high tones. Fewer gives wider bars, wider dots or a smoother line. More shows finer detail. | 16 to 64, step 4 | 48 |
| **Width** | How wide the drawing is, in pixels (screen dots) at 100% screen scaling. It grows with the scaling. A higher number is wider. For **Ring** it is the size of the whole circle, never more than the screen allows. Make it large enough to go around your clock, for example 1360. | 200 to 2000, step 40 | 720 |
| **Height** | How tall the drawing is, in pixels at 100% screen scaling. It grows with the scaling. A higher number is taller. **Ring** does not use it. | 60 to 600, step 20 | 160 |
| **Sensitivity %** | A higher number makes the shapes reach higher. A lower number keeps them small. The visualizer already adjusts itself to how loud the sound is. Very high values make the tops of the shapes flat. | 10 to 300, step 10 | 100 |
| **Glow %** | The soft light around the shapes. 0 is no glow. A higher number is brighter. | 0 to 200, step 10 | 100 |
| **Opacity %** | How solid the shapes are. 100 is solid. A lower number lets you see more of what is behind them. | 10 to 100, step 5 | 100 |
| **Peak marks** | ON keeps a small mark at the highest point for a moment, then lets it fall. On **Skyline** it is a thin line above the shape. The **Wave** style has no marks. | ON or OFF | ON |

#### Every setting: Visualizer place

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Monitor** | Which screen the visualizer starts on. 0 is the main screen. Other numbers are the numbers Windows gives your screens. If that screen is not connected, the main screen is used. | 0 to 4 | 0 |
| **Layer** | **Desktop** draws it on the desktop, behind your windows. **On top** draws it in front of all windows. | Desktop, On top | Desktop |
| **Drag to move** | ON lets you drag it, if **Back to start** is OFF. A faint dark box shows the area to drag. That area takes the clicks meant for desktop icons under it. OFF keeps it in place, and mouse clicks go through it. | ON or OFF | OFF |
| **Back to start** | ON puts it under the desktop clock, or around the clock for **Ring**, and you cannot drag it. OFF returns it to the spot you last dragged it to, if there is one. | ON or OFF | OFF |

### If it does not work

* **The card does not show.** Check that **Now-playing card** is **ON** and that a song plays. Open the Windows volume and media panel. If the song is not there either, its program does not tell Windows about it.
* **The card shows a video or another program.** It shows what Windows takes for the current player. Pause the other one.
* **The card cannot be dragged.** Set **Back to start** to **OFF**. Then set **Drag to move** to **ON**.
* **The song does not show on the cooler.** Check **Follow the theme**, **Neon face on the screen** and **Song on the cooler**. After an update of the mod, close SignalRGB and open it once.
* **The visualizer does not show.** Check that **Visualizer** is **ON**.
* **The visualizer does not move.** Check that sound plays on the default output device. Some programs take the sound device only for themselves. Such a program blocks the visualizer.
* **The visualizer cannot be dragged.** Set **Back to start** to **OFF**. Then set **Drag to move** to **ON**.
* **Desktop icons under the visualizer do not react.** Set its **Drag to move** to **OFF**.

## 15. WINDOWS

This tab has three tools for your windows. A tab is one of the pages along the top of the picker's settings. The picker is the neon window where you change everything.

* **Snap zones** split a screen into areas that you drop windows into.
* **Drag from anywhere** moves a window without aiming at its title bar. That is the strip along the top of a window.
* **Window borders** put a neon edge around your windows. You then see which window you are using.

![The WINDOWS tab with its three groups: Snap zones, Drag from anywhere and Window borders](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-windows.jpg)

**You need:** Nothing else. But the separate AltDrag mod must be off for **Drag from anywhere**. All changes on this tab show at once. You do not need to restart anything.

### Snap zones

A zone is a marked part of the screen. Drop a window into it, and the window takes exactly that size and place. This helps you place windows neatly. To drag means: hold the left mouse button, move, let go.

![A window is dragged with Shift held: three glowing zones, the one under the mouse is lit](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/drag-zones.jpg)

#### Set it up

1. Press `Ctrl+Win+Alt+P`. The picker opens.
2. Click **SETTINGS**. You see the tabs.
3. Click the **WINDOWS** tab. You see its settings.
4. Set **Snap zones** to **ON**.
5. Click **SET UP** beside **Zones of each screen**. The **SNAP ZONES** page opens. You can also open it in the first-start setup: page 3, button **SET UP ZONES**.
6. At the top, click the screen you want to set up. There is one button for each connected screen. They go from left to right, as your screens stand. Each shows its size, and the main screen says **MAIN**.
7. Click one of the eight small pictures to pick a ready layout. You can pick one zone, or 2, 3 or 4 equal zones. You can pick a wide middle, left or right. The last one has two narrow zones and one wide zone at the right.
8. Look below the pictures. You see the zones of that screen, with their sizes. Sizes are in percent and in pixels (screen dots). Change them if you like:
   * Drag a line to make a zone wider or narrower. The line catches at even parts.
   * Click a zone to split it in two.
   * Drag a line onto the next line to remove a zone.
9. Click **BACK** or press **Esc** to go back.

![The SNAP ZONES page: three screens, eight ready layouts, and three zones with their size](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/snap-zones.jpg)

Every change counts at once. While you work, the real zones glow on the chosen screen, behind the picker. A screen can have up to 12 zones. Up to three screens can have zones of their own.

#### Use it

1. Start to drag a window by its title bar.
2. Hold **Shift**. The zones appear on the screen under the mouse. The zone under the mouse is lit.
3. Move the mouse into a zone. Keep holding **Shift** and let go of the mouse button.
4. To cover two zones that are side by side, drop on the line between them. Both light up.

* **Shift let go first:** the zones disappear. The window stays where you drop it, without snapping. Snapping means jumping into a zone. Press **Shift** again during the drag to bring the zones back.
* **Esc:** nothing snaps. If you drag by the title bar, Windows itself also cancels the move.
* A maximized window fills the whole screen. If you drop it into a zone, it takes the zone's size instead.
* Only windows that you can resize snap.
* Some programs run as administrator, which means with extra rights. Their windows do not snap, with a few exceptions. See **Programs that run as administrator** in the Troubleshooting chapter.

#### Every setting: Snap zones

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Snap zones** | Turns snap zones on or off. When on, hold **Shift** while you drag a window. Glowing zones appear, and you drop the window into one. | ON or OFF | ON |
| **Zones of each screen** | Opens the **SNAP ZONES** page. There you choose the zones of each screen. | SET UP | Three equal zones on the main screen |

#### Exact numbers in Windhawk

You can skip this part if the **SNAP ZONES** page does what you want. It is for typing exact numbers in Windhawk, the free program that runs the mod. The mod is this program, Neon Windows Styler.

1. In Windhawk, open the mod's **Settings** tab (see **The setting that is only in Windhawk**).
2. Find **Neon snap zones**, then **Zones**. It has three entries. Each has a **Monitor** box and a **Columns** box. Monitor means screen.
3. Type your numbers.
4. Click **Save settings**. Do this after every change.

**Columns** holds one number for each zone, from left to right. Each number says how wide that zone is compared to the others. The zones stand side by side. Each is as high as the screen without the taskbar.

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

* Only how the numbers compare counts: `25, 50, 25` is the same as `1, 2, 1`.
* Put commas between the numbers. Write decimals with a point, such as `1.5, 1`.
* A zero is ignored. A screen can have up to 12 zones.
* The first entry starts as monitor `0` with `1, 1, 1`. The other two start empty.
* An empty **Columns** box ends the list. The entries after it are not used.

**Monitor** says which screen the entry is for:

* `0` is always the main screen.
* `1` to `4` is the number Windows gives a screen internally. It can differ from the number in the Windows display settings.
* To find which number is which screen, give an entry a number and the columns `1, 1`. Then drag a window with **Shift** on each screen. See which screen splits in two.
* If two entries name the same screen, the first one wins.
* A screen that no entry names has one zone, the whole screen.

### Drag from anywhere

With this, you hold a key and drag a window from a point inside it. You do not have to aim at the title bar.

#### Set it up

1. If you have the separate AltDrag mod, turn it off in Windhawk. **Drag from anywhere** takes over a few seconds later.
2. On the **WINDOWS** tab, set **Drag from anywhere** to **ON**.
3. Choose the **Key to hold**.
4. Does a program need that key together with the mouse? Then add it to **Programs left alone**.

#### Use it

1. Hold the key.
2. Press the left mouse button inside a window.
3. Move the mouse. The window moves with it.
4. Let go of the mouse button to drop the window.

* If your mouse is set up for the left hand, use your main button.
* A click with the key, without moving, still reaches the program.
* While this is on, holding the key and dragging at once does not select text. First hold the mouse still for one second, then drag. The program then gets the drag as usual.
* A maximized window returns to its normal size when you drag it. The window you drag comes to the front.
* **Snap zones:** if your key is **Shift**, the zones show during the whole drag. With another key, start the drag, then also hold **Shift**. If you hold **Shift** and the other key before you press the mouse button, no drag starts.
* **Shift let go first:** the window still follows the mouse. The zones disappear, and the window stays where you drop it.
* **Esc** during the drag puts the window back where it was. If it was maximized, it is maximized again. The program does not get that **Esc**.

**Windows that are not moved this way**

* The desktop, the taskbar, Start, menus and tooltips (the small help bubbles).
* Task View (the view of all open windows), the hidden tray icons and the mod's own windows. The tray is the small icons beside the time.
* A fullscreen window without a title bar.
* With game mode on and a game running: the window you are using is not moved. This counts even on another screen (see the **GAME** tab).
* A window with neither a title bar nor an edge you can pull to resize it.
* A window that is blocked by its own open dialog (a small window that waits for your answer), and a window that is not responding.
* Programs in **Programs left alone**.
* Windows of programs that run as administrator, with a few exceptions. See **Programs that run as administrator** in the Troubleshooting chapter.

A window with a fixed size can be moved, but it does not snap. On a title bar, a window edge or a button of the window frame, Windows does its usual job.

#### Every setting: Drag from anywhere

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Drag from anywhere** | Lets you move a window: hold a key and drag from a point inside it. It waits while the separate AltDrag mod is on. | ON or OFF | OFF |
| **Key to hold** | The one key you hold. **Shift**: snap zones show during the whole drag. **Alt**, **Ctrl** or **Win**: start the drag with that key. Then add **Shift** if you want the zones. | Shift, Alt, Ctrl, Win | Shift |
| **Programs left alone** | Programs whose windows are not dragged this way. Click it to see your apps (programs). Chosen and open ones come first. Type to search. Click a program to turn it on or off. **FIND IN FILE EXPLORER** adds a program that is not in the list. Snap zones still work for these programs. This setting needs **Drag from anywhere**. | Any programs | None |

### Window borders

A thin neon edge follows each window, so you find the one in use fast. A theme is a pair of colors for the whole mod. Each ready theme also has its own picture. The window in use has the first theme color. The other windows have the second one (see the **THEME** tab).

#### Set it up

1. On the **WINDOWS** tab, set **Window borders** to **ON**.
2. Set **Border thickness**.
3. Turn **Blink on attention** on or off, as you like.
4. Turn **Pulse (RGB joins in)** on or off, as you like.

#### Use it

* A blinking edge means that a program wants you. Switch to that window to stop it.
* Windows with a title bar or an edge you can pull to resize get one. Menus, tooltips and the taskbar do not.
* Fullscreen windows get no edge. Maximized windows do.
* To hide the edges while you play, see the **GAME** tab.

#### Every setting: Window borders

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Window borders** | Draws a neon edge around windows. The window in use has the first theme color. The others have the second. | ON or OFF | ON |
| **Border thickness** | How wide the edge is, in pixels at 100% screen scaling (the Windows size setting). It grows with the scaling. 1 is hair thin, 8 is a thick band. | 1 to 8 | 4 |
| **Blink on attention** | A program can ask for attention: its taskbar button flashes. Then its window edge blinks between the two theme colors until you switch to it. | ON or OFF | ON |
| **Pulse (RGB joins in)** | The edge of the window in use fades slowly from the first theme color to the second and back. SignalRGB, a separate free program for the PC's lights, can join in. Its lights pulse along if **Follow the theme** on the **RGB** tab is on. | ON or OFF | ON |
| **Seconds per beat** | How long one fade there and back takes. A low number pulses fast, a high number slowly. Needs **Pulse (RGB joins in)**. | 1 to 20 | 3 |
| **Pulse strength %** | How far the color goes toward the second theme color. 100 reaches it fully. A low number changes the color only slightly. Needs **Pulse (RGB joins in)**. | 10 to 100, step 10 | 100 |

### If it does not work

* **No zones appear.** Check that **Snap zones** is **ON**. Start to drag first, then press and hold **Shift**. The window must be one you can resize.
* **A screen shows only one zone.** Choose a layout for it on the **SNAP ZONES** page. Only three screens can have zones.
* **Numbers typed in Windhawk do nothing, or show on the wrong screen.** Check the **Monitor** and **Columns** rules in **Exact numbers in Windhawk**, above.
* **A window of a program that runs as administrator does not snap or drag from anywhere.** See **Programs that run as administrator** in the Troubleshooting chapter.
* **Drag from anywhere does nothing.** Turn off the AltDrag mod. Hold only the chosen key. Check the list of windows that are not moved, above.
* **A window keeps following the mouse** after you let go over an administrator window. Click once.
* **No edges during a game or in fullscreen.** That is on purpose.
* **An edge shows on top of an administrator window that covers its window.** This is a known limit.
* **All edges turned red.** This is the heat warning, **Red when hot** on the **RGB FX** tab.

## 16. START

This tab changes the Start menu and the things that belong to it. Those are its size, the Start button and the launcher wheel.

![The START tab: the Start menu size at the left, the Start button in the middle and the launcher wheel at the right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-start.jpg)

**You need:** for the Start button, set **Dock and Start** on the **DOCK** tab to **ON**. The dock makes taskbar icons grow under the mouse. For the rest, you need nothing else.

### Start menu size

Here you make Start and search larger or smaller. You also set how many pinned apps you see. A pinned app is one that is fixed in Start.

![A larger Start menu with three rows of nine pinned apps above the list of all apps](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/startmenu-size.jpg)

#### Set it up

1. Press **Ctrl+Win+Alt+P**. Click **SETTINGS**, then **START**. Set **Custom size** to **ON**.
2. Set **Start width** and **Start height**. Click **-** or **+**, or click the number and type it.
3. Open Start to see the result.

The numbers are pixels, the tiny dots of your screen, at 100% screen scaling. Scaling is the Windows setting that makes everything on screen bigger. At 150% scaling, 1000 is 1500 dots of the screen.

There is a separate Windhawk mod called **Start Menu Size** that does the same job. While it is on, these settings do nothing.

#### Every setting: Start menu size

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Custom size** | When ON, Start and search use the sizes and pinned app numbers below. When OFF, Windows decides them all. | ON or OFF | OFF |
| **Start width** | How wide the Start menu is, in pixels. A higher number is wider and can fit more apps in a row. 0 keeps the Windows width. A number under 270 counts as 270. It is never wider than the screen. Needs **Custom size** on. | 0 to 3840, step 10 | 0 |
| **Start height** | How tall the Start menu is, in pixels. A higher number is taller. 0 keeps the Windows height. A number under 300 counts as 300. It is never taller than the screen. Needs **Custom size** on. | 0 to 2160, step 10 | 0 |
| **Search width (0 = Start)** | How wide the search window is, in pixels. 0 uses **Start width**. -1 keeps the Windows width. Needs **Custom size** on. | -1 to 3840, step 10 | 0 |
| **Search height (0 = Start)** | How tall the search window is, in pixels. 0 uses **Start height**. -1 keeps the Windows height. Needs **Custom size** on. | -1 to 2160, step 10 | 0 |
| **Pinned per row (0 = auto)** | How many pinned apps are in one row of Start. A higher number puts more side by side. 0 fits them to **Start width**. If **Start width** is 0 too, Windows decides. Needs **Custom size** on. | 0 to 20 | 0 |
| **Pinned rows (0 = auto)** | How many rows of pinned apps Start makes room for. It is never more rows than your pinned apps fill. 0 takes about half of **Start height**. If **Start height** is 0 too, Windows decides. 99 shows all pinned apps. Needs **Custom size** on. | 0 to 99 | 0 |

### Start button

The Start button is the Windows logo on the taskbar that opens Start. Here you give that logo the color and size you like.

1. First set up the dock animation on the **DOCK** tab. You need this because **Dock and Start** also switches the Start button look.
2. On the **START** tab, click **Color** until you see the choice you want.
3. Change **Size %** with **-** and **+**.

To fine-tune the color, use **Hue shift**, **Saturation %**, **Brightness %** and **Opacity %**.

#### Every setting: Start button

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Start orb** | ON swaps the Start icon for a round glass button with a neon ring. OFF brings back the icon. It needs **Classic look** on the **THEME** tab, and **Dock and Start**. Without them the row is dim and shows OFF. | ON or OFF | ON |
| **Animate with dock** | **ON** makes the Start button grow, move and bounce with the app icons. **OFF** keeps it in one place at one size. Its color and size settings still work. | ON or OFF | ON |
| **Color** | The color of the Windows logo on the Start button. **Theme** uses the first color of your current theme. A theme is a pair of colors for the whole mod. Each ready theme also has its own picture. **Original** keeps the Windows color. **Accent** uses the accent color, the main color set in Windows. **Red**, **Orange**, **Yellow**, **Green**, **Teal**, **Blue**, **Purple** and **Pink** each give that one color. | Theme, Original, Accent, Red, Orange, Yellow, Green, Teal, Blue, Purple, Pink | Theme |
| **Size %** | How big the Windows logo on the Start button is. The other icons do not move. A low value such as 60 makes a small logo. 100 is normal. A high value such as 160 makes a large one. | 50 to 200, step 5 | 100 |
| **Hue shift** | Changes the logo color by moving around the color wheel, the circle of all colors. It works on top of **Color**. 0 changes nothing. A small value such as 30 or -30 shifts the color a little one way or the other. 180 or -180 gives the opposite color. | -180 to 180, step 10 | 0 |
| **Saturation %** | How strong the logo color is. A low value is washed out, and 0 is fully gray. 100 is normal. A high value such as 200 is twice as strong, up to full color. | 0 to 200, step 10 | 100 |
| **Brightness %** | How light the logo is. A low value is dark, and 0 is black. 100 is normal. A high value such as 160 is paler and closer to white. | 0 to 200, step 10 | 100 |
| **Opacity %** | How solid the logo is. A low value lets the taskbar show through, and 0 is invisible. 100 is fully solid. | 0 to 100, step 5 | 100 |

### Launcher wheel

The launcher wheel is a ring of your apps that opens around the mouse. With one movement, you start an app or switch to it.

![The launcher wheel: File Explorer, Notepad, Calculator and Tools in a ring, with File Explorer lit](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/wheel.jpg)

#### Set it up

1. Press **Ctrl+Win+Alt+P**. Click **SETTINGS**, then **START**. Set **Launcher wheel** to **ON**.
2. Choose **Hold button** and **Hold keys**.
3. Hold the button or the keys to see the wheel.

At first, the wheel shows the desktop apps pinned on your taskbar. Apps from the Microsoft Store that you pinned are not among them. To choose your own apps:

1. Click the value next to **Wheel apps**. A list of apps opens.
2. Click an app to add it.
3. To find an app fast, type part of its name.
4. To turn the pages, click **EARLIER** or **MORE**, or roll the mouse wheel.
5. Click **BACK** when you are done.

Click an app again to remove it. The number on an app is its place on the wheel, counted clockwise from the top. If you remove every app, the list stays empty and no wheel opens. While you search, **Backspace** deletes a letter and **Esc** clears the search.

**USE MY PINNED APPS** goes back to the pinned apps. While the wheel uses them, the button reads **SHOWS YOUR PINNED APPS**. When the wheel is full, the list says **FULL**. Remove an app first.

![The list of installed apps after typing win: only the apps with these letters in their name are left](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-apps-list.jpg)

#### Use it

1. Hold the mouse button (**Back** at first) or the keys (**Ctrl+Alt+Z** at first).
2. Move toward an app and let go. The app starts, or a window of it comes to the front.

Dots under an app show that it has open windows. With **Show open windows** on, you can pick one of those windows:

1. Open the wheel and point at the app.
2. While still holding, move further out to the window or to **New window**.
3. Let go.

To cancel, let go in the middle or press **Esc**.

![The launcher wheel with File Explorer lit, a small preview of its open window and New window further out](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/wheel-windows.jpg)

With **Tools slice** on, the wheel also has a **Tools** place with small helpers. Point at **Tools**, move further out to a tool and let go:

![The launcher wheel with Tools lit and its six tools around it: three timers, Screenshot, Calculator and Quick note](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/wheel-tools.jpg)

* **Screenshot** opens the Windows screen capture, to take a picture of your screen.
* **Calculator** opens the calculator.
* **Quick note** opens Notepad.
* **5 minutes**, **15 minutes** or **30 minutes** starts a timer. At the end, a **TIME'S UP** disc shows and the Windows alarm sounds.

While a timer runs, the wheel offers **Stop timer** in place of the three times. Point at **Tools** to see the time left. The time left also shows on the desktop, see **Timer on the desktop** in the CLOCK chapter.

A short press of the mouse button still does its usual job, such as going back. In a fullscreen game or video, the button does not open the wheel. The keys still do.

#### Every setting: Launcher wheel

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Launcher wheel** | Turns on the launcher wheel, a ring of apps that opens around the mouse. When OFF, its button and keys do what they did before. | ON or OFF | ON |
| **Hold button** | The mouse button you hold to open the wheel. A short press still does the button's own job. Back is the rear side button. Forward is the front side button. Middle is the wheel button, but it does not open the wheel on the taskbar. None leaves only the keys. | Back, Forward, Middle, None | Back |
| **Hold keys** | The keys you hold to open the wheel. To change them, click the value, erase it with Backspace, type the new keys and press **Enter**. Use Ctrl, Alt, Shift or Win plus a letter, digit or F key, for example Ctrl+Alt+Z. An empty value goes back to Ctrl+Alt+Z. **TAKEN** means another program uses these keys. | Keys such as `Ctrl+Alt+Z` | `Ctrl+Alt+Z` |
| **Wheel apps** | Which apps are on the wheel. Click it for a list of your apps. The value shows **Pinned apps** or how many apps you chose. | A list of apps | Pinned apps |
| **Show open windows** | When ON, pointing at a running app shows its windows and **New window** outside the ring. Letting go on the app brings a window to the front. When OFF, the wheel always starts the app. | ON or OFF | ON |
| **Tools slice** | When ON, the wheel has a **Tools** place (screenshot, calculator, note, timer) and room for 11 apps. When OFF, there is no Tools place and there is room for 12 apps. | ON or OFF | ON |

### If it does not work

* **The Start menu size does not change.** Check that **Custom size** is **ON**. Turn off the separate **Start Menu Size** mod, then restart the PC.
* **The search window keeps its size.** The first time, the mod may need the internet to prepare this. Connect to the internet, then restart the PC.
* **The Start button does not grow.** Turn on **Animate with dock**.
* **The Start button color looks wrong.** Set **Hue shift** to 0. Set **Saturation %**, **Brightness %** and **Opacity %** to 100. Turn off any other mod that changes the color of the Start button.
* **The wheel does not open.** Check **Hold button** and **Hold keys**. If the keys show **TAKEN**, choose other keys. In fullscreen, use the keys. With **Middle**, move the mouse off the taskbar.
* **The wheel misses an app.** The wheel does not take over pinned Microsoft Store apps. Add the app through **Wheel apps**.

## 17. TASKBAR

On this tab you change the taskbar: its look, shape, place and size. You also choose which tray icons it shows. The tray is the small icons at the end of the taskbar, beside the time.

There are also three extras. Your windows can use the room beside the dock. The middle mouse button can end a program. The taskbar menu can get **Run as administrator**.

![TASKBAR tab: taskbar look, size and tray icon settings in three columns](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-taskbar.jpg)

**You need:** Nothing else.

Some changes need the **RESTART EXPLORER TO APPLY** button. Explorer is the part of Windows that draws the taskbar. The button makes the taskbar go away for a few seconds. Open folders close.

**Neon taskbar**, **Custom size** and **Admin in jump lists** need this button. All other settings show at once. Some work only when another setting is ON. The tables below say which one.

### Neon look and extras

#### Set it up: neon look

The neon look gives your taskbar floating glass buttons and bright neon edges.

1. Press `Ctrl+Win+Alt+P`. The picker opens. It is the neon window where you change everything.
2. Click **SETTINGS**.
3. Click **TASKBAR**. This tab opens.
4. Set **Neon taskbar** to **ON**.
5. Click **RESTART EXPLORER TO APPLY**.

#### Set it up: taskbar style

The style is the shape of your neon taskbar. Pick the one you like best.

1. Turn on the neon look first (see above).
2. On the **TASKBAR** tab, click **Taskbar style**. You see small sketches.
3. Click one of the sketches. The taskbar changes at once.

The styles:

* **Dock:** floating glass buttons and neon edges.
* **Islands:** the Start button, the app icons and the tray each sit on their own glass shape.
* **Capsule:** one shape with round ends holds the Start button, the icons and the tray. Its tray never hides.
* **Neon tube:** a glowing tube of light goes around the icons. Another one goes around the tray.
* **Blade:** each button is a slanted tile. The tray is one slanted plate.
* **Hex grid:** each button has six sides. The tray is a long shape with six sides.
* **Ghost:** no frames. The icons float over a thin line of light at the screen edge.
* **Glass shelf:** glass icon tiles stand on a slanted glass shelf.
* **Cockpit:** a bar from edge to edge. Its middle part is raised and holds the icons. The Start button is at its left or top end.
* **Edge line:** a slim bar from edge to edge with a glowing line.

**Cockpit** and **Edge line** leave no free room beside the icons. So **Apps beside the dock** does not work with them, and its row is dim.

![The taskbar styles one below the other](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/taskbar-styles.jpg)

#### Set it up: position

Position is the edge of the screen where your taskbar stands. You can move it to another edge.

1. Turn on the neon look first.
2. On the **TASKBAR** tab, click **Position**. The taskbar moves at once.
3. Click **Position** again until it shows the edge you want.

**As in Windows** leaves the taskbar where Windows has it.

The other choices need a Windows 11 that can move its taskbar. To check, open **Settings**, **Personalization**, **Taskbar**, **Taskbar behaviors**. If your Windows can move it, you see a position there. On an older Windows 11, the **Position** row does nothing.

After you sign in or restart Explorer, the taskbar first shows where Windows has it. It moves to your position a few seconds later.

At the left or right, **Height** sets how wide the taskbar is, from 48 up. The clock is a little smaller there, so that it fits beside the edge.

#### Set it up: monitors

If you have more than one screen, you can choose which ones show a taskbar.

1. Turn on the neon look first.
2. On the **TASKBAR** tab, click **Monitors**. A page opens. It lists **As in Windows**, **All monitors** and each connected monitor with its number and size.
3. Click a monitor to switch it on or off. If you start from **As in Windows**, your first click keeps the main monitor on too.
4. Click **BACK**.

To leave out the main monitor, first switch another one on. Then click the main one.

If you switch every monitor off, the row goes back to **As in Windows**.

A monitor without a taskbar gives that room to your windows.

On some Windows versions the mod cannot do this. There, the row does nothing.

#### Set it up: apps beside the dock

Here "dock" means the group of icons on the taskbar. Your windows can use the empty room on both sides of it. So you get more space for your programs.

With the taskbar at the bottom or top, that room is left and right of the icons. With the taskbar at the left or right, it is above and below them. This works on each monitor that has a taskbar.

![A window left of the taskbar icons reaches the bottom of the screen. The tray and the clock are beside the icons](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/apps-beside-dock.jpg)

1. Turn on the neon look first (see above).
2. On the **TASKBAR** tab, set **Apps beside the dock** to **ON**.
3. Find a window that is beside the icons. Drag its edge up to the taskbar. The window now reaches on to the edge of the screen.

To drag means to hold the left mouse button, move, and let go. A window that already ends at the taskbar reaches the screen edge by itself.

#### Use it: apps beside the dock

* Some programs run as administrator, which means with extra rights. Their windows do not use the free space, with a few exceptions. See **Programs that run as administrator** in the Troubleshooting chapter.
* You may move or widen a window that uses the free space. If it then reaches behind the icons, it gets shorter. It stops just before the taskbar.
* The tray and clock show while no window covers their corner. When a window covers it, they hide.
* To see them again, rest the mouse in that corner. With the taskbar at the top, rest it on the lower part of the corner.
* If you click an empty part of the taskbar, the click goes to whatever is behind it.
* This works with a taskbar that does not hide itself.
* Maximized (full size) and fullscreen windows are not changed.

#### Set it up: middle-click ends a program

This is a fast way to close a program that is stuck. One click of the middle mouse button on its taskbar button ends it. The middle button is often the mouse wheel.

1. In Windows, open **Settings**, **System**, **For developers**.
2. Turn on **End task**.
3. On the **TASKBAR** tab, set **Middle-click ends task** to **ON**.
4. To end a program, click its taskbar button with the middle mouse button.

#### Use it: middle-click

* Unsaved work in that program is lost.
* Steam is different while it has a window open. It is asked to close instead.
* The button's menu opens for a moment. That is normal: the mod presses **End task** in it for you.
* On the rest of the taskbar, a middle-click no longer does what Windows would do.

#### Set it up: Run as administrator

Some programs need administrator rights, which are extra rights to change your PC. This adds a line to the menu that starts an app with them.

1. On the **TASKBAR** tab, set **Admin in jump lists** to **ON**. It is on from the start.
2. If you see **RESTART EXPLORER TO APPLY**, click it.
3. Right-click an app's button on the taskbar. A menu opens. It is called a jump list.
4. Click **Run as administrator**.
5. Windows asks if you are sure. Say yes.

The first jump list after you sign in can lack the **Run as administrator** row. If so, open the menu again.

If the menu has **End task** or **End all tasks**, the new row is just above it. If not, it is at the bottom of the menu.

File Explorer, the program for your folders, does not get this row. It cannot run as administrator.

![The right-click menu of an app with Run as administrator above End task](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/jump-list.jpg)

#### Every setting: Taskbar

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Neon taskbar** | Gives the taskbar the neon look: a clear bar with floating buttons. The tray, clock and pop-ups get glass and neon edges in your theme's colors. A theme is a pair of colors for the whole mod. Each ready theme also has its own picture. It also styles the volume and brightness bar, Alt+Tab and the box where you pick a window layout. Needs a restart of Explorer. | ON or OFF | ON |
| **Classic taskbar** | ON makes a shiny taskbar from edge to edge, with buttons with titles at the left. OFF brings back your taskbar. It needs **Classic look** on the **THEME** tab, and **Neon taskbar**. Without them the row is dim and shows OFF. While it is on, **Apps beside the dock**, the dock zoom and **Taskbar style** do not work. | ON or OFF | ON |
| **Taskbar style** | The shape of the neon taskbar. Needs **Neon taskbar**. Does not work while **Classic taskbar** is on. | Dock, Islands, Capsule, Neon tube, Blade, Hex grid, Ghost, Glass shelf, Cockpit, Edge line | Dock |
| **Position** | The edge of the screen where the taskbar stands. Your Windows setting is not changed. Needs **Neon taskbar**. | As in Windows, Bottom, Top, Left, Right | As in Windows |
| **Monitors** | Which monitors have a taskbar. Click it, then switch each monitor on or off. If none of your chosen monitors is connected, the main monitor keeps its taskbar. Needs **Neon taskbar**. | As in Windows, All, or monitor numbers | As in Windows |
| **Apps beside the dock** | Lets windows beside the taskbar icons reach the edge of the screen. Hides the tray and clock only while a window covers their corner. Needs **Neon taskbar** on. OFF keeps every window clear of the whole taskbar. | ON or OFF | OFF |
| **Show desktop width** | How wide the Show desktop strip is, at the far end of the taskbar. Clicking it shows your desktop. A higher number makes it wider and easier to hit. 0 hides it. Needs **Custom size**. | 0 to 64, step 2 | 12 |
| **Gray battery icon** | ON shows the battery icon in the text color instead of green or yellow. Needs **Custom size**. | ON or OFF | OFF |
| **Middle-click ends task** | ON ends a program when you click its taskbar button with the middle mouse button. This replaces the Windows middle-click. Unsaved work is lost. Needs **End task** turned on in Windows under **System**, **For developers**. | ON or OFF | OFF |
| **Admin in jump lists** | Adds **Run as administrator** to the menu you get when you right-click an app's taskbar button. OFF removes it. Needs a restart of Explorer. | ON or OFF | ON |

### Size and tray icons

#### Set it up

Here you make the taskbar and its icons bigger or smaller, so they are comfortable to see. You can also hide tray icons you do not need. The tray is the small icons beside the time.

1. On the **TASKBAR** tab, set **Custom size** to **ON**.
2. Click **RESTART EXPLORER TO APPLY** if it shows. Explorer is the Windows part that draws the taskbar. The taskbar goes away for a few seconds and comes back. Open folders close.
3. Change **Height** with **-** and **+**.
4. Look at the taskbar. With **Scale together** on **ON**, the app icons, tray icons and clock follow at once.
5. To choose each size yourself, set **Scale together** to **OFF**.
6. Then change **Icon size**, **Tray icon size** and **Taskbar clock size**.
7. Set a **Hide** switch to **ON** for each icon you do not want.
8. To hide the bell, click **Hide bell** until it shows your choice.

The **Small** settings count only while Windows shows smaller taskbar buttons. You choose that in Windows under **Settings**, **Personalization**, **Taskbar**, **Taskbar behaviors**.

#### Every setting: Size

These rows set how big things on the taskbar are.

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Custom size** | Turns on your own taskbar size and the tray icon options. OFF leaves size and tray icons as Windows has them. **Scale together**, **Tray icon size**, **Taskbar clock size** and **Hidden icon size** still work then. All other settings in **Size** and **Tray icons** do nothing. **Show desktop width** and **Gray battery icon** need it too. Needs a restart of Explorer. | ON or OFF | ON |
| **Scale together** | ON makes the app icons, tray icons and clock grow and shrink with **Height**. They keep the proportions of Windows, in every taskbar style and at every edge. **Icon size**, **Tray icon size**, **Taskbar clock size** and **Small icon size** do nothing meanwhile. OFF lets you set each one yourself. | ON or OFF | ON |
| **Height** | How tall the taskbar is. At the left and right, it is how wide the taskbar is. With **Scale together** it also sets the app icons, tray icons and clock. A higher number makes a taller bar and leaves less room for windows. Windows itself uses 48. Below 30 the clock shows no date. Needs **Custom size**. | 24 to 120, step 2 | 48 |
| **Icon size** | Size of the app icons on the taskbar. A higher number gives larger icons. Windows itself uses 24. Works while **Scale together** is OFF. Needs **Custom size**. | 16 to 64, step 2 | 24 |
| **Tray icon size** | Size of the small tray icons, such as the arrow, Wi-Fi and volume. A higher number gives larger icons. Windows itself uses 16. Works while **Scale together** is OFF. Needs **Neon taskbar**. | 8 to 48 | 24 |
| **Hidden icon size** | Some tray icons are hidden. Click the tray arrow to open a small window with them. This sets the size of those icons. A higher number gives larger icons. At 16 the small window stays as Windows has it. | 8 to 48 | 16 |
| **Taskbar clock size** | Size of the time in the taskbar clock. The date stays a little smaller. A higher number gives larger text. Windows itself uses 12. Works while **Scale together** is OFF. Needs **Neon taskbar**. | 8 to 32 | 18 |
| **Button width** | How wide each app button is. A higher number puts more space between the icons. Windows itself uses 44. Needs **Custom size**. | 24 to 120, step 2 | 44 |
| **Small icon size** | Size of the app icons while Windows shows smaller taskbar buttons. A higher number gives larger icons. Windows itself uses 16. Works while **Scale together** is OFF. Needs **Custom size**. | 8 to 48, step 2 | 16 |
| **Small button** | How wide each app button is while Windows shows smaller taskbar buttons. A higher number puts more space between the icons. Windows itself uses 32. Needs **Custom size**. | 16 to 96, step 2 | 32 |

#### Every setting: Tray icons

These rows hide tray icons you do not want to see.

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Hide bell** | The bell shows your notifications, which are messages from Windows and apps. This chooses when to hide it. **Never** keeps it. **No new ones** hides it while there are no new notifications. **None and no DND** does the same, but keeps it while Do not disturb (DND) is on. DND is the Windows setting that keeps notifications quiet. **Always** hides it. Needs **Custom size**. | Never, No new ones, None and no DND, Always | Never |
| **Hide volume icon** | ON hides the speaker icon in the tray. Needs **Custom size**. | ON or OFF | OFF |
| **Hide network icon** | ON hides the Wi-Fi or network icon in the tray. Needs **Custom size**. | ON or OFF | OFF |
| **Hide battery icon** | ON hides the battery icon in the tray. Needs **Custom size**. | ON or OFF | OFF |
| **Hide microphone** | ON hides the icon that shows the microphone is in use. Windows may show one shared icon for microphone and location. Then turn on **Hide location** too. Needs **Custom size**. | ON or OFF | OFF |
| **Hide location** | ON hides the icon that shows your location is in use. Windows may show one shared icon for microphone and location. Then turn on **Hide microphone** too. Needs **Custom size**. | ON or OFF | OFF |
| **Hide Studio Effects** | ON hides the Windows Studio Effects icon. These are camera and microphone effects. Only PCs that have them show this icon. Needs **Custom size**. | ON or OFF | OFF |
| **Hide Recall** | ON hides the Recall icon. Only PCs with the Windows Recall feature show it. Needs **Custom size**. | ON or OFF | OFF |
| **Hide language bar** | ON hides the button that switches the keyboard language. It shows when Windows has more than one language or keyboard. Needs **Custom size**. | ON or OFF | OFF |
| **Hide language extras** | Some input methods, which are special ways of typing, add extra icons next to the language switcher. ON hides them. Needs **Custom size**. | ON or OFF | OFF |

### If it does not work

Find your problem in this list and do what it says.

* **The taskbar did not move.** Turn on **Neon taskbar**. Check that Windows shows a taskbar position under **Settings**, **Personalization**, **Taskbar**, **Taskbar behaviors**.
* **The taskbar is missing on a monitor.** A monitor is a screen. Open **Monitors** and switch that monitor on, or click **As in Windows**.
* **You lost the taskbar.** Press **Ctrl+Win+Alt+P** (or your own picker keys) on any screen. Click **SETTINGS**, then **TASKBAR**. Set **Position** and **Monitors** to **As in Windows**.
* **The clock text does not fit after you moved the taskbar in Windows.** Change any setting in the picker.
* **The size or a tray icon does not change.** Check that **Custom size** is **ON**. For **Icon size**, also set **Scale together** to **OFF**. Click **RESTART EXPLORER TO APPLY**. Turn off other mods that change the taskbar size.
* **Clock size or tray icon size does nothing.** Turn on **Neon taskbar**. Set **Scale together** to **OFF**.
* **Windows do not reach the edge of the screen.** Turn on **Neon taskbar** and turn **Classic taskbar** off. Choose a **Taskbar style** other than **Cockpit** or **Edge line**. In Windows, turn off automatic hiding of the taskbar. A maximized window fills the screen. Make it smaller first: click the middle one of its three top-right buttons.
* **A window stays too tall after you turn Apps beside the dock off.** This can happen to a window that was minimized (hidden in the taskbar) or maximized then. Drag its edge back to the taskbar. To drag, hold the left mouse button, move, then let go.
* **The tray does not show when you press Win+B.** It stays hidden while a window covers it. Rest the mouse in the corner.
* **Middle-click only flashes a menu, or does nothing.** A middle-click is a click with the mouse wheel. Turn on **End task** in Windows. Click an app's button, not an empty part of the taskbar.

## 18. DOCK

This tab makes the app icons on the taskbar grow when the mouse moves near them. It works like the dock on a Mac. It can also make an icon hop while the mouse rests on it. The tab also has eight taskbar animations. They work without the dock. Use this tab to make the taskbar livelier. The color and size of the Start button are on the **START** tab.

![The DOCK tab: the dock animation at the left and the taskbar animations at the right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-dock.jpg)

**You need:** the Windows 11 taskbar. Nothing else.

Only **Dock and Start** needs **RESTART EXPLORER TO APPLY**. All other settings on this tab show at once. Explorer is the part of Windows that draws the taskbar. Restarting it closes your open folder windows and the Settings app.

### Set up the dock animation
The app icons and the Start button grow and move apart as the mouse passes over them. This works on the taskbar of each monitor.

![Taskbar icons in a row, the one under the mouse is larger and lit](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/dock-grow.jpg)

1. Press `Ctrl+Win+Alt+P` to open the picker. Click **SETTINGS**, then **DOCK**.
2. Set **Dock and Start** to **ON**. It is on at the start.
3. If **RESTART EXPLORER TO APPLY** appears, click it. The taskbar goes away for a few seconds, then comes back. Open folders close.
4. Move the mouse along the app icons on the taskbar. The icons under the mouse grow.

### Set up the bounce
An icon under a mouse that stays still hops away from the edge of the screen and back. It hops about once every 1.2 seconds. On a taskbar at the left or right, it hops up.

1. Set up the dock animation first.
2. On the **DOCK** tab, set **Bounce on open** to **ON**.
3. Rest the mouse on an icon and keep it still. Change **Delay (ms)** to make the hopping start sooner or later.

### Set up the taskbar animations

![The taskbar with the running light, glow and sparks, the click ripple and launch jump, the attention shake, the slide-in and the dance to music](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/taskbar-animations.jpg)

All eight are off at the start. Each one works on its own. They also work while **Dock and Start** is **OFF**.

1. Press `Ctrl+Win+Alt+P` to open the picker. Click **SETTINGS**, then **DOCK**.
2. Under **Taskbar animations** or **Always on**, set the animations you want to **ON**.

The four under **Always on** stop while you play, if **Game mode** on the **GAME** tab is **ON**. They come back after the game.

### Every setting: Dock animation

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Dock and Start** | Turns the growing icons, the bounce and the Start button look on or off. After you change it, click **RESTART EXPLORER TO APPLY**. | ON or OFF | ON |
| **Maximum size %** | How big the icon under the mouse gets, as a percent of its normal size. A low value such as 110 makes it grow only a little. A high value such as 200 makes it twice as big. | 105 to 220, step 5 | 130 |
| **Effect radius** | How far from the mouse, along the taskbar, icons still grow. A low value such as 40 grows only the icon under the mouse or very near it. A high value such as 300 makes a long wave of many icons. | 20 to 400, step 10 | 100 |
| **Spacing %** | How far icons move apart to make room for the big ones. At 0 they stay in place and overlap. At 100 they move far enough apart not to overlap. At 200 there are clear gaps between them. | 0 to 200, step 5 | 50 |
| **Curve** | The shape of the wave. **Smooth** is a round, soft hill. **Linear** shrinks evenly with distance from the mouse. **Snappy** is a sharp peak, where mostly the icon under the mouse grows. | Smooth, Linear, Snappy | Smooth |
| **Responsiveness** | How quickly icons follow the mouse. A low value such as 5 makes them glide and lag behind. A high value such as 60 makes them react almost at once. | 1 to 60, step 5 | 60 |
| **Fade (ms)** | How long the effect takes to fade in when the mouse reaches the icons, and to fade out when it leaves. It is in milliseconds. 1000 is one second. A low value such as 0 switches it at once. A high value such as 800 eases it in and out slowly. | 0 to 1000, step 10 | 150 |
| **Bounce on open** | When the mouse rests still on an icon, that icon keeps hopping until you move the mouse. The name is misleading: it does not wait for a program to open. **OFF** keeps the icon still. | ON or OFF | ON |
| **Delay (ms)** | How long the mouse must rest before the hopping starts. It is in milliseconds. 1000 is one second. A low value such as 0 starts it as soon as you stop. A high value such as 2000 waits two seconds. It needs **Bounce on open** to be **ON**. | 0 to 3000, step 50 | 500 |

### Every setting: Taskbar animations

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Click ripple** | ON spreads a neon ring from the icon you click. | ON or OFF | OFF |
| **Launch jump** | ON makes an icon hop while its program opens. It lands when the window appears. | ON or OFF | OFF |
| **Attention shake** | ON makes an icon that wants your attention shake and glow until you open it. It needs **Show flashing on taskbar apps** in Windows Settings: Personalization, Taskbar, Taskbar behaviors. | ON or OFF | OFF |
| **Slide-in** | ON lets the icons rise into place one after another when Explorer starts or the taskbar moves to another edge of the screen. | ON or OFF | OFF |

### Every setting: Always on

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Running light** | ON sends a bright spot along the neon edge, from the first theme color to the second. | ON or OFF | OFF |
| **Breathing glow** | ON makes the neon edges slowly brighter and dimmer. | ON or OFF | OFF |
| **Dance to music** | ON makes the icons bob to the beat of any sound the PC plays. With silence, they rest. | ON or OFF | OFF |
| **Sparks** | ON lets a few small neon particles drift up from the icons. | ON or OFF | OFF |

### If it does not work

* **The icons do not grow.** Check that **Dock and Start** is **ON** and that **Classic taskbar** on the **TASKBAR** tab is **OFF**. Then restart the PC. Turn off any other mod that animates the taskbar icons.
* **Search, Task view or the tray icons do not grow.** This is normal. The tray icons are the small icons beside the time. Only app icons and the Start button grow.
* **The icons do not hop.** Turn on **Bounce on open**. Keep the mouse completely still near the middle of an icon, and wait for the time in **Delay (ms)**. With a very small **Effect radius**, you must be closer to the middle.
* **Dance to music** does not move the icons. Play a sound on the PC. With silence, they rest.

## 19. GAME

Game mode watches for games. While a game runs, it hides the mod's desktop extras. It shows them again after the game. Use it so nothing from the mod sits over your game or on a second screen.

![GAME tab: the Game mode group at the left and the Hide in games group at the right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-game.jpg)

**You need:** Nothing else. A hide switch does something only when its item is on. See the **CLOCK**, **DESKTOP**, **WINDOWS** and **MUSIC** tabs.

### Set up game mode

Game mode works by itself once it is on.

1. Open the picker with `Ctrl+Win+Alt+P`. Click **SETTINGS**, then the **GAME** tab.
2. Set **Game mode** to **ON**.
3. Under **Hide in games**, leave **ON** the items you want hidden.
4. Start a game in fullscreen. Fullscreen means the window fills the whole screen. After the wait set in **Seconds before hiding**, the items are gone.

### How a game is recognised

The mod checks the window you are using twice a second. A window counts as a game when it is visible, not minimized and not the desktop. One of these must also be true:

* Its program is in **Always a game**. The game may be in a window.
* It covers a whole screen and has no title bar. Its program is in neither the built-in list nor **Never a game**. A title bar is the strip at the top with the window's name and close button. A maximized window that has a title bar does not count.

The mod does not check if the program is really a game. Any other program that fills the screen without a title bar also counts.

After a game is found, the items stay hidden while its window stays open and still counts. This is true even if you click on another screen. When the game is closed, minimized or leaves fullscreen, the items wait. They come back after the time set in **Seconds before showing**.

### Programs that are never a game by default

A program on this list counts only if you add it to **Always a game**.

* Web browsers: `chrome.exe`, `msedge.exe`, `firefox.exe`, `opera.exe`, `brave.exe`, `vivaldi.exe`
* Video and music players: `vlc.exe`, `mpv.exe`, `mpc-hc64.exe`, `mpc-hc.exe`, `mpc-be64.exe`, `wmplayer.exe`, `microsoft.media.player.exe`, `video.ui.exe`, `potplayermini64.exe`, `spotify.exe`
* Parts of Windows: `explorer.exe`, `searchhost.exe`, `startmenuexperiencehost.exe`, `shellexperiencehost.exe`, `textinputhost.exe`, `lockapp.exe`, `logonui.exe`, `snippingtool.exe`, `screenclippinghost.exe`
* Other programs: `powerpnt.exe` (PowerPoint), `obs64.exe` (OBS), `mstsc.exe` (Remote Desktop), `windhawk.exe`
* Live wallpapers: `livelywpf.exe`, `lively.exe`, `wallpaper32.exe`, `wallpaper64.exe`, and the screen saver `scrnsave.scr`

### What each switch hides

The items are hidden on every screen.

The table under "Every setting: Hide in games" lists them.

These **DOCK** tab effects also stop while a game runs: **Running light**, **Breathing glow**, **Dance to music** and **Sparks**. They have no switch on this tab.

While a game runs, the launcher wheel does not open from its mouse button. Drag from anywhere does not move the window you are using. Drag means hold the left mouse button, move, and let go. See the **START** and **WINDOWS** tabs.

All changes on this tab take effect at once.

### Every setting: Game mode

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Game mode** | The main switch for this tab. ON watches for games and hides the items chosen under Hide in games. OFF stops watching. It also shows again anything the mod had hidden. | ON or OFF | ON |
| **Seconds before hiding** | How long a game must stay in front before the items hide, in seconds. 0 hides them almost at once. A higher number ignores programs that go fullscreen for only a moment. | 0 to 60 | 2 |
| **Seconds before showing** | How long to wait after the game is closed, minimized or no longer fullscreen before the items come back, in seconds. 0 brings them back almost at once. A higher number stops them flashing while a game changes screens. | 0 to 60 | 2 |
| **Always a game** | Programs that count as a game even in a window. Click the row to open your list of apps, with the chosen and open programs first. Type to search. Click a program to turn it on or off. **FIND IN FILE EXPLORER** adds a program that is not in the list. A program here wins over every never list. Game mode starts only while that program is the window you are using. It works only with **Game mode** on. | Any programs | None |
| **Never a game** | Programs that never count as a game, even when fullscreen. You choose them in the same way as in **Always a game**. They are added to the built-in list shown in this chapter. It works only with **Game mode** on. | Any programs | None |

A program added with **FIND IN FILE EXPLORER** gets a shortcut in the folder `Documents\Neon Windows Styler`. The shortcut keeps the program in three lists: **Always a game**, **Never a game** and **Programs left alone**. To take it off again, delete the shortcut. You can also put your own shortcuts in that folder. Windows apps such as Calculator share one program, `applicationframehost.exe`. That program is in the list while one of them is open.

### Every setting: Hide in games

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Desktop clock** | ON hides the desktop clock while a game runs. OFF leaves it showing. | ON or OFF | ON |
| **Power buttons** | ON hides the Recycle Bin, shut down and restart buttons and the uptime line while a game runs. OFF leaves them showing. | ON or OFF | ON |
| **Window borders** | ON hides the neon borders around windows while a game runs. OFF leaves them showing. | ON or OFF | ON |
| **Audio visualizer** | ON hides the audio visualizer, the shapes that move with sound, while a game runs. OFF leaves it to the visualizer's own rules. | ON or OFF | ON |
| **Now-playing card** | ON hides the now-playing card while a game runs. OFF leaves it showing. | ON or OFF | ON |

### If it does not work

* **A game is not found.** Start the game. Open the picker, click **Always a game** and click the game in the list. If it is not there, click **FIND IN FILE EXPLORER** and choose the game's file. Then click into the game.
* **A program is taken for a game.** Click **Never a game** and turn that program on. Check that it is off in **Always a game**.
* **The items stay hidden after you switch away.** The game is still open and fullscreen, for example on another screen. Minimize or close it.
* **The visualizer still disappears with its switch off.** Unless it is set to stay on top, it also stops drawing when a fullscreen program covers its screen. See the **MUSIC** tab.
* **The items do not hide.** Check that **Game mode** and the switch for that item are **ON**.

## 20. PICKER

This tab sets two shortcut keys for the themes. It also turns the picker tools on and off.

![The PICKER tab: the two shortcut keys at the left and the picker tools at the right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-picker.jpg)

**You need:** the two shortcut keys (also called hotkeys) work only when **Theme hotkeys switch the color theme** is on. It is on at the start. You can change that switch only in Windhawk.

### Use the theme keys

Use the theme keys to switch themes without opening the picker.

1. Open the picker. If it shows **FAVORITES**, click **ALL THEMES**. Click the star on each theme you like. For your saved themes, click the star on **MY THEMES**.
2. Press **Ctrl+Alt+P** anywhere in Windows. The mod applies the next starred theme. Its name shows for a moment near the bottom of the main screen.

To change one of the two keys:

1. On the **PICKER** tab, click the value of **Theme switch** or **Open this picker**.
2. Delete the old text. Type the new keys as words, for example `Ctrl+Alt+T`. Do not press the keys themselves.
3. Press **Enter**.

A key is one or more of `Ctrl`, `Alt`, `Shift` and `Win`. Then add one letter, one digit or one `F1` to `F24`. Join the parts with `+`. A single letter or digit alone means **Ctrl+Alt** and that character. Text that cannot be read as a key is dropped, and the old key stays.

**TAKEN** after a key means Windows did not let the mod have it. Another program already uses that key. The key does nothing for the mod until you choose another one. Giving both rows the same keys also marks one as **TAKEN**. The **HEALTH** page shows the same problem as **TAKEN BY ANOTHER APP**.

### Every setting: Shortcut keys

These two rows hold the two shortcut keys.

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Theme switch** | The keys that switch to the next starred theme from anywhere in Windows. If no theme has a star, they switch to the next theme in the list. If you empty this row, it goes back to Ctrl+Alt+P. | Keys such as `Ctrl+Alt+P` | `Ctrl+Alt+P` |
| **Open this picker** | The keys that open the picker from anywhere in Windows. You cannot leave this row empty. | Keys such as `Ctrl+Win+Alt+P` | `Ctrl+Win+Alt+P` |

### Every setting: Picker tools

These three rows turn picker tools on or off.

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Setting search** | ON shows the **SEARCH** button in the picker. OFF hides it. | ON or OFF | ON |
| **Profiles** | ON shows the **PROFILES** button on the **HEALTH** page. OFF hides it and stops profiles from loading by themselves. Your saved profiles stay on the PC, and they come back when you turn it on again. | ON or OFF | ON |
| **First-start setup** | ON shows a few questions the first time the mod runs. It also shows the button on the **HEALTH** page that opens them again. OFF turns both off. | ON or OFF | ON |

### If it does not work

* **The picker does not open with its keys.** In Windhawk, open this mod's **Settings** tab. Check that **Theme hotkeys switch the color theme** is on. If it is on, another program may use the keys. Then type other keys into **Theme picker keys** there.
* **A key shows TAKEN.** Type a different combination. Or close the program that uses that key, then change any setting of the mod.
* **The theme key always gives the same theme.** Only that theme has a star. Star more themes, or remove the star. Your saved themes show their stars on **MY THEMES**.

## 21. RGB

RGB means the colored lights of your PC. This tab makes those lights follow your theme, so your PC and your screen match. It works through SignalRGB, a separate free program that controls the lights in the PC. That includes keyboards, fans, light strips and other parts. Here you choose the moving pattern, its colors and its glow.

![The RGB tab with its Look, Colors and Glow settings and a live picture of the lights under them](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-rgb.jpg)

![The page of Look: a small picture of each of the 13 looks in the colors of the theme](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/rgb-look.jpg)

**You need:** SignalRGB, and lights that it can control. The look **Spotify visualizer** shows bars that move with your Spotify music. It also needs the Spotify desktop app. It needs **Beat with Spotify** ON on the **RGB FX** tab too.

### Set up the lights

You do this once. It gives your lights the colors of your theme. It is off until you turn it on.

Follow the steps under "Set up SignalRGB, the lights and the cooler screen" in the install chapter. About half a minute later, your lights show the theme colors.

### Use the looks

A look is the moving pattern on your lights. Pick the one you like best.

1. On the **RGB** tab, click **Look**. A page shows a small still picture of each pattern in your theme colors.
2. Click the one you want. Your lights change within a few seconds.

Every change on this tab shows like this. You do not need **RESTART EXPLORER TO APPLY**. The pictures below show one theme. Your lights use your own theme colors.

**Slime.** Soft blobs of the second color drift over dark veins of the first.

![Slime look on the lights](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/rgb-slime.jpg)

**Sweep.** Wide bands of color slide from left to right. While your window edges pulse, the whole picture fades between the two colors instead (see below).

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

**Stars.** Dots spread over the background twinkle.

![Stars look on the lights](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/rgb-stars.jpg)

**Grid.** A floor of lines runs toward you from far away.

![Grid look on the lights](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/rgb-grid.jpg)

**Lightning.** Zigzag bolts strike at random places over a tint of color that gets brighter with each bolt.

![Lightning look on the lights](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/rgb-lightning.jpg)

**Heartbeat.** A glow in the middle swells twice, like a heartbeat.

![Heartbeat look on the lights](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/rgb-heartbeat.jpg)

**Spotify visualizer.** Bars jump with the music from the Spotify desktop app. The bass, which is the low sounds, is on the left. When it is quiet, the bars rest as short stubs.

![Spotify visualizer look on the lights](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/rgb-visualizer.jpg)

The **RGB FX** tab adds extra effects on top of any look. These are a beat from Spotify and the volume as brightness. Your lights can also turn red when the PC runs hot. They can blink when a window wants your attention.

**Pulse (RGB joins in)** is a switch on the **WINDOWS** tab. It is on at the start. While it and **Window borders** are on, your lights pulse together with the window edges. The two theme colors trade places in the same beat. **Sweep** then fades instead of sliding. So **Flow speed**, **Shape size %** and the third color do nothing in **Sweep**. **Beat seconds** does nothing then in any look.

To see **Sweep** slide, turn **Pulse (RGB joins in)** off.

### What the mod changes in SignalRGB

The mod adds a few things to SignalRGB so it can set your lights. This list shows you what they are. An effect is a light pattern that SignalRGB can play. A macro is a small saved task in SignalRGB. A macro action is one step that a macro can do.

* It adds an effect named **Neon Theme** (the file `Neon Theme.html` in `Documents\WhirlwindFX\Effects`).
* It adds a macro action (the file `Neon Theme Colors.js` in `Documents\WhirlwindFX\Macroscripts\Actions`).
* It adds a cooler screen face, a picture design for the small screen on a liquid cooler. This is the file `Neon Windows Styler.html` in `Documents\WhirlwindFX\LCDFaces`. It is added even while **Neon face on the screen** on the **LCD** tab is **OFF**.
* It makes a macro named **Neon Theme Sync** and runs it to switch SignalRGB to **Neon Theme**. This happens when SignalRGB starts. It also happens when your theme or these settings change.
* The mod writes these files again if they differ from its own copy. So your own edits to them do not last.

The settings of this tab are also on the page of the **Neon Theme** effect in SignalRGB. There, **Spotify visualizer** is named **Visualizer**. A change you make there shows in the picker when you open it. The two theme colors always come from your theme.

### Go back to your own effect

Do this if you want your lights to stop following the theme. Keep this order.

1. If you use the mod's screen on a liquid cooler, turn it off first (see the **LCD** tab).
2. On the **RGB** tab, set **Follow the theme** to **OFF**. Do this before the next step, or the mod can switch SignalRGB back to **Neon Theme**.
3. In SignalRGB, pick the effect you want. The mod does not pick your earlier effect for you.

The **Neon Theme** effect, the macro action and the macro stay in SignalRGB. They do nothing to your lights unless you choose the effect or run the macro.

### Every setting: Look

These rows choose the pattern on your lights and how it moves and looks.

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Follow the theme** | The main switch of this tab. ON puts your lights on the mod's own SignalRGB effect, **Neon Theme**, in your theme colors. OFF leaves SignalRGB alone. It needs SignalRGB. Restart SignalRGB once after the first time you turn this on. | ON or OFF | OFF |
| **Look** | The moving pattern on the lights. A click opens a page with a small picture of each one. The choices are Slime (soft blobs), Sweep (sliding bands of color) and Waves (wavy lines). Then come Rings (growing circles), Scanner (a bar going back and forth) and Rain (falling streaks). Then come Plasma (flowing swirls), Fire (rising flames) and Stars (twinkling dots). Then come Grid (a floor of lines), Lightning (flashing bolts) and Heartbeat (a double pulse from the middle). The last one is Spotify visualizer (sound bars, which need the Spotify desktop app). | Slime, Sweep, Waves, Rings, Scanner, Rain, Plasma, Fire, Stars, Grid, Lightning, Heartbeat, Spotify visualizer | Slime |
| **Flow speed** | How fast the pattern moves. 1 is slowest and 10 is fastest. It does not change Lightning or Spotify visualizer. | 1 to 10 | 3 |
| **Brightness %** | How bright all the lights are, alerts included. 100 is full brightness and lower numbers are darker. | 5 to 100, step 5 | 100 |
| **Shape size %** | How large or thick the shapes are. Low numbers give fine detail and high numbers give big shapes. In Spotify visualizer it only changes how thick the **Line** bar shape is. You choose that shape on the **RGB FX** tab. | 25 to 300, step 25 | 100 |
| **Shape amount %** | How many shapes there are. In Lightning, it is how often a bolt strikes. It works in Slime, Waves, Rings, Rain, Stars, Grid and Lightning. Scanner gets a second bar from 150. It does nothing in Sweep, Plasma, Fire, Heartbeat and Spotify visualizer. | 25 to 300, step 25 | 100 |
| **Softness** | Blurs the whole picture. 0 is sharp and 20 is very soft. | 0 to 20 | 0 |
| **Direction** | Turns or flips the whole picture. Normal leaves it as drawn. Flip sideways swaps left and right. Upside down swaps top and bottom. Turn left and Turn right turn it a quarter turn. | Normal, Flip sideways, Upside down, Turn left, Turn right | Normal |
| **Mirror** | Shows the picture twice, like in a mirror. Off shows it once. Left and right mirrors it across the middle from side to side. Top and bottom mirrors it from top to bottom. Both does the two together. | Off, Left and right, Top and bottom, Both | Off |

### Every setting: Colors

These rows choose which colors the lights use and how the colors mix.

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Third color on** | ON mixes a third color of your own with the two theme colors. OFF uses only the two theme colors. | ON or OFF | OFF |
| **Third color** | The third color. Click it to choose it on the color wheel, or type its code there. It is dim while nothing uses it. To use it, turn **Third color on** ON or set **Halo color** to Third. The halo is the soft light around the shapes. | Any color | `#ff2fa0` |
| **Blending** | How one color fades into another. Smooth mixes them directly, which can look gray or brown between opposite colors. Vivid goes around the color wheel, so the middle stays colorful. You see it in Slime, Sweep, Plasma, Fire and Spotify visualizer. You also see it while the colors pulse or swap. | Smooth, Vivid | Smooth |
| **Rainbow drift** | Slowly moves your colors through the rainbow. 0 is off, 1 is very slow and 10 is fastest. The background, black, white and gray do not change. | 0 to 10 | 0 |
| **Background** | The color behind the shapes. Click it to choose it on the color wheel, or type its code there. Sweep covers the whole picture, so you do not see it there. | Any color | `#000000` |

### Every setting: Glow

These rows make the lights beat and add soft light around the shapes.

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Glow beat** | ON makes the lights fade darker and back to full in a steady beat. OFF keeps them steady. It does not work in Spotify visualizer. While Spotify plays with **Beat with Spotify** ON (**RGB FX** tab), the music's beat takes its place. | ON or OFF | ON |
| **Beat seconds** | How long one beat lasts. 1 is quick and 20 is very slow. It needs **Glow beat**. While the window border pulse is on (see the **WINDOWS** tab), the border's beat time is used instead. | 1 to 20 | 2 |
| **Beat depth %** | How dark the lights get between two beats. 0 means no visible beat and 100 goes fully dark. It needs **Glow beat**. | 0 to 100, step 5 | 55 |
| **Halo size %** | How far the soft light around the shapes reaches. 0 is off and higher is wider. It works in Waves, Rings, Scanner, Rain, Stars, Grid, Lightning and Spotify visualizer. It also widens **Bloom %**. | 0 to 300, step 25 | 100 |
| **Halo strength** | How strong the soft light around the shapes is. 1 is gentle and 4 is strongest. It needs **Halo size %** above 0 and works in the same looks. | 1 to 4 | 1 |
| **Halo color** | The color of the soft light around the shapes. Match shape uses each shape's own color. First and Second use your theme colors. Third uses the **Third color**, even with **Third color on** OFF. White is white. It needs **Halo size %** above 0. | Match shape, First, Second, Third, White | Match shape |
| **Bloom %** | Adds a glow over the whole picture, in every look. 0 is off and 100 is strongest. | 0 to 100, step 5 | 0 |

### If it does not work

Find your problem in this list and do what it says. The **HEALTH** page shows which parts of the mod are running.

* **The lights do not change.** Check that **Follow the theme** is **ON**. Then close SignalRGB completely and open it again. Then open the **HEALTH** page. The **SignalRGB** row should say **IN SYNC**.
* **HEALTH says RESTART SIGNALRGB ONCE.** Close SignalRGB completely and open it again.
* **HEALTH says NOT RUNNING.** Start SignalRGB and wait about half a minute.
* **HEALTH says NOT REACHED.** SignalRGB runs but does not answer yet. Wait a moment. If the message stays, restart SignalRGB.
* **You installed SignalRGB after turning the switch on.** Open SignalRGB once. Set **Follow the theme** to **OFF**. Then set it to **ON**. Then restart SignalRGB.
* **You want another SignalRGB effect.** Turn **Follow the theme** off first.
* **A setting does nothing.** Some settings work only in some looks. The tables above say which.

## 22. RGB FX

This tab adds extra effects to the lights in your PC. They can move with your Spotify music and show the volume. They can warn you when the computer is hot. They can blink when a window wants you. These five features are separate, so use only the ones you like.

The colors and basic look of the lights are on the **RGB** tab. All changes here show at once. You never need to restart Explorer, the part of Windows that draws the taskbar.

The mod adds its own effect to SignalRGB, called **Neon Theme**. You find the Spotify beat, visualizer bar and blink settings on that effect's page in SignalRGB too. The volume and heat alert settings are only in the picker, the neon window where you change everything.

![RGB FX tab with the Spotify beat, visualizer bars, volume, heat alert and attention settings](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-rgb-beat.jpg)

**You need:**

* The SignalRGB program, running.
* Lights that SignalRGB can control.
* **Follow the theme** on the **RGB** tab turned on.

After you turn **Follow the theme** on for the first time, restart SignalRGB once. While **Follow the theme** is on, a small live picture under this tab shows what the lights are doing. Some features need more. Each one says so below.

### Spotify beat

The lights pulse in time with the bass, the low notes, of your Spotify music. Sounds from other programs do nothing. Spotify's own volume setting does not change the effect.

#### Set it up

1. Install the Spotify desktop app, the program on your PC. The web player in a browser does not work.
2. Press `Ctrl+Win+Alt+P` to open the picker.
3. Click **SETTINGS**. You see the tabs.
4. Click the **RGB FX** tab.
5. Set **Beat with Spotify** to **ON**.
6. Play a song and watch the lights.

#### Use it

* Just play music. While Spotify plays, its beat replaces **Glow beat** (**RGB** tab). The normal effect comes back about 2 seconds after the last beat.
* Try the **Beat style** choices while you play a song with clear bass.

#### Every setting: Spotify beat

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Beat with Spotify** | The lights move with the bass of the Spotify desktop app, and no other program. The **Spotify visualizer** look needs this switch too. If it is off, its bars stay at rest. | ON or OFF | ON |
| **Beat style** | What happens on each hit (beat). **Flash** dims the lights, then brightens them on the hit. **Swap colors** trades the first and second color. **Zoom** makes the picture up to 30% bigger. **Flash and zoom** does both Flash and Zoom. This changes nothing in the **Spotify visualizer** look. | Flash, Swap colors, Zoom, Flash and zoom | Flash |
| **Beat power %** | How strongly a hit shows. Higher makes soft hits show more, up to the full effect. Lower keeps every beat gentle. This changes nothing in the **Spotify visualizer** look. | 25 to 200, step 25 | 100 |
| **Dim between %** | How dark the lights are between hits. It works only with **Flash** and **Flash and zoom**. 0 is no dimming, so **Flash** then shows nothing. 100 is black. This changes nothing in the **Spotify visualizer** look. | 0 to 100, step 5 | 75 |
| **Beat fade (ms)** | How quickly a hit fades away. After this time, about a third of it is left. Lower gives short sharp beats. Higher gives long soft ones. This changes nothing in the **Spotify visualizer** look. | 60 to 800, step 20 | 180 |

### Visualizer bars

The lights show your Spotify music as moving bars, like the display on a stereo. These settings only change the **Spotify visualizer** look.

![The Spotify visualizer look: a row of bars of different heights](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/rgb-visualizer.jpg)

#### Set it up

1. Open the picker (`Ctrl+Win+Alt+P`) and click **SETTINGS**.
2. Click the **RGB** tab.
3. Set **Look** to **Spotify visualizer**.
4. Click the **RGB FX** tab.
5. Check that **Beat with Spotify** is **ON**.
6. Play a song in the Spotify desktop app.
7. Change the settings under **Visualizer bars** until you like the picture.

#### Use it

* The bars grow to fit the music. So they stay lively even at a low Spotify volume.
* Without music, the bars rest as short stubs.

#### Every setting: Visualizer bars

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Number of bars** | How many bars you see. The mod measures 16 bands (ranges) of sound. Fewer bars combine bands. More bars add in-between steps. | 4 to 32 | 16 |
| **Width %** | How much of its place each bar fills. Lower leaves wider gaps. 100 makes the bars touch. It does not change the **Line** shape. | 10 to 100, step 5 | 80 |
| **Height %** | How far the loudest bar reaches. 100 uses the whole picture. | 25 to 100, step 5 | 100 |
| **Shape** | **Bars** have square ends. **Rounded** bars have round ends. **Blocks** are stacks of small pieces. **Dots** show only the tip of each bar. **Line** joins the tips into one line. The line's thickness follows **Shape size %** on the **RGB** tab. | Bars, Rounded, Blocks, Dots, Line | Bars |
| **Grow from** | **Bottom** grows upward and **Top** grows downward. **Middle** grows both ways from the center line. **Left** grows to the right and **Right** grows to the left. With these two, the bars are stacked from top to bottom. | Bottom, Top, Middle, Left, Right | Bottom |
| **Bass position** | Where the low notes are. **Start** puts them on the left, **End** on the right. **Middle** puts them in the center, with higher notes toward both sides. If **Grow from** is **Left** or **Right**, **Start** means the top and **End** the bottom. | Start, End, Middle | Start |
| **Colors** | **Across** gives each bar one color. The row changes from the first theme color to the second. **Along each bar** fades from the first color at the base to the second at full height. If the bars grow from the middle, it fades from the center outward. | Across, Along each bar | Across |
| **Fall speed** | How fast the bars and peak marks sink after a loud moment. 1 is slow and smooth. 10 is fast and jumpy. | 1 to 10 | 4 |
| **Peak marks** | Adds a small mark over each bar. It stays at the bar's recent high point and sinks slowly. The **Line** shape has no marks. | ON or OFF | OFF |

### Volume

For a moment, the lights can show your Windows volume. When you change the Windows volume, the lights change brightness. Half volume gives half brightness. Mute turns the lights off.

#### Set it up

1. Open the picker (`Ctrl+Win+Alt+P`) and click **SETTINGS**.
2. Click the **THEME** tab.
3. Set **Clock, idle screen, popups** to **ON**.
4. Click the **RGB FX** tab.
5. Set **Shows the volume** to **ON**.
6. Change the volume and watch the lights.

#### Every setting: Volume

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Shows the volume** | While you change the volume, the lights are as bright as the volume is loud. They are off while muted. It needs **Follow the theme** on the **RGB** tab. It also needs **Clock, idle screen, popups** on the **THEME** tab. The **Volume** popup itself can be off. | ON or OFF | ON |
| **Time (ms)** | How long after your last volume change the normal brightness comes back. It counts in thousandths of a second (1000 is one second). | 300 to 5000, step 100 | 1500 |

### Heat alert

This warns you when your PC gets too hot. The lights and window borders turn red. It watches the processor (CPU) and the graphics card (GPU), the part that draws what you see on the screen.

#### Set it up

1. Open the picker (`Ctrl+Win+Alt+P`) and click **SETTINGS**.
2. Click the **RGB FX** tab.
3. Set **Red when hot** to **ON**. It starts as **OFF**.
4. Set **CPU heat limit** and **GPU heat limit**. If you are not sure, keep the starting values.
5. If you want red window borders too, click the **WINDOWS** tab.
6. Turn on **Window borders**.

#### Use it

* The mod checks the temperatures about every 5 seconds. The warning starts after two checks in a row at or over a limit. So a very short spike does not start it.
* It ends after two checks with both temperatures more than 8 degrees under their limits. It also ends if SignalRGB closes or gives no temperature for a minute.
* While the warning is on, the **HEALTH** page shows **(HEAT)** in the **SignalRGB** row.

#### Every setting: Heat alert

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Red when hot** | The lights and window borders turn red while the processor or graphics card is too hot. It needs **Follow the theme** on the **RGB** tab. SignalRGB must be running, because it reads the temperatures. The borders also need **Window borders** on the **WINDOWS** tab. | ON or OFF | OFF |
| **CPU heat limit** | The processor temperature, in degrees Celsius, that starts the warning. Lower warns sooner. Higher warns only when it gets hotter. | 60 to 105 | 90 |
| **GPU heat limit** | The graphics card temperature, in degrees Celsius, that starts the warning. Lower warns sooner. Higher warns only when it gets hotter. | 60 to 100 | 83 |

### Attention

The lights blink when a window wants you, so you do not miss it. For example, its taskbar button flashes because of a new message.

#### Set it up

1. Open the picker (`Ctrl+Win+Alt+P`) and click **SETTINGS**.
2. Click the **WINDOWS** tab.
3. Turn on **Window borders**.
4. On the same tab, turn on **Blink on attention**.
5. Click the **RGB FX** tab.
6. Set **Blink on attention** to **ON**.

#### Use it

* Switch to the window that wants you, and the blinking stops. A window you are already using does not make the lights blink.

#### Every setting: Attention

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Blink on attention** | The lights blink in the two theme colors when a window in the background wants you. They blink until you switch to it. It needs **Window borders** and **Blink on attention** on the **WINDOWS** tab. | ON or OFF | ON |
| **Blinks per second** | How many times a second the lights change color while blinking. 1 is calm and 3 is quick. Only 3 keeps time with the blinking window border. | 1 to 3 | 3 |

### If it does not work

* **None of these effects work.** Check that SignalRGB is running. Check that **Follow the theme** on the **RGB** tab is on. Then open the **HEALTH** page. The **SignalRGB** row should say **IN SYNC**. If it says **RESTART SIGNALRGB ONCE**, close SignalRGB and start it again.
* **You picked another effect inside SignalRGB.** These features are part of the **Neon Theme** effect. Choose **Neon Theme** in SignalRGB again.
* **The lights never turn red.** The mod reads only two SignalRGB sensors (temperature readings). Their names are **CPU Package Temp** and **GPU Core Temperature**. If SignalRGB has no sensor with one of these names, that part never warns.
* **No beat.** Use the Spotify desktop app, not the web player. Check that **Beat with Spotify** is on. Right after SignalRGB starts, wait half a minute.
* **The beat style, power, dim or fade changes nothing.** The **Spotify visualizer** look shows bars instead. It does not use these four.
* **The bar settings change nothing.** Set **Look** on the **RGB** tab to **Spotify visualizer**.
* **The volume does not change the brightness.** Check **Clock, idle screen, popups** on the **THEME** tab.
* **The heat warning is not fully red.** A third color stays as it is. **Rainbow drift** turns the red into other colors. On the **RGB** tab, turn off **Third color on** and set **Rainbow drift** to 0.
* **The lights do not blink.** Check **Blink on attention** on the **RGB FX** tab. Then check **Window borders** and **Blink on attention** on the **WINDOWS** tab.

## 23. LCD

A liquid cooler cools your PC with liquid, and many have a small screen. SignalRGB is a separate free program that can control that screen. This tab puts a neon face on it. A face is the whole design shown on the screen. It has a clock, two gauges, a wide box and your own photo, GIF or video. A sensor is one reading of your PC, such as a temperature. A gauge is a round dial, and the wide box shows more readings. It uses your theme colors.

![The LCD tab with its seven pages and picture thumbnails, and a live view of the cooler screen under it](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-lcd.jpg)

**You need:** a cooler with a screen that SignalRGB controls, and SignalRGB running. You also need **Follow the theme** set to **ON** on the **RGB** tab.

The LCD tab is in the picker, the neon window where you change everything. A tab is one of the pages along the top of its settings. The LCD tab has seven pages of its own: **PICTURES**, **LAYOUT**, **GLOW**, **CLOCK**, **GAUGES**, **BOTTOM PANEL** and **ALERTS**. All changes show within a few seconds. Nothing here needs **RESTART EXPLORER TO APPLY**.

While the tab is open, you see a live view of the cooler screen. It is a copy that changes as the screen changes. It shows under the picker, or above it when there is too little room below. With two cooler screens, it shows only the first.

Under the picture stand the name of the screen, its size and its shape, such as ROUND or WIDE.

A setting is one line that you can change. A dim (faded) setting has nothing to change right now, usually because its switch is off. A switch is a setting that is ON or OFF. While **Neon face on the screen** is **OFF**, all the settings on the other six pages are dim.

To change a number, click the minus or plus. You can also click the number and type a new one. To change a text, click it, type and press **Enter**. To cancel, press **Esc**.

### PICTURES page

This page turns the face on and chooses the picture. Start here if you want the face on your cooler.

#### Set it up

These steps put the neon face on your cooler screen.

![A photo under the clock on the cooler screen, with gauges and readings at the right](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/lcd-photo.jpg)

1. Press `Ctrl+Win+Alt+P`. The picker opens.
2. Click **SETTINGS**, then the **RGB** tab.
3. Set **Follow the theme** to **ON**.
4. Click the **LCD** tab.
5. On the **PICTURES** page, set **Neon face on the screen** to **ON**.
6. Wait for **THE NEON FACE IS ON** at the bottom of the tab.

If SignalRGB has just started, that bottom line counts down from 90 seconds. Leave SignalRGB open, because each restart begins the count again. If the line says **RESTART SIGNALRGB ONCE**, close SignalRGB completely and start it again.

In SignalRGB the face is called **Neon Windows Styler**. You can also change the **LAYOUT**, **GLOW**, **CLOCK**, **GAUGES**, **BOTTOM PANEL** and **ALERTS** settings there. A change in one also shows in the other. You can choose the picture only in the picker.

To get the earlier face back, set **Neon face on the screen** to **OFF**. Do this while **Follow the theme** is still **ON** and SignalRGB is running. If the earlier face is not known or was deleted, SignalRGB's plain screen shows.

#### Use it

Here you put your own picture on the screen.

1. Click **OPEN FOLDER**. The folder **Neon Windows Styler** inside your **Pictures** folder opens.
2. Copy your files into it: PNG, JPG, JPEG, BMP, WebP, GIF, MP4, WebM or MOV.
3. Go back to the picker.
4. Click a small picture. This also turns the face on.

The list shows 12 files per page, in name order. Click **<** or **>** to turn pages. It shows only the first 240 files. It does not look into folders inside the folder. Small tags mark each **GIF** and **VIDEO**.

**Photos, GIFs and videos.** A still photo is stored inside the face, so it needs no extra permission. A very large photo is made smaller for you. SignalRGB plays GIFs, videos and animated (moving) pictures under the face. It must be allowed to read them. A photo larger than 64 MB needs that permission too.

**Allow GIFs and videos.** SignalRGB needs your OK once before it can read your folder.

1. Click **ALLOW VIDEOS**. The picker hides and SignalRGB opens a folder window.
2. Select the folder **Pictures**, then **Neon Windows Styler**.
3. Confirm your choice. The picker comes back.
4. If your GIF or video is not on the cooler screen yet, click it.

**Layouts.** The face fits itself to the shape of your screen.

| Shape | What it looks like |
|---|---|
| **ROUND** | The two gauges run along the left and right edge. The clock, the temperatures and the bottom panel stand between them. |
| **SQUARE** | The clock is at the top. The gauges and the bottom panel are below it. |
| **WIDE** | The clock and the picture are on the left. The gauges and the bottom panel are on the right. |
| **TALL** | The clock is at the top. The gauges stand above each other, with the bottom panel at the bottom. |
| **STRIP** | Everything stands in one row, on a very flat screen. |

![The face on a round, a square, a tall and a very flat screen](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/lcd-shapes.jpg)

These pictures are made by a test program. Only the wide layout has been checked on a real cooler so far.

A screen less than 300 pixels wide or high is too small for the bottom panel, unless its shape is WIDE. On such a screen and on a round one, the extra readouts show only when one has a warning. The warning then takes the place of your text.

**Which pictures look best.** On a wide screen, each **Picture place** has a different shape. Picking a picture with that shape makes it fit well.

* **Under the clock**: a wide picture, about 3 wide by 2 high. Keep the subject in the middle. The top and right edges fade out.
* **Left side**: a square picture, with a dark top where the clock stands.
* **Whole screen**: a very wide picture, about 2.3 wide by 1 high, with a dark top left. Put the subject left of the middle, because the boxes cover most of the right half.

The boxes are the gauges and the wide box. On every other shape, the picture fills the whole screen behind the clock and the boxes. Use a picture with the shape of your screen. To see more of it, turn a gauge or the bottom panel off. The tiny dot displays of some coolers are not supported.

#### Every setting: PICTURES

These two settings turn the face on and pick what it shows.

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Neon face on the screen** | **ON** puts the Neon face on every supported cooler screen. It keeps the face that was there before. **OFF** brings that earlier face back. It needs **Follow the theme** on the **RGB** tab. So turn this off before you turn that off. | ON or OFF | OFF |
| **Picture, GIF or video** | The photo, GIF or video on the screen. Click a small picture under this row to choose it. Click this row to open the picture folder. The **X** removes the picture. A neon sun, a glowing drawing of a sun, then shows instead. | A file from your picture folder | Empty |

### LAYOUT page

This page places, sizes and darkens the picture and adds your own text. Use it to make your picture fit well and stay easy to read.

![A photo filling the whole cooler screen behind the clock and the boxes](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/lcd-full.jpg)

#### Set it up

These steps help you fit your picture to the screen.

1. Click the **LCD** tab.
2. Click the **LAYOUT** page.
3. Click **Picture place** until the live view looks right.
4. Click **Picture fit** until the live view looks right.
5. Change **Picture size %**, **Picture left or right %** and **Picture up or down %** until you like the picture.
6. If text is hard to read, raise **Darken picture %**.

These settings also work on the neon sun that shows when no picture is chosen.

#### Every setting: Picture

These settings change where the picture is and how it looks.

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Picture place** | Where the picture stands on a wide screen. **Under the clock**: the lower left, below the time. **Left side**: the whole left half, with the clock on top. **Whole screen**: everything, behind the clock and the boxes. All other shapes always use the whole screen. | Under the clock, Left side, Whole screen | Under the clock |
| **Picture fit** | **Fill** covers the whole space and cuts off what sticks out. **Show all of it** shows the complete picture. That can leave empty strips at the sides or above and below. | Fill, Show all of it | Fill |
| **Picture size %** | 100 is the normal size. Higher zooms in and cuts off the edges. Lower makes the picture smaller, with empty space around it. | 25 to 400, step 5 | 100 |
| **Picture left or right %** | 0 leaves the picture in the middle of its place. A positive number moves it to the right. A negative number moves it to the left. | -100 to 100, step 5 | 0 |
| **Picture up or down %** | 0 leaves the picture in the middle of its place. A positive number moves it down. A negative number moves it up. | -100 to 100, step 5 | 0 |
| **Darken picture %** | 0 leaves the picture as it is. Higher makes it darker, so the text is easier to read. Where the clock lies on the picture, its top is darkened a bit more. | 0 to 90, step 10 | 0 |
| **Picture movement** | Slow movement for a still picture or the neon sun. **None**: it stands still. **Slow zoom**: it grows a little and shrinks again. **Drift**: it glides left and right. **Sway**: it tilts gently both ways. A GIF or video moves by itself, so the row is dim then. | None, Slow zoom, Drift, Sway | None |

#### Every setting: Screen

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Screen shape** | Tells the face whether your screen is round. **Automatic** uses what the mod knows about your cooler. Choose **Round** if the edges of the face are cut off. Choose **Not round** if your square screen shows the round layout. It changes nothing on a wide, tall or very flat screen. | Automatic, Round, Not round | Automatic |

#### Every setting: Text

These settings put your own words on the screen.

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Text under the picture** | Your own word or two, in capital letters along the bottom left of the screen. Leave it empty for no text. While **Song on the cooler** on the **MUSIC** tab is on and a song plays, the song shows here instead. | Any text | Empty |
| **Text size %** | The size of that text. Below 100 is smaller, above 100 is larger. Only a wide screen goes above 130. The row is dim while there is no text. | 25 to 200, step 5 | 100 |

### GLOW page

The face is what the small screen on your PC cooler shows. This page sets its soft light and moving lights.

![The face without a picture: a neon sun with a glow, a turning ring and lit boxes](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/lcd-none.jpg)

#### Set it up

1. Click the **LCD** tab. You see its pages.
2. Click the **GLOW** page. You see the light settings.
3. Click a switch and watch the live view. The live view shows the cooler screen.

The glow is strongest without a picture. Over a photo it is very faint, so the photo stays clear.

#### Every setting: Glow

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Glow** | **ON** shows a soft cloud of light in the theme colors. It is around the neon sun, or faintly over your picture. **OFF** removes it. | ON or OFF | ON |
| **Glow strength** | How bright the light is. **Low** is faint, **Medium** is in between, and **High** is bright. It needs **Glow**. | Low, Medium, High | Medium |
| **Glow breathes** | **ON** lets the light slowly grow and fade. **OFF** keeps it steady. It needs **Glow**. | ON or OFF | ON |
| **Breathes faster under load** | Load means how hard a part works. **ON** makes the light breathe faster as the two load sensors rise. It goes from one breath in 5 seconds to one in about 1.4 seconds. It needs **Glow** and **Glow breathes**. It also needs **Show load under gauges** on the **GAUGES** page, or it stays slow. | ON or OFF | ON |
| **Glow turns red when hot** | **ON** turns the light orange when a gauge temperature reaches its warning value. It turns red at the critical value. The CPU (processor) and GPU (graphics card) each have their own values. It needs **Glow**, and **Hot temperature colors** on the **ALERTS** page. | ON or OFF | ON |

#### Every setting: Lights

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Spinning ring** | A ring of short lines that turns at the bottom left of the screen. | ON or OFF | ON |
| **Light around panels** | A short white streak that runs around the edge of each of the three boxes. | ON or OFF | ON |

### CLOCK page

This page sets the clock and date on the cooler screen. It is not the same as the **CLOCK** tab.

#### Set it up

1. Click the **LCD** tab. You see its pages.
2. Click its **CLOCK** page. You see the clock settings.
3. Set **Show clock** to **ON**. The time and date show on the cooler screen.
4. Choose how the time and date look, with the rows below.

#### Every setting: Clock

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Show clock** | The time and date at the top left. **OFF** hides both. The picture keeps its place and size. | ON or OFF | ON |
| **Clock size %** | 100 is normal. Above 100 the clock grows to the right and down. It can then cover the boxes. Only a wide screen goes above 100. | 50 to 200, step 5 | 100 |
| **24-hour clock** | **ON** shows 14:00. **OFF** shows 2:00 with PM beside it. | ON or OFF | OFF |
| **Seconds** | **ON** adds the seconds to the time, in slightly smaller digits. | ON or OFF | OFF |
| **Seconds line** | **ON** draws a bright dot and bar that run along the line under the time. They run along it once a minute. | ON or OFF | ON |

#### Every setting: Date

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Date** | **ON** shows the date above the time. It needs **Show clock**. | ON or OFF | ON |
| **Date style** | How the date is written. The picker shows today's date in each style. **Weekday month day** uses short English names. **Month/day/year** starts with the month. **Day/month/year** starts with the day. **Year-month-day** starts with the year. | Weekday month day, Month/day/year, Day/month/year, Year-month-day | Weekday month day |

### GAUGES page

A gauge is a round meter with a number in it. A sensor is one reading of your PC, such as a temperature or a load. This page sets what your two gauges show.

![The GAUGES page with settings for the left and right gauge, and the live view](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-lcd-gauges.jpg)

#### Set it up

1. Click the **LCD** tab. You see its pages.
2. Click the **GAUGES** page. You see the gauge settings.
3. Set **Show left gauge** or **Show right gauge** to **ON**. That gauge shows.
4. Choose its sensor, as shown below.
5. Type a label (a title) that matches the sensor.

#### Use it

This is how you choose what a gauge measures.

![The sensor list with each sensor's name and its reading](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/tab-lcd-sensors.jpg)

1. Click a sensor setting. A list opens with all sensors that SignalRGB offers, and their readings.
2. To turn the pages, click **EARLIER** or **MORE**, or use the mouse wheel.
3. Click a sensor to use it. To keep the old one, click **BACK**.

The **BOTTOM PANEL** page uses the same list. Which sensors you have depends on your PC and SignalRGB. The label does not change when you pick another sensor. Change the label yourself. Some sensors do not measure temperature. For those, also set **full at** to a value that fits.

#### Every setting: Left gauge

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Show left gauge** | **ON** shows the left round gauge and its box. **OFF** leaves that space empty. | ON or OFF | ON |
| **Left gauge sensor** | What the left gauge measures. Click to choose from the sensors SignalRGB offers, with their readings. **None** shows two dashes. | A sensor from the list | `CPU Package Temp` |
| **Left gauge label** | The title above the left gauge, in capital letters. With two or more words, the first one is colored. | Any text | `CPU TEMP` |
| **Left gauge full at** | The reading that lights the whole ring. It uses the sensor's own unit. Temperatures use °C, also when **Fahrenheit** is on. A lower number fills the ring sooner. | 1 to 10000, step 10 | 100 |
| **Left gauge load sensor** | The sensor for the **LOAD** percentage under the left gauge. It is usually the processor load. It needs **Show load under gauges**. | A sensor from the list | `CPU Load` |

#### Every setting: Both gauges

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Show load under gauges** | **ON** shows a **LOAD** percentage under both gauges. | ON or OFF | ON |
| **Number size %** | Size of the big numbers in both gauges and the bottom box. It also sizes the load numbers. Below 100 is smaller, above 100 is larger. | 50 to 120, step 5 | 100 |

#### Every setting: Right gauge

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Show right gauge** | **ON** shows the right round gauge and its box. **OFF** leaves that space empty. | ON or OFF | ON |
| **Right gauge sensor** | What the right gauge measures. Click to choose from the sensor list. **None** shows two dashes. | A sensor from the list | `GPU Core Temperature` |
| **Right gauge label** | The title above the right gauge, in capital letters. With two or more words, the first one is colored. | Any text | `GPU TEMP` |
| **Right gauge full at** | The reading that lights the whole ring. It uses the sensor's own unit. Temperatures use °C, also when **Fahrenheit** is on. A lower number fills the ring sooner. | 1 to 10000, step 10 | 100 |
| **Right gauge load sensor** | The sensor for the **LOAD** percentage under the right gauge. It is usually the graphics card load. It needs **Show load under gauges**. | A sensor from the list | `GPU Load` |

#### Every setting: Units

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Fahrenheit** | **ON** shows temperatures in °F. You still type the warning, critical and "full at" values in °C. | ON or OFF | OFF |

### BOTTOM PANEL page

The bottom panel is the wide box under the gauges (the meters on the cooler screen). It shows a big number, a bar and three small values. You choose what they measure.

#### Set it up

1. Click the **LCD** tab. You see its pages.
2. Click the **BOTTOM PANEL** page. You see its settings.
3. Set **Show bottom panel** to **ON**.
4. At **Bottom panel sensor**, choose what to measure from the list.
5. Set **Bottom bar full at** to match the sensor, for example your graphics memory size. To find that size, open Task Manager, click **Performance**, then **GPU**, and read **Dedicated GPU memory**.
6. For the small values, set **Show extra readouts** to **ON**.
7. Choose a sensor for each small value you want, up to three.

#### Every setting: Bottom panel

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Show bottom panel** | **ON** shows the wide lower box with its big number, bar and three small values. **OFF** removes all of it. | ON or OFF | ON |
| **Bottom panel sensor** | What the big number and the bar measure, for example how much graphics memory is in use. **None** shows two dashes. | A sensor from the list | `GPU VRAM Usage` |
| **Bottom panel label** | The title of the wide box, in capital letters. If you type two or more words, the first one gets a color. | Any text | `GPU VRAM` |
| **Bottom bar full at** | The amount that fills the whole bar. For graphics memory, choose the memory size of your graphics card: **2 GB**, **3 GB**, **4 GB**, **6 GB**, **8 GB**, **10 GB**, **11 GB**, **12 GB**, **16 GB**, **20 GB**, **24 GB**, **32 GB** or **48 GB**. A sensor that reads in percent fills the bar correctly with any choice. If your sensor measures neither memory nor percent, choose **100 (Percent)**. Then a reading of 100 fills the bar. | 100 (Percent), 2 GB, 3 GB, 4 GB, 6 GB, 8 GB, 10 GB, 11 GB, 12 GB, 16 GB, 20 GB, 24 GB, 32 GB, 48 GB | 6 GB |

#### Every setting: Extra readouts

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Show extra readouts** | **ON** shows up to three small values under the bar. If the sensor of a value does not exist, that value is not shown. | ON or OFF | ON |
| **Extra readout 1 sensor** | What the first small value, on the left, measures. **None** hides it. | A sensor from the list | `CPU Package Power` |
| **Extra readout 1 label** | The short name in front of the first small value. You may leave it empty. | Any text | `CPU` |
| **Extra readout 2 sensor** | What the second small value measures. **None** hides it. | A sensor from the list | `Board VRM Temp` |
| **Extra readout 2 label** | The short name in front of the second small value. You may leave it empty. | Any text | `VRM` |
| **Extra readout 3 sensor** | What the third small value measures. **None** hides it. | A sensor from the list | `AIO Pump RPM` |
| **Extra readout 3 label** | The short name in front of the third small value. You may leave it empty. | Any text | `PUMP` |

### ALERTS page

Here you set when parts of the face turn orange or red. The face is what the mod shows on the cooler screen. Orange is a warning. Red is critical, which means serious. This way you see at once that something needs your attention.

#### Set it up

![The cooler face twice: orange temperature gauges at the warning level, red ones at the critical level](https://raw.githubusercontent.com/BoostdSierra/neon-windows-styler-guide/main/lcd-alerts.jpg)

For this picture the limits were set very low. Yours start much higher.

1. Click the **LCD** tab. You see its pages.
2. Click the **ALERTS** page. You see the color switches and their limits.
3. Set **Hot temperature colors** and **Bottom bar colors when high** to **ON**.
4. Change the limits if you want. If you are not sure, keep them.

#### Every setting: Gauges

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Hot temperature colors** | **ON** turns a hot gauge orange at its warning value and red at its critical value. At the critical value, its box also blinks. The name of the sensor decides which values count. A sensor with GPU (graphics card) in its name uses the GPU values, for example GPU Hot Spot. Every other sensor uses the CPU (processor) values. This is true even for a temperature that is neither CPU nor GPU. The same rules also count for small temperature values without VRM in their name. These values only color the cooler screen. The heat limits on the **RGB FX** tab are separate and are for the PC lights. | ON or OFF | ON |
| **CPU warning at °C** | The temperature where the orange warning starts. It counts for the CPU and every sensor without GPU in its name. A lower number warns sooner. | 40 to 110, step 5 | 75 |
| **CPU critical at °C** | The temperature where the red, blinking alarm starts for those same sensors. If you set it below the CPU warning value, the warning value is used for both. | 40 to 110, step 5 | 85 |
| **GPU warning at °C** | The temperature where the orange warning starts for a sensor with GPU in its name. It starts with your CPU warning value. | 40 to 110, step 5 | 75 |
| **GPU critical at °C** | The temperature where the red, blinking alarm starts for a sensor with GPU in its name. It starts with your CPU critical value. If you set it below the GPU warning value, the warning value is used for both. | 40 to 110, step 5 | 85 |

#### Every setting: Bottom bar

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **Bottom bar colors when high** | **ON** turns the bottom box orange and then red as the bar gets full. | ON or OFF | ON |
| **Bottom bar warning at %** | How full the bar must be for the orange warning. In percent. | 50 to 100, step 5 | 80 |
| **Bottom bar critical at %** | How full the bar must be to turn red and blink. In percent. A value below the warning value counts as the warning value. | 50 to 100, step 5 | 90 |

#### Every setting: Extra readouts

| Setting | What it does | Values | Starts as |
|---|---|---|---|
| **VRM warning at °C** | A small value with VRM in its sensor name turns orange from this temperature. VRM means the parts of the mainboard that feed the processor. | 40 to 120, step 5 | 70 |
| **VRM critical at °C** | That VRM value turns red and blinks from this temperature. A value below the warning value counts as the warning value. | 40 to 120, step 5 | 75 |
| **Pump alarm below RPM** | A small value with RPM or pump in its sensor name turns red and blinks when it reads less than this. 0 turns the alarm off. RPM means turns per minute. | 0 to 5000, step 100 | 500 |

### If it does not work

The line at the bottom of the tab says what is going on. Find your line here and do what it says.

* **THE NEON FACE IS ON.** All is well.
* **TURN ON THE NEON FACE TO USE THESE.** Go to the **PICTURES** page. Set **Neon face on the screen** to **ON**.
* **TURN ON FOLLOW THE THEME ON THE RGB TAB.** On that tab, set **Follow the theme** to **ON**.
* **SIGNALRGB IS NOT RUNNING.** Start SignalRGB, the separate program that controls the lights.
* **SIGNALRGB IS STARTING, LEAVE IT OPEN.** SignalRGB has just started. The number is the seconds left. If SignalRGB restarts, the wait begins again.
* **WAITING FOR SIGNALRGB.** The face shows in a few seconds.
* **SIGNALRGB NOT REACHED.** The mod could not talk to SignalRGB or change the screen. It tries again by itself. If the line stays, close SignalRGB completely and start it again.
* **RESTART SIGNALRGB ONCE.** SignalRGB finds a new face only when it starts. Close it completely and start it again.
* **NO COOLER SCREEN FOUND.** SignalRGB reports no screen it can use. Check that SignalRGB shows your cooler's screen. Check that the screen is turned on there.
* **PICTURE NOT FOUND.** The file you chose was moved, deleted or cannot be read. Choose a picture again.
* **CLICK ALLOW VIDEOS AND SELECT THE FOLDER: PICTURES, NEON WINDOWS STYLER.** SignalRGB refused the GIF (a moving picture) or video. Follow the steps under **Allow GIFs and videos** above.
* **FACE NOT SAVED.** The face file could not be written, or the video was too much for the memory. Choose a smaller file, or choose the file again.
* **WAITING FOR SIGNALRGB in the sensor list.** The list is still empty. Check that SignalRGB is running and open the list again.
* **The face is not on the screen, although the line says it is on.** You may have picked another face in SignalRGB since. Set **Neon face on the screen** to **OFF** and then **ON**.
* **A gauge shows two dashes.** Its sensor is **None** or does not exist. Choose another one.
* **A small value is missing.** Its sensor does not exist on your PC. Choose another one.

## 24. Things without a setting
These things happen by themselves. They have no switch of their own.

* **Theme name:** when you change the theme with a key, a tile or the color wheel, its name shows. It stays for about 1.5 seconds, near the bottom of the main screen.
* **Live changes:** all parts of the mod watch the picker. Most changes show without a restart.
* **Retry:** if a part on the HEALTH page failed to start, the mod tries it again. It does this each time you change a setting.
* **The picker remembers:** its place on the screen. While the mod keeps running, it also remembers the last tab you opened. After a visit to HEALTH, **SETTINGS** starts at **THEME**.

## 25. The setting that is only in Windhawk
One switch is not in the picker. It is **Theme hotkeys switch the color theme**. It is on at the start.

| Value | What happens |
|---|---|
| On | The theme switch keys change the theme. The picker keys open the picker. |
| Off | The theme switch keys and the picker keys stop working. You cannot open the picker. The keys of the launcher wheel, the sound switcher and the microphone still work. |

If you could turn it off in the picker, the picker would close for good.

While it is off, your other settings stay the same. You change them on the **Settings** tab in Windhawk, including **Color theme**.

### Reach the Settings tab
Windhawk is the free program that runs the mod. Use these steps to find the switch.
1. Open **Windhawk**.
2. Find **Neon Windows Styler v2** and click **Details**.
3. Click the **Settings** tab.
4. Find **Theme hotkeys switch the color theme** in the color settings at the top.
5. Change it and click **Save settings**.

## 26. All hotkeys and mouse actions

A hotkey is a key or a key combination that starts an action at once. The keys below are the ones the mod starts with. A feature must be on for its keys and mouse actions to work. **None** in the last column means you cannot change it.

To type your own keys, use **Ctrl**, **Alt**, **Shift** or **Win**. Then add a letter, a digit or a key from **F1** to **F24**. An example is `Ctrl+Alt+P`.

### Everywhere
These work in any part of Windows.

| Press | What happens | Changed on |
|---|---|---|
| **Ctrl+Win+Alt+P** | Opens the picker, or brings it to the front. | **PICKER** tab |
| **Ctrl+Alt+P** | Goes to the next starred theme. If no theme has a star, it goes to the next theme. | **PICKER** tab |
| Hold the mouse **Back** side button | Opens the launcher wheel after a short moment, or at once when you move the mouse. A short click still goes back. The wheel does not open over a fullscreen program. | **START** tab |
| Hold **Ctrl+Alt+Z** | Opens the launcher wheel. | **START** tab |
| **Ctrl+Alt+S** | Switches to the next sound device. | **POPUPS** tab |
| **Ctrl+Win+Alt+M** | Mutes and unmutes the microphone. | **POPUPS** tab |
| Volume up, volume down and mute keys | Change the volume and show the neon volume popup, a small box on the screen. | **POPUPS** tab |
| **Caps Lock**, **Num Lock**, **Scroll Lock** | Show a popup with the new state. | **POPUPS** tab |

The two theme picker hotkeys also need the switch that is only in Windhawk. See "The setting that is only in Windhawk".

### In the launcher wheel
The launcher wheel is the menu of apps. It opens with the keys and the Back button above.

| Do this | What happens | Changed on |
|---|---|---|
| Point at an app and let go | Starts the app, or brings its last window to the front. | **START** tab |
| Point at a running app, move further out to a window, let go | Brings that window to the front. **New window** starts another one. | **START** tab |
| Point at **Tools**, move further out, let go | Starts one of these: a screenshot, Calculator, Quick note, or a timer of 5, 15 or 30 minutes. While a timer runs, **Stop timer** is there. | **START** tab |
| Let go in the middle, or press **Esc** | Closes the wheel and starts nothing. | None |

### Windows
These work on program windows.

| Do this | What happens | Changed on |
|---|---|---|
| Hold **Shift** while you drag a window | Shows the snap zones, the areas where a window can snap into place. Let go of the mouse button over a zone to drop the window into it. | None |
| Hold **Shift**, press the left mouse button inside a window, move | Moves the window. You can grab it at any point inside it. | **WINDOWS** tab |
| Press **Esc** during that drag | Puts the window back where it was. | None |
| Hold **Shift** and the left button still for one second, then drag | The program gets a normal drag. For example, you can select text. | None |

If you swapped your mouse buttons in Windows, drag from anywhere uses the right button.

### Taskbar
The taskbar is the bar with your app buttons. The tray is the small icons at its end, beside the time.

| Do this | What happens | Changed on |
|---|---|---|
| Move the mouse along the icons | The icons grow near the mouse. | **DOCK** tab |
| Middle-click an app's button | Ends the program. This works only if **End task** is on in Windows (**Settings**, **System**, **For developers**). Unsaved work is lost. Steam is asked to close instead. | **TASKBAR** tab |
| Right-click an app's button | The menu has **Run as administrator**. | **TASKBAR** tab |
| Rest the mouse in the tray corner while a window covers it | Shows the hidden tray and clock. This is for **Apps beside the dock**. | **TASKBAR** tab |

### On the desktop
The now-playing card shows the song that plays now. The visualizer is the moving display of the music. A download card is the box on the screen that shows a file you download.

| Do this | What happens | Changed on |
|---|---|---|
| Drag the desktop clock | Moves it. **Drag to move** must be on, and **Back to start** must be off. | **CLOCK** tab |
| Drag the now-playing card | Moves it. **Drag to move** must be on, and **Back to start** must be off. | **MUSIC** tab |
| Click a button of the now-playing card | Goes back to the previous song, plays or pauses the music, or skips to the next song. | **MUSIC** tab |
| Drag the visualizer | Moves it. **Drag to move** must be on, and **Back to start** must be off. | **MUSIC** tab |
| Click the Recycle Bin button | Opens the Recycle Bin. | **DESKTOP** tab |
| Right-click the Recycle Bin button | Empties the bin, after Windows asks you. | **DESKTOP** tab |
| Click shut down or restart | Shuts down or restarts. With **Click twice** on, click a second time after a short pause, within 3 seconds. | **DESKTOP** tab |
| Drag a power button | Moves the buttons while **Drag to move** is on. While **Drag to move** is on, the buttons do not click. | **DESKTOP** tab |
| Click the volume popup | Shows a slider for each program that plays sound. Turn the mouse wheel over a row, or click a small speaker to mute it. | **POPUPS** tab |
| Click the minus on a download card | Shrinks the cards to a small pill-shaped button. Click the pill to show the cards again. | **POPUPS** tab |
| Click a download card | Opens Steam's download page, or your Downloads folder. A card marked **DONE** shows the file. | **POPUPS** tab |
| Click the Windows notice of a finished download | Shows the file. | **POPUPS** tab |
| Move the mouse or press a key on the idle screen | Leaves the idle screen. | **IDLE + INTRO** tab |
| Press a key or click during the boot intro | Skips it. Moving the mouse does not. | **IDLE + INTRO** tab |

### In the theme picker
These work inside the picker.

| Do this | What happens |
|---|---|
| Click a theme tile | Uses that theme. |
| Click the star on a theme tile | Makes the theme a favorite, or removes it. The **CUSTOM** tile has no star. |
| Click the X on a tile of **MY THEMES**, two times | Deletes that saved theme. |
| Turn the mouse wheel on **MY THEMES** | Turns the page. |
| Drag the top of the picker | Moves the picker. It opens in the same place next time. |
| Click the **X** in the corner | Closes the picker. |
| Press **Esc** | Goes back one page. While you type, it cancels the typing. |
| Click a number and type | Sets that number after a short pause. Press **Enter** to set it at once. |
| Type in the list of wheel apps | Searches the list. **Backspace** deletes one letter. **Esc** clears the search. |
| Type on the **SEARCH** page | Finds settings. **Enter** opens the first one. **Esc** empties the text. |
| Turn the mouse wheel in a long list or in the search results | Moves to the next or previous page. |
| Click or drag on the color wheel and the bar | Picks your own color. |

## 27. Troubleshooting

This chapter helps you when something does not work. Problems with one feature are at the end of that tab's chapter.

Start with the **HEALTH** page. It shows which parts of the mod are running. Open the picker and click **HEALTH**. The chapter about that page explains every row.

| What you see | Why | What to do |
|---|---|---|
| Nothing changed after the install. | Explorer has not loaded the mod yet. Or Windhawk could not get the Windows symbols it needs. These are files that describe the inside of Windows. Windhawk downloads them from the internet. | Connect to the internet and restart the PC. Check that the mod is on in Windhawk. |
| The picker does not open. | The switch **Theme hotkeys switch the color theme** is off. Or another program uses the keys, or the mod is off. | In Windhawk, turn the mod on. Open its **Settings** tab and turn that switch on. If it is on, type other keys in **Theme picker keys** on the same tab. |
| A hotkey does nothing, and **HEALTH** says **TAKEN BY ANOTHER APP**. | A hotkey is a set of keys you press together. Another program already uses these keys. | Type other keys. The table of hotkeys shows which tab to use. |
| **HEALTH** says **OFF** for a part. | The switch for that part is off. | Turn it on. |
| **HEALTH** says **FAILED TO START** for a part. | The part is on but did not start. | Turn it off and on again. If that does not help, restart the PC. Then read the mod's log, a list of notes about what the mod did. In Windhawk, click **Details** on the mod, then the **Advanced** tab. Set **Debug logging** to **Mod logs** and click **Show log output**. |
| The taskbar, Start or File Explorer looks wrong. | **HEALTH** cannot check these three. Another mod may change the same thing. Or a Windows update changed them. | Turn off the mods listed in the install chapter. Restart the PC while it is connected to the internet. Read the mod's log, as in the row above. |
| A new setting does not show. | Some looks change only after Explorer restarts. | Click **RESTART EXPLORER TO APPLY** if you see it. Otherwise restart the PC. |
| A setting is dim. | It looks faded. It cannot change anything right now. | Turn on the switch it depends on. To change the two color rows, set **Theme** to **Custom**. |
| The clock, popups, snap zones and hotkeys all stopped at once. | All of these run through Windhawk. | Check that Windhawk is running. Restart the PC. |
| The lights or the cooler screen do not follow. | SignalRGB is not running. Or it has not loaded the mod's files yet. | Start SignalRGB, or close it and open it once. |
| SignalRGB restarts by itself every few hours. | The install kit is the download that installs the mod. It adds a small helper program, a script. The script restarts SignalRGB every 3 hours, and when SignalRGB stops answering. | This is normal. To stop it, press the **Windows** key, type **Task Scheduler** and press **Enter**. This Windows tool runs jobs by itself. Click **Task Scheduler Library**, right-click **Neon Theme RGB sync** and click **Delete**. Then restart the PC. The script also repairs blank screens on the cooler, so that stops too. |

### Programs that run as administrator

Some programs are started as administrator, which gives them extra rights. Windows does not let the mod touch the windows of these programs. So snap zones and **Drag from anywhere** ignore these windows. The free space beside the taskbar icons (**Apps beside the dock**) ignores them too. You can still move them by the title bar, the top edge of the window, as usual.

These features do work in **Argus** (a task manager) and in Windhawk's own window.

To add another program:

1. Open **Windhawk**, find this mod and click **Details**.
2. Click the **Advanced** tab.
3. In **Custom process inclusion list**, type the file name of the program, such as `program.exe`. Put one name on each line.
4. Click **Save** under that box.
5. Close the program.
6. Start the program again.

Or start the program without administrator rights. A few programs, such as the Claude app, do not let Windhawk in. For them this is the only way.

* A program on the list also has the mod loaded inside it. If that program acts strangely, take its name off the list.
* Do not add games that have anti-cheat protection. That is a guard in a game that stops cheating.

## 28. Questions and answers

**Does it slow the PC down?**
The mod does some work all the time, such as drawing the desktop parts you turn on. A desktop part that is off is not started. If your PC feels slower, turn off what you do not use. Turn off the visualizer, glow and light effects first.

**What happens in games?**
Game mode can hide some things while you play. These are the desktop clock with its timer, power buttons, window borders, visualizer and now-playing card. See the **GAME** tab.

Fullscreen means that a game or video fills the whole screen. Download cards hide over fullscreen games and videos. The launcher wheel opens with a mouse button or a hotkey. In fullscreen, the mouse button keeps its own job, but the hotkey still opens the wheel. **Drag from anywhere** leaves a window that fills the screen alone. The mod's code is not loaded into games.

**Does it work with several monitors?**
Yes. A monitor is a screen. These parts each have a **Monitor** setting, so you can choose the screen:

* desktop clock
* idle screen
* volume popup
* visualizer
* now-playing card
* boot intro

Snap zones can be different on each of up to three screens. Download cards are on the main screen. The microphone popup and its sign are on the volume popup's screen.

**Does it send data anywhere?**
The mod talks to SignalRGB on your own PC. It also gets some things from the website GitHub. A minute after it starts, and then once a day, it asks for the newest version number. To stop this check, turn off **Look for updates** on the UPDATES page. If **Mouse pointers** or **Mod wallpaper** is on, it also downloads theme pointers or pictures that are missing. **Mouse pointers** is on at the start. The mod downloads a new version only when you click **UPDATE TO**. It sends nothing about you or your PC. Windhawk itself downloads Windows symbols from the internet.

**Does it change Windows files?**
No. It changes Windows' programs only while they run. It keeps its settings in Windhawk. To get the normal look back, turn the mod off and restart the PC. The install kit also adds a set of mouse pointers, called a cursor scheme. It is listed under **Remove** below.

**Which other programs does it change?**
It changes Windows' own parts and Windhawk's window. It also changes the task manager Argus, if you have it. And it changes any program that you add yourself (see **Programs that run as administrator**). It can also control SignalRGB, when you turn that on.

**Do I need SignalRGB or a cooler with a screen?**
No. Only the **RGB**, **RGB FX** and **LCD** tabs need them.

## 29. Back up, update and remove

### Back up and restore

A backup is a saved copy of your settings. With it you can get them back later. **BACKUP** saves the copy and **RESTORE** brings it back. Both are on the **HEALTH** page of the picker. The HEALTH chapter explains both, step by step.

### Update

An update gives you a newer version of the mod. From version 2.24.0 you can update from inside the picker. See the chapter about the UPDATES page.

If the picker shows no version number, your version is older than 2.24.0. Then you need the newer install kit once. Ask the person who shares the mod with you for it. The kit also brings new cursors, pictures and helper files for SignalRGB. The update in the picker leaves those alone.

1. Open the picker and click **HEALTH**.
2. Click **BACKUP**.
3. Run **Neon Setup** from the new kit, as in the install chapter.
4. Restart the PC.
5. If you use SignalRGB, close it and open it once.

The installer keeps your settings and your theme. It adds only the settings that are new. It also selects the kit's cursor scheme again. The backup from step 2 is for safety. If something is not as before, click **RESTORE** on the **HEALTH** page.

### Remove

This takes the mod off your PC.

1. Open Windows **Settings** > **Apps** > **Installed apps**.
2. Find **Neon Windows Styler** and click the three dots beside it.
3. Click **Uninstall**.
4. Windows asks for permission. Choose **Yes**.
5. A window with text opens. Type **Y** and press **Enter**. If you type anything other than **Y** or **Yes**, nothing is removed.
6. Wait for the line that starts with `Done.` If you see `Not everything could be removed:` instead, restart the PC and uninstall again.
7. Restart the PC.

**Neon Uninstall** in the kit folder does the same. Its icon is a red cross. If Windows says **Windows protected your PC**, click **More info**. Then click **Run anyway**. If **Neon Windows Styler** is not in the list of installed apps, run **Neon Uninstall** from the newest kit.

Do not install again before you restart the PC.

| What | What happens to it |
|---|---|
| The mod, its settings, the updater's notes and the downloaded updates | Removed |
| The neon cursors | Removed. The pointer you had before comes back. |
| The lights effect, its macros, the cooler face and the helper task | Removed. SignalRGB goes back to the effect you used before. |
| The eight sounds of the mod and the shortcuts in `Documents\Neon Windows Styler` | Removed |
| Your own pictures and videos for the cooler, your own sounds, your settings backups and your profiles | Moved to the folder **Neon Windows Styler - your files** on your desktop |
| Theme files that you shared, `*.neontheme` in **Documents** | They stay there. |
| Windhawk | Removed only if Neon Setup installed it and no other mod is in it. Otherwise it stays. |
| Your other mods, SignalRGB and your other effects | They stay as they are. SignalRGB closes until you restart. |

Windows, Windhawk and SignalRGB keep their own history, such as recently opened folders and log files. The name can still appear there. But nothing of the mod runs any more.

## 30. What's new

### 2.26.34
* **Theme from a picture:** **FROM A PICTURE** on the CUSTOM page takes the two strongest colors of a photo. The saved theme also gets the photo as its wallpaper.
* **Themes as one file:** **SHARE THIS THEME** and **OPEN THEME FILE** on the MY THEMES page. The file holds nothing personal.
* **Profiles that load by themselves:** give a profile a program on the PROFILES page. It loads when the program comes to the front, and your setup comes back when the program ends.
* **Timer on the desktop:** a timer of the launcher wheel shows its time below the clock while it runs.
* **Microphone popup:** **Ctrl+Win+Alt+M** mutes the microphone. A popup shows it, and a small red sign stays while it is muted.
* **Volume for each program:** click the volume popup, and it opens to a slider for each program.

### 2.26.33
* **Less processor load:** the cooler screen runs its lights on one slow clock, which halves the load of its process. The tray, the widgets on the desktop and the picker also look for changes less often.

### 2.26.32
* **Self-made pictures:** exhaust cannot flicker, and a turning fan is no longer taken for water.

### 2.26.31
* **BOOST:** the exhaust sits right behind the car now, without bright dashes on the floor.

### 2.26.30
* **BOOST:** a new picture. A sports car and a lowered truck stand in a garage at night. Exhaust floats up behind them, the stars twinkle, the fan turns and the lights shimmer on the floor.

### 2.26.29
* **SYNTHWAVE:** the rain on the windows runs smoothly up to the frames now. Before, dark bands moved along the edges of the glass.

### 2.26.28
* **Cooler screens:** the live view on the **LCD** tab shows the whole line with name, size and shape now, also for long names. Very flat screens fit under the picker on small monitors.

### 2.26.27
* **Cooler screens:** the neon face has its own layouts now for round, square, tall and very flat screens, with gauges and warning colors. It covers every cooler screen that SignalRGB lists, except the tiny dot displays.
* **Cooler screens:** the **LCD** tab shows the name, size and shape of the screen it found. If the shape is wrong, choose it under **Screen shape** on the **LAYOUT** page.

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
