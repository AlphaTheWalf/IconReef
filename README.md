# GameShelf

Sorts the Windows desktop into zones. Draw a zone on a grid over your screen, choose what it shows, and GameShelf finds your
apps and Steam games, makes the shortcuts and lines them up.

The icons are normal Windows shortcuts in normal Windows positions, so they stay when GameShelf is closed. It has to run to
keep the zones up to date and to put icons back when Windows moves them.

By AlphaTheWalf.

## Installing

Download [GameShelf-Setup.exe](https://github.com/AlphaTheWalf/GameShelf/releases/latest/download/GameShelf-Setup.exe) and run it. It needs Windows 11 (x64), and no administrator rights. It isn't signed, so Windows may say it doesn't
know the publisher: choose **More info**, then **Run anyway**.

[GameShelf-Setup-small.exe](https://github.com/AlphaTheWalf/GameShelf/releases/latest/download/GameShelf-Setup-small.exe) is the same without Microsoft's .NET 10 Desktop Runtime, and links to it if it's missing.

To uninstall, use **Settings** > **Apps** > **Installed apps** in Windows. It asks whether to put your desktop back as it was.

### Updates

GameShelf tells you when there's a new version. Choose **Update** in the tray menu or in the bar, and it installs and restarts.
Your zones stay as they are.

## Making zones

Start GameShelf, or double-click its tray icon. The desktop doesn't change until you choose **Apply**.

- **Sort all apps** makes a zone for each category. If they don't all fit, make your desktop icons smaller: hold Ctrl and scroll on
  the desktop. The same zones then hold more.
- **Sort** lists your apps by category and your Steam collections. Tick what should have a zone.
- Or drag across empty squares to draw a zone. Drawn around icons, it starts with those.
- Drag a zone by its name or the space between its icons, also to another monitor. Drag an edge to resize it.
- Click a zone's name for its options: what it shows, the order, and so on.
- Zones can overlap while you work. **Separate zones** moves them apart.

| A zone can show | |
| --- | --- |
| Apps | Games, game launchers, game tools, chat, internet, office, media, development, devices, utilities, Windows tools |
| Steam | Any collection, recently played, or the whole library |
| Desktop | Everything on the desktop, or only what no other zone shows |
| Only what I add | What you drag in or add yourself |

### Order

By name, hours, last used, or custom. Icons go down each column, like Windows does it; **Fill left to right** goes along the rows.
Drag an icon inside its zone and the order becomes custom.

### Other options

- **Repeat icons from other zones**: an icon is normally in one zone only. This makes a second shortcut for it here.
- **Freeze**: nothing gets added, removed or moved.
- **Merge with**: makes one zone of two.

## Single icons

- Drag an icon to another square, zone or monitor.
- Click an empty square to add a shortcut to an app, a Steam game or something on the desktop.
- Right-click an icon to:
  - **Lock to this square**: it goes back if something moves it, and zones go around it.
  - **Category**: change what kind of app it is.
  - **Move to** or **Show in** a zone, or **Keep out of zones**.
  - **Remove shortcut**. Your own shortcuts go to the Recycle Bin. GameShelf never removes files or folders.

You can also move, delete and add icons on the desktop itself while GameShelf runs, and the zones follow.

## Settings

Under **Settings** in the bar, or in the tray menu:

- **Wrap around icons**: zones go around loose icons, such as the Recycle Bin. Otherwise they push them aside.
- **Start with Windows**: recommended. Windows sometimes rearranges the desktop when you sign in, and GameShelf then puts it back.
  This can take a minute or two.
- **Check for updates automatically**: asks GitHub twice a day whether there's a new version. That's the only time GameShelf goes
  online.
- **Restore original desktop**: removes the zones and the shortcuts GameShelf made, and puts your icons back where they were.

## Good to know

- Zones are only visible while editing.
- Zones don't work together with "Auto arrange icons", so **Apply** turns that off.
- Each combination of monitors, resolutions and scales has its own arrangement. Zones on a monitor you unplug move to the main
  screen, and go back when you plug it in again.
- Apps are sorted by what Steam, Epic, the Microsoft Store and Windows say about them, their name, and their folder. What it
  can't place goes in **Other apps**.
- Hours outside Steam come from Windows and can be incomplete.
- Dynamic Steam collections that filter by friends, language, subscription or private games are shown without that filter.
- GameShelf only reads Steam's files. It needs no login and sends no data about you or your PC.
- Settings and `errors.log` are in `%USERPROFILE%\.gameshelf`.
