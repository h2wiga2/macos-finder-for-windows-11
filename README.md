# macOS Finder for Windows 11

**Author:** Hamed Abdollahi 🇮🇷❤️ (`h2wiga`)

![macOS Finder for Windows 11 preview](./preview.png)

Turns File Explorer into a macOS Tahoe-style Finder window, all in one mod.
Explorer's own file list, navigation and keyboard shortcuts keep working
underneath; the mod draws Finder's window around them.

## Turn these off first

This mod draws Finder over Explorer's own window, so anything else that
changes how Explorer's window, toolbar or file list looks will fight with
it. Turn off (or exclude Explorer in) these before enabling this one:

* Other Windhawk mods that restyle Explorer: **Windows 11 File Explorer
  Styler, Windows 7 Command Bar mods.** (any of its Explorer rules, the Finder ones included),
  **Translucent Windows** and other mods that change Explorer's frame,
  backdrop, toolbar, address bar or file list.
* **ExplorerPatcher**: its File Explorer options (the Windows 10 ribbon or
  command bar, and the classic title bar). Its taskbar and Start options are
  fine.
* **StartAllBack**: its Explorer enhancements (its own command bar, details
  pane and look). Its taskbar and Start menu are fine.
* Other programs that reskin Explorer windows, like OldNewExplorer,
  WindowBlinds, Mica For Everyone or ExplorerBlurMica (or exclude
  explorer.exe in them).

## Window

* **Traffic lights**: red, yellow and green buttons replace minimize,
  maximize and close, with their symbols fading in on hover.
* **Materials**: Liquid Glass (a clear frosted window with flat glass lenses
  for the sidebar and buttons, like Tahoe), **Liquid Glass Tahoe Beta** (the
  same, with what's near the glass bending into its edges like real glass,
  live; it's drawn by the CPU, so older PCs may feel it), Blur, Acrylic,
  Mica or Solid. The file list can be glass too. Chosen in System Settings
  › Appearance, with light or dark, the glass's tint, Finder's folder icons
  and animations.
* The glass stays readable on any wallpaper: the sidebar, toolbar and
  buttons darken (or, in light mode, frost) only where what's behind them
  is too bright.
* **Light and dark**: follows Windows, or forced light or dark for the whole
  window, Explorer's file list included.
* **Font**: pick any installed font from the toolbar's **"…" › Font** menu
  (or right-click empty space › Font). Apple's SF fonts are listed first,
  greyed out as "(not installed)" when they're missing; Automatic uses SF
  Pro when it's installed, otherwise Segoe UI Variable. The font is used
  everywhere, file and folder names in the list included, and drawn with
  smooth macOS-style antialiasing. **Medium Weight** in the same menu gives
  fuller text, closer to a Mac's.

## Sidebar

* Your **Quick Access pins** from Explorer join Favorites (pin or unpin a
  folder in Explorer and the sidebar follows). Turn them off with
  right-click › Sidebar Items › Quick Access Folders.
* A floating, rounded sidebar with **Recents**, **Favorites**, **Locations**
  and **Tags**, drawn in the style of Apple's SF Symbols. The current folder
  sits in a highlight that glides from folder to folder.
* **Recents** lists what you opened lately, newest first, as the files
  themselves (their own icon, kind and size).
* A macOS overlay scroll bar when the sidebar is longer than the window:
  it shows while you scroll or point at the sidebar, widens under the
  pointer, and can be dragged or clicked to jump.
* Drag its edge to resize it. In a narrow window it squeezes, then slides
  away, as Finder's does.
* Right-click an item: Open in New Tab, Show in Enclosing Folder, Eject,
  Remove from Sidebar, Get Info, Manage Storage, Rename, Pin to Start, and
  **Sidebar Items** to choose what's shown.
* Right-click a section heading for a **Show in Sidebar** checklist, which
  is also how removed items come back, and **Sidebar Settings…**.
* Right-click a tag to rename it in place or give it another color.
* Drop files on a tag to tag them.

## Toolbar

* Back and forward, the folder's title, the **view switcher** (Icons, List,
  Columns, Gallery), **Group**, **Share**, **Tags**, **"…"** (actions) and
  the details panel button, and search.
