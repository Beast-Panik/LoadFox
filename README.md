# LoadFox

Shows CPU, RAM, GPU, network and disk load, the battery and your Linux servers right in the Windows 11 taskbar, free on the desktop or as a bar at the side.
Runs on 64-bit Windows 11.

Made by [kiezfuchs.de](https://kiezfuchs.de).

> **Deutsch:** Programm und Installer gibt es auch auf Deutsch. Auf einem deutschen Windows erscheinen sie von selbst so,
> umschalten lässt sich die Sprache in den Einstellungen des Programms.

LoadFox was called "Lastanzeige" before version 0.12. The installer takes over settings, servers and passwords.

![Display in the taskbar with the windows for cores, network and memory](docs/overview.png)

Settings with the editor and the window for a server, the taskbar with colors by load:

![Settings window, window for a server and taskbar with colors by load](docs/settings.png)

The other places: free on the desktop as a row, block or column, and the four forms at the side of the screen:

![Display free on the desktop and as a bar at the side](docs/places.png)

The pictures show sample values. Only one of the windows is open at a time.

## Usage

- **Install:** get `LoadFox-Setup-<version>.exe` from the [download page](https://github.com/Beast-Panik/LoadFox/releases/latest) and run it.
  It installs to `C:\Program Files\LoadFox`, Windows asks for administrator rights once.
  To remove it, use "Installed apps" in the Windows settings. This also deletes the settings and stored passwords.
- **Mouse over CPU:** load of every core, grouped into performance, efficiency and low-power efficiency cores. Above it clock rate, temperature and
  power, below it the five programs that need the most, sorted by their average load over the last 15 minutes. The load right now is next to it.
  Click the CPU field in the settings to choose 1, 5, 15 or 60 minutes, or only the load right now. Until that much time has been measured, the
  heading tells how much it is. Programs that have ended stay in the list with a dash. Ones that run for less than 5 seconds may be missing.
- **Mouse over RAM:** history, and the five programs that use the most memory. Programs with the same name are added up, the number of them is in brackets.
  Memory is only measured while the window is open, the load for the average every 5 seconds.
- **Mouse over GPU, network or disk:** history of the last minutes (up to 15). For the network, Down is blue and Up is orange, for the disk it is reading and writing.
- **Network:** arrow down = Down (received), arrow up = Up (sent). The words can be hidden in the settings to save space.
  Behind the values you see the last 60 readings, Down in blue and Up in orange. Each row has its own scale up to its highest value
  (at least 100 KB/s). To compare the two, use the window that opens on hover.
- **Disk:** R = reading, W = writing, of all disks in the PC together. The words can be shown instead of the letters. The window also tells how busy
  the busiest disk is and how much space is free on every drive, in red if less than 10% are left. Network drives are left out.
- **Temperature:** can be added as a small field in the settings, off at first. Windows tells the temperature of one sensor in the PC, which is not
  always the processor, and never that of single cores. Fans are not shown. Not every PC tells temperature or power, then they are left out.
- **Connection speed:** enter the speed for Down and Up in Mbit/s in the settings to also see the load in percent.
  All network traffic of the PC is measured, including your home network, so more than 100% is possible.
- **Battery (laptops):** level with a graph of the last half hour and a bolt while charging. Mouse over it: history of up to 12 hours, charging or
  discharging power, remaining time, battery health and charge cycles, as far as the laptop reports them. PCs without a battery do not show the field.
  "With text and graph" can be turned off to save space, then a small battery symbol takes its place.
- **Colors by load:** can be turned on in the settings, off at first. Green below 60%, yellow from 60%, red from 85%, also for every single core.
  For the disk the time counts in which it is busy, the temperature is yellow from 75 °C and red from 90 °C. For the network this needs the connection speed. The battery works the other way round: red below 20%, yellow below 40%.
- **Position in the taskbar:** far left, left of the Start button, right next to the apps, or next to the system tray (default).
- **Free on the desktop:** instead of the taskbar, the display can stand anywhere on any monitor, as one row, as a block or as a column.
  Move it with the mouse, it snaps to the edges of the screen. It can be locked in place, and it can stay behind all windows instead of in front.
- **At the side:** or it becomes a bar at the left or right edge of a monitor. Windows keeps its space free, like that of the taskbar, so maximized
  windows end next to it. There are four forms: narrow with the fields one below the other or with large numbers colored by load, wide with a card for
  every field or as a list, which suits many servers best. The space is free again as soon as you choose another place or quit the program.
  It can also hide and only come out while the mouse is at the edge of the screen. Then it either covers the windows, or it moves the window in use
  aside and gives it its old place and size back afterwards. It stays away while a mouse button is
  pressed, at the upper right corner with the button for closing windows, and while a full-screen program is running.
- **Arrangement:** drag the fields to where you want them, or hide them. Click a field or separator to change its options.
  With the keyboard, up and down select, left and right move, and Del removes. Changes can be undone.
- **Separators:** line, dots, gap, color edge, area, symbol and text can be put between the fields, each as often as you like.
  Their space can be changed. An area can also reach behind the fields after it, up to the next separator.
- **Servers:** CPU and RAM of up to 10 Linux servers, see below.
- **Updates:** once a day the program asks GitHub for a newer version and tells you about it. It only downloads and installs after a click, and only
  if the checksum matches. The settings show it in orange on the page "About", where you can also search yourself or turn the daily search off.
  If you already have the latest version, the field turns green for a moment. Nothing about your PC is sent.
- **Language:** English or German, selectable in the settings. At first it follows Windows. English is available from version 0.5.0 on.
- **Right-click:** opens a short menu, "Settings …" leads to all options. Changes apply immediately. The icon in the system tray has the same menu, even while the display is hidden.
- **Double-click:** Task Manager.

Settings (`LoadFox.ini`), the confirmed servers (`known_hosts`) and the error log (`LoadFox.log`) are in `%APPDATA%\LoadFox`.

## Servers

Each server gets a small field: one bar for every core, green, yellow or red by its load, with the load of the whole CPU on top, and an orange column for RAM.
Mouse over it: full name, IP address, history, cores, network, disk and uptime. Click the IP address to copy it.
Gray means that there is no connection, the window then says why.

- **Suggestions:** servers from your SSH configuration and your list of known servers are offered with one click. The program reads
  `~/.ssh/config` and `~/.ssh/known_hosts` for that. Of key files it only looks at the names, it does not open them.
- **Add one yourself:** "Settings …", page "Server". Enter address and user, choose an SSH key or a password, and press "Connect".
  A name from your SSH configuration (`~/.ssh/config`) works as address too.
- **On the server** nothing is installed or changed. It needs Linux and an SSH login, no administrator rights. The program uses the SSH client
  that comes with Windows, keeps one connection open and reads what Linux offers to everyone (`/proc` and `df`) every 2, 5 or 10 seconds.
- **First connection:** the program shows the fingerprint of the server and only continues once you confirm it. If the key of a server
  changes later, the connection stops before any password is sent. Servers in your own `~/.ssh/known_hosts` count as known.
- **Passwords**, also those of key files, are kept in the Windows Credential Manager, never in the settings file or a command line. An SSH key is
  the safer choice, best with a user of its own that has few rights. One-time codes are not supported.
- **Refused login:** the program does not try again by itself, so the server does not lock you out. After other interruptions it reconnects on its own.
- **Look:** name at the side, on top or hidden, width, and numbers in the bars can be set for all servers together.
  Names that are too long for their field can run through once every 5 to 60 seconds ("Long names", off by default).
  With "Show every core" turned off, the field is narrower and has two plain bars, CPU in blue above RAM in orange.

## When the display disappears

It hides instead of covering something:

- when there is no room on the taskbar. Before that, at the chosen position, it first shrinks the space of the separators, then drops "Down" and "Up",
  then the network percentages, then the graphs, and only if that is not enough it moves to the other side of the Start button
- while a full-screen program is running, also a browser after F11, or in the taskbar while the taskbar is hidden
- with a vertical taskbar (not supported yet, the other places work there too)
- when Windows no longer reveals where the icons are, for example after a major update

## License

Freeware, all rights reserved. LoadFox is free to use.