* As the window narrows it collapses like Finder's: search turns into a
  button, the view switcher compacts, then buttons fold into a » menu one by
  one. Each button can be turned off in the settings.
* **Tabs**: with two or more tabs, Finder's tab bar appears under the
  toolbar in the window's material. Click to switch, ✕ to close. Ctrl+T,
  Ctrl+W and Ctrl+Tab work as usual.

## Search

* Live search as you type, with Finder's scope bar: This PC, the current
  folder, or Network.
* **Go to a path**: type `C:\Users`, `D:`, `~/Downloads`, `%APPDATA%`,
  `\\server\share` or `shell:startup` and press Enter. A file opens its
  folder with the file selected.
* Esc closes search and returns to the folder.

### Search keywords

Finder's keywords, translated to Windows Search:

| Keyword | Finds | Example |
|---|---|---|
| `tag:` | Files with a tag, by its name or color. Words after it search within that tag's files (by name). | `tag:Work`, `tag:red`, `tag:red invoice` |
| `kind:` | A type of item (see below). | `kind:pdf` |
| `name:` or `title:` | Words in the file name. | `title:Invoice` |
| `author:`, `with:` or `by:` | Documents by an author. | `author:John` |
| `from:` | Email and items from someone. | `from:Sam` |
| `to:` | Email and items sent to someone. | `to:Amy` |
| `contains:` | Text inside files (for indexed locations). | `contains:"quarterly report"` |

Kinds for `kind:`: `images` (or `image`, `pictures`, `photos`), `music`
(`audio`, `songs`), `movie` (`movies`, `video`), `application` (`app`,
`apps`), `folder`, `email` (`mail`, `messages`), `document`, `contact`,
`pdf`, `text`, `presentation`, `spreadsheet`, `archive` and `font`.

Windows' own keywords work as typed too:

| Keyword | Example |
|---|---|
| `date:` / `datemodified:` / `datecreated:` | `date:today`, `date:yesterday`, `date:this week`, `date:last month`, `datemodified:1/1/2025..3/31/2025` |
| `size:` | `size:empty`, `size:small`, `size:large`, `size:huge`, `size:>100MB` |
| `ext:` | `ext:.png`, `ext:(.jpg OR .heic)` |
| `type:` | `type:.docx` |

Combining:

* Spaces mean AND: `kind:pdf budget` is PDFs with "budget".
* `OR` matches either: `kind:images OR kind:movie`.
* `NOT` or a leading `-` leaves matches out: `kind:pdf -title:old`.
* Quotes keep words together: `name:"tax return"`.
* `*` is a wildcard: `name:IMG_*`.

## File list

* **List view**: alternating row stripes, Finder's blue rounded selection
  with white text, Finder's column headers and dates ("Today at 5:34 PM").
* **Icon view**: a selected icon gets a soft grey backdrop and its name a
  blue pill; tag dots sit before file names.
* **Column view**: each folder you select opens in the next column, and a
  selected file shows its preview and details at the end. Resize, scroll
  (drag the scroll bars) and use the arrow keys; Finder Settings can hide
  the preview column or stretch the columns to fill the window.
* **Gallery view**: a big preview of the selected file with a strip of
  thumbnails below it.
* Finder's blue folders (and zipped folders) in every view, in their tag's
  color; turn them off in System Settings › Appearance for Windows' own.
* macOS scroll bars: thin rounded thumbs that widen under the pointer.
* **Applications** opens as a grid of big app icons, A to Z.
* Finder's bottom bar: a **path bar** (Local Disk › Users › you, click a
  folder to go there) over the status line with the item count, selection
  and free space, and an **icon-size slider** in icon view.

## View Options

Right-click empty space › **Show View Options** (also in the "…" menu)
opens Finder's panel, which stays put while you change things:

* Icon size, text size, label position, **Show item info** ("12 items"
  under folders), **Show icon preview**.
* **Background**: default, a color, or a picture, per folder.
* **Use as Defaults** applies the folder's look to every folder.
* The color well opens Finder's **Colors** panel, with live preview while
  you drag: color wheel, sliders, palettes, image spectrum and crayons,
  plus an eyedropper, opacity and saved swatches.

## Finder Settings

**Ctrl+,** in any Finder window (also in the "…" menu, the sidebar's
right-click menu, and System Settings › Finder):

* **General**: what new Finder windows open to; which items show on the
  desktop.
* **Tags**: rename any tag or change its color, right in place (its files
  keep the tag).
* **Sidebar**: which items it shows; open windows follow right away.
* **Column view**: show the preview column; stretch the columns to fill
  the window.
* **Advanced**: show all filename extensions, show hidden files, warn
  before moving items to the Trash, and whether search starts in the
  current folder or This PC.

## Tags

Built in; no other mod needs to be enabled. Tags use the same folder of
shortcuts as buedgik's **Explorer Tags** mod (thanks to buedgik for the
idea), so tags made with either one show up in both.

* The toolbar's Tags popover: the item's tags as chips (click one to take
  it off), type to find or create a tag, and **Create new tag** with a color
  row.
* Tag dots in the right-click menu, on file names, and in the sidebar's
  Tags section (newest custom tags first), plus **All Tags**.
* **Ctrl+1 to Ctrl+7** put the first seven tags on the selection (again to
  take one off), **Ctrl+0** removes all of its tags.

## Menus

* Every menu is drawn as a macOS menu, frosted over what's behind it, with
  fades.
* **Files**: Open, Open With (with app icons), Open in New Tab, Open in New
  Window, Show in Enclosing Folder, Move to Trash, Get Info, Rename,
  Compress, Duplicate, Make Alias, Quick Look, Copy, Share, tag dots and
  Tags…; all of Windows' own menu is under **Quick Actions**. The same in
  every view, Column view included.
* **Empty space**: New Folder, Get Info, View, Use Groups, Sort By, Show
  View Options, Font, Paste, and Windows' own menu under Quick Actions (with
  Show More Options for the full one).
* Tag folders get their own shorter menus.
* Optionally, the classic full right-click menu everywhere in Explorer (hold
  Ctrl for the Windows 11 one).

## System Settings

Control Panel opens as macOS's **System Settings**: a translucent sidebar
with search, your account and every pane with its colored icon, and the
pane's settings in grouped cards. It's also in the Finder sidebar (under
Locations) and can be turned off in the mod's settings.

Working right in the window:

* **Appearance**: Light or Dark, the accent color (or Multicolor),
  transparency effects, accent color on title bars and on Start and the Dock.
* **Displays**: resolution and refresh rate (kept only if you confirm within
  15 seconds), scale, every connected display, and a brightness slider for
  monitors that support DDC/CI.
* **Notifications**: allow notifications, sounds and Lock Screen
  notifications, every app that has sent notifications (each with its own
  page: allow, Notification Center, Lock Screen previews, priority), and
  Windows' tips and suggestions.
* **Sound**: output and input volume, mute, and picking the output and
  input device.
* **Wallpaper**: the current picture, Choose Photo…, and how it fits.
* **General**: About (name, chip, memory, graphics, Windows version,
  storage, display), Software Update (checks as it opens, lists what's
  available, Update Now, Restart Now, last checked and installed, Update
  History), Storage (Storage Sense, Empty Trash, Disk Cleanup),
  Date & Time (24-hour time, seconds in the clock), Language & Region, and
  Login Items (turn each startup app on or off).
* **Mouse**: tracking, double-click and scrolling speed, pointer
  precision, the primary button.
* **Keyboard**: key repeat rate and delay, clipboard history, Sticky Keys.
* **Desktop & Dock**: hide the taskbar (Dock) automatically, its position,
  search box, button combining, Task View, clock seconds, End Task; Snap and
  window animations; the Start layout and what it shows.
* **Energy** and **Lock Screen**: power plan, display-off and sleep
  timers, screen saver start, password after the screen saver, Lock Screen
  notifications and tips, Lock Screen Now.
* **Privacy & Security**: location, camera, microphone, contacts,
  calendars and screen capture access; Analytics & Improvements and
  Advertising pages.
* **Spotlight**: web results, search history, search highlights and cloud
  content search.
* **Accessibility**: reduce motion, reduce transparency, always-visible
  scroll bars, Sticky Keys, and Zoom, Narrator, the on-screen keyboard and
  Voice Access.
* **Control Center**: macOS Tahoe's Control Center (Wi-Fi, Bluetooth, Now
  Playing with album art, Focus, Stage Manager, Screen Mirroring, Dark Mode,
  Display brightness, Sound with the output device, and more). Open it with
  Win + Alt + C (or Ctrl + Alt + C, or Win + A in place of Quick Settings);
  with MyDock, its menu bar's Control Center button opens it. Edit Controls
  adds and removes controls right in it, and System Settings has the same.
* **Network**: proxy on or off; **Game Center**: Game Mode, controller
  Game Bar and captures.

**Control Panel, built in.** Every Control Panel item is a page of System
Settings, drawn like the rest (none of Control Panel's own look):

* **Apps** (Programs and Features): every installed app with its icon and
  size; Uninstall, Modify, Show in Finder; Windows Features.
* **Network** (Network and Sharing Center, Network Connections): each
  connection with its own page (IP, router, DNS, MAC, speed; Disable/Enable,
  Renew DHCP Lease), private or public networks, network discovery and file
  sharing; **Firewall**: on/off per network, block all incoming connections.
* **Security** (Security and Maintenance): virus protection, firewall,
  Windows Update and UAC status; the User Account Control level.
  **FileVault**: BitLocker state of each drive.
* **Printers & Scanners** (Devices and Printers): print queue, default
  printer, preferences, properties, remove, add.
* **Fonts**: every family shown in its own font; Open, Show in Finder,
  Install Font….
* **File Explorer Options**: extensions, hidden and protected files, check
  boxes, recent and frequent items, and more.
* **Default Apps**, **AutoPlay**, **Credentials** (Credential Manager),
  **Users** (User Accounts), **Energy** (Power Options: plans, timers,
  power/sleep/lid buttons, fast startup), **Time Machine** (File History,
  Backup and Restore), **Transfer or Reset** (Recovery), **Windows Tools**.
* Programs of their own (Device Manager, Internet Options, Color
  Management...) open as themselves. Changes that need an administrator
  (firewall, UAC, sharing) ask Windows' permission first.
* **Wi-Fi**: turn Wi-Fi on and off, the network you're on, your Known
  Networks and the Other Networks nearby with their signal and lock; click
  one to join (a new one asks for its password), or the joined one to
  disconnect.
* **Bluetooth**: turn Bluetooth on and off, the name your PC shows, My
  Devices with their state, Forget a device, and Add Device….

Control Panel lives inside it: its pages (Network and Sharing Center,
Programs and Features, Power Options, User Accounts, Devices and Printers,
File History and more) open right in the window, and the **Control Panel**
pane lists every item with its own icon. A Control Panel window opened
any other way opens here too, at the same page. Pages slide in and out,
the sidebar's highlight glides, and switches slide, as on the Mac. Back
and Forward (Alt+Left / Alt+Right, Ctrl+[ / Ctrl+]) step through what
you've opened.

In dark mode, Control Panel's pages (which Windows draws white) are
recolored dark as they're drawn: backgrounds become macOS's dark gray, text
light, and links and highlights keep their colors.

Settings that only exist in Windows' Settings app (Wi-Fi networks,
Bluetooth pairing, notifications...) still open it, for now.

## Open and Save panels

Apps' Open and Save dialogs (Notepad, browsers, Office...) become macOS's
open panel: the floating sidebar (Favorites and Locations), Back / Forward,
the view menu, the folder pop-up (its parent folders), a search field and
Cancel / Open buttons, in the mod's look and font. Windows' own file list,
file name and file type boxes stay, so everything still works.

For this the mod loads into every app; outside Explorer it only does the
panels (turn "macOS Open and Save panels" off and it does nothing there).
A game with anti-cheat may not like any mod loading into it: add it to the
mod's exclusions in Windhawk (Advanced › Custom process exclusion list).

## Shortcuts

* **Ctrl+I** or **Ctrl+Alt+I**: Get Info for the selection (one window for
  several items) or for the folder.
* **Ctrl+0 to Ctrl+7**: tags, as above.
* **Ctrl+,**: Finder Settings.

## Works well with

For a whole-desktop macOS look, alongside this mod:

* **MyDockFinder** (Steam): the macOS Dock, menu bar and Launchpad. Turn
  off any of its options that restyle Explorer windows, so the two don't
  draw over each other.
* **LeftSider** (v1.02 or later): moves other apps' window buttons to the
  left, as on the Mac. This mod already gives Explorer its traffic lights,
  so exclude explorer.exe in LeftSider if the buttons show twice. It is old
  software, so check each app it touches.
* **Apple's SF fonts**: Finder's own typeface for the sidebar, toolbar and
  menus (see below).
* Set Windows to **dark** or **light** mode and pick **Liquid Glass** as the
  Material in System Settings › Appearance for the closest match to macOS
  Tahoe.

## Installing Apple's SF fonts

The mod uses SF Pro automatically when it's installed. Apple's fonts aren't
included: Apple licenses them for designing for its platforms, so read the
license and decide for yourself before installing them on Windows.

1. Download **SF Pro** (and **SF Compact** or **SF Mono** if you want them)
   from https://developer.apple.com/fonts.
2. Each download is a .dmg with a .pkg inside. Open the .dmg with 7-Zip,
   open the .pkg inside it, then its **Payload** file, and go to
   `Library/Fonts`.
3. Select the .otf files, right-click and choose **Install** (or **Install
   for all users**). The variable .ttf files aren't needed.
4. In Explorer, open **"…" › Font** and pick a font, or leave it on
   **Automatic**. Fonts installed while Explorer is running are picked up
   right away; if one doesn't appear, restart Explorer.

In the Font menu, SF fonts you haven't installed show as "(not installed)".

## Credits

* **buedgik**'s **Explorer Tags** mod: tags here use its folder-of-shortcuts
  format, so tags made with either mod show up in both.
* **m417z**'s **Classic context menu on Windows 11** mod: the classic
  right-click menu option works the same way (the shell's own IDs for its
  Windows 11 menu presenter).
* **m417z**'s **Windows 11 File Explorer Styler** mod: the Blur material is
  the clear "blur behind" accent that mod calls AccentBlurBehind.

macOS, Finder, Liquid Glass and SF Symbols are trademarks of Apple Inc. This
mod isn't affiliated with or endorsed by Apple, and includes none of Apple's
fonts or artwork: its icons are its own drawings in that style.

## Known limitations

* Explorer's address bar and search box are hidden. Type a path into the
  toolbar's search field instead of Ctrl+L or Alt+D.
* Explorer's icon grid ignores spacing changes, so View Options' grid
  spacing can't be adjusted.
* Windows draws window corners itself, so they stay at Windows 11's radius.
* While the mod runs, Explorer's own status bar is turned off (Finder's
  path bar and status line replace it); it's turned back on when the mod
  is disabled.
* Apple's SF fonts aren't included; install them yourself to use them.