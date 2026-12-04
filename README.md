# RecentTab

A Total Commander WFX (File System) plugin that shows what you've been
working on: recently modified and newly created files from the folders
you care about, as one virtual panel.

<img width="1638" height="812" alt="Screenshot_3009" src="https://github.com/user-attachments/assets/a8b02e0b-23c0-4f9f-9408-525633563c3b" />




## What it can do

Open `\\RecentTab\` in Total Commander and get a flat, chronological
list of every file you've actually touched recently, pulled together
from across your whole system - powered by a direct connection to
[Everything](https://www.voidtools.com) (voidtools), not a background
service or a slow manual scan. Every file in the list is the real thing
at its real location - open it, edit it, copy it, move it, delete it,
right from the list, nothing virtual or staged. Recording itself is a
simple on/off switch you control from the mouse, right in the panel,
with its own live runtime counter. The panel itself stays down to two
entries at the top - `! REC` for that switch, and `! menu` next to it
for everything else (reset, refresh, and the search below) - so the
list of actual files never has to compete with a row of buttons for
space.

At a glance:

- **Recording** - simple on/off switch, survives restarts, its own
  runtime counter
- **Search** - jump to any past time range, not just "recent"
- **Color themes** - four presets plus your own, each light/dark, or
  automatic by time of day
- **Auto-Refresh** - the panel updates itself on a schedule, no manual
  `Strg+R` needed
- **Lost files** - notices when something you were tracking
  disappears, and can search for where it went
- **Opened files** - files opened anywhere while recording (from Total
  Commander, Explorer or a program), read from Windows' own history
- **Folded groups** - many files from one action (unpacking an archive,
  copying a folder) appear as one placeholder entry
- **Extra columns** - change type, relative time, source folder,
  session number, opened
- **Brightness sliders** - fine-tune any theme's contrast without
  picking new colors
- **Bundled fonts** - JetBrains Mono and Fira Code ship with it, no
  separate install
- **Custom icons** - every panel entry's icon is swappable
- **Sort order reset** - one click undoes an accidental column-click
  sort
- **Folder tree** - `! Folder tree` in `! menu` (or Alt+Enter on
  `! menu`) shows how your watched
  folders actually branch out, dead paths marked clearly
- **Settings dialog** - `! menu` → `! Settings`: every option on tabs,
  no ini editing needed (but still possible)

This list grows as the plugin does - see Advanced configuration below
for how each of these actually works, and Settings reference /
Columns reference near the end for the exact ini keys.

Close the tab, close Total Commander entirely, restart your machine -
doesn't matter. Your recording history lives in its own file next to
the plugin, not in memory, so the next time you open `\\RecentTab\`
everything is exactly where you left it - no re-recording, nothing
lost to an accidental Alt+F4.

Where it looks is entirely up to you. Out of the box it watches the six
usual suspects (Desktop, Documents, Downloads, Pictures, Videos,
Music), correctly following OneDrive redirects if you have them. Want
something narrower or completely different instead - just your project
drive, say? Define your own folder whitelist, and optionally blacklist
specific sub-paths inside any of them (a `node_modules` folder, a
backup cache, whatever clutters your results) - or keep the six
defaults *and* add your own on top, your choice. Cloud-sync placeholder
files that haven't actually been downloaded yet (OneDrive Files On-
Demand and similar) are filtered out automatically, so they don't
clutter the list with things that were never really "used" on this
machine.

Everything else is built to stay out of your way, and to tell you what
it's doing rather than leave you guessing. A dedicated `RealPath`
column always shows a file's true location even though the list itself
spans many folders. Sorting defaults to newest-first (or oldest-first,
your call). Alt+Enter opens a themed stats window - four built-in
color palettes, sizes itself to whatever it actually needs to show -
with a live clock ticking away right in its title bar, and a plain-
English readout of exactly what's currently loaded: which theme,
which language, whether Everything is actually connected right now
and which version it's running, how many queries have gone through
this session, your full recording history, and where every file this
plugin touches actually lives on disk. Nothing to dig for, nothing
hidden behind a settings dialog you have to hunt through - open the
window and it's all just there.

Under the hood, this plugin talks to Everything directly over its own
IPC protocol - no subprocess spawned for every single query, no
command line involved at all. It's noticeably faster than the older
approach this project used to take, and the Alt+Enter window tells you
in plain terms whether that connection is actually up. The whole
interface, by the way, is available in more than one language and easy
to translate further if you want to add your own.

## Known limitations

- Opened files come from Windows' own history (the "Recent items"
  folder and the taskbar jump lists). A file opened by a program that
  Total Commander starts directly with the file name (e.g. the F4
  editor) is only listed if that program records it itself. Windows
  does not record which program opened or changed a file.
- A file changed in the last second or two, while recording is still
  actively running, can occasionally take one extra refresh to show up
  - Everything's own live index needs a brief moment to catch up.
    Pausing (or waiting a little longer) always resolves it.

---

## Settings dialog

`! menu` → `! Settings` opens a dialog with every option of
`RecentTab.ini`, sorted onto tabs: General, Folders, Columns,
Auto-Refresh, Appearance, Own colors, Lost files, Icons. Hovering over
a field shows its ini key (e.g. `[Settings] ConfirmReset`), so the
dialog and this README always point to the same thing.

- **Folders** tab: add, rename or remove watched folders, with their
  subfolders and file types to skip. "Add" opens a folder picker
  right away.
- Only what you actually changed is written. Comments and everything
  else in `RecentTab.ini` stay untouched; a commented-out line like
  `;OnlyExtensions=...` is switched on in place, right next to its
  explanation. If `RecentTab.ini` doesn't exist yet, it's created from
  `RecentTab_example.ini` first, comments included.
- Most changes apply immediately. Language and extra columns need a
  restart of Total Commander - the dialog says so when it matters.

Editing `RecentTab.ini` by hand keeps working exactly as before - the
sections below describe every option in detail.

## Advanced configuration

Everything below has a working default - this section is for anyone
who wants to customize further, not required reading to get started.

```ini
[Settings]
ConfirmReset=1       ; 0 = reset immediately without the "Really reset?" prompt
SortDescending=1     ; 0 = oldest-first instead of newest-first
AutoUnsorted=1       ; 1 = newest on top whenever RecentTab is opened (TC sort reset), 0 = keep TC's sort
Language=auto        ; auto (default) = follow Total Commander's language / or fixed: eng / deu / rus / ...
DebugLogging=1       ; 0 = stop writing RecentTab_debug.log (real per-call I/O cost while on)
IncludeDefaultFolders=0  ; 1 = add your [Watched:...] blocks to the six defaults instead of replacing them
RootButtons=          ; bring Reset;Refresh;Search;AutoRefresh;SortReset;FolderTree;Settings to the root, instead of just inside "! menu"
UseSearch=1            ; 0 = hide the search entirely, no way to reach it
ShowLiveClock=1        ; 0 = stop the Alt+Enter title bar clock from ticking
NoColors=0             ; 1 = plain system colors everywhere instead of any theme
FontBrightness=0       ; -3 to +3, fine-tune the loaded theme's text brightness
BackgroundBrightness=0 ; -3 to +3, fine-tune the loaded theme's background brightness
AutoRefresh=0          ; 1 = re-read the panel automatically instead of needing Strg+R
AutoRefreshIntervalSec=600  ; only relevant if AutoRefresh=1 - minimum enforced is 3s
;AutoRefreshMaxIdleMin=0     ; 0 = disabled; otherwise skip auto-refresh once the system's been unused this long
;QuietHoursStart=22:00       ; no auto-refresh between these two times (e.g. overnight)
;QuietHoursEnd=07:00
;AutoRefreshSkipOnBattery=0  ; 1 = skip auto-refresh while running on battery power
MonoFont=fonts\JetBrainsMono-Regular.ttf   ; the search window's field font - see "Bundled fonts" below
MonoFontName=JetBrains Mono

[Theme]
Name=basic            ; basic (default) / gruvbox / everforest / solarized / custom
Mode=dark             ; dark (default) / light
```

### Choosing which folders to watch (whitelist) and what to skip inside them (blacklist)

Add one or more `[Watched:Name]` blocks to define your own list -
once any are present, the six defaults are ignored entirely unless
`IncludeDefaultFolders=1` is set:

```ini
[Watched:Projects]
Path=D:\Projects
Exclude=Backup;node_modules

[Watched:Desktop]
Path=%USERPROFILE%\Desktop
```

`Exclude=` takes semicolon-separated sub-path fragments to skip within
that block's `Path=` - your per-folder blacklist. With
`IncludeDefaultFolders=1`, your custom blocks are added to the six
defaults instead of replacing them (redefine one of the six yourself,
e.g. with your own `Exclude=`, and your version is used instead of the
plain default - it won't appear twice).

### Filtering by file type

`OnlyExtensions=` is global (applies across all watched folders at
once):

```ini
[Settings]
;OnlyExtensions=docx;pdf;jpg
```

Accepts `exe`, `*.exe`, or `.exe` for each entry - however you
naturally type it. If set at all, it takes absolute priority - only
files matching one of those show up, overriding every
`ExcludeExtensions=` (global or per-folder) entirely while it's active.

`ExcludeExtensions=` itself lives per watched folder instead - a
single global exclude list couldn't tell two differently-purposed
folders apart:

```ini
[Watched:Projects]
Path=D:\Projects
ExcludeExtensions=exe;dll
```

### Color themes

Four built-in preset families - `basic` (default), `gruvbox`,
`everforest`, `solarized` - each available in both a dark and light
variant via `Mode=`:

```ini
[Theme]
Name=basic
Mode=dark             ; dark (default) / light
```

(Dracula and Monokai aren't offered as presets here - neither has an
official light counterpart to pair with the other three; use `custom`
below for a Dracula/Monokai-like look instead.) Or set `Name=custom`
and supply your own:

```ini
[Theme]
Name=custom
Background=#2b2a27
Foreground=#ede0ce
Heading=#d68f41
Green=#39b81f
Accent2=#00a8c6
Yellow=#ebb626
Accent4=#d63131
Muted=#7a7267
```

Any color left blank falls back to the matching basic value, so a
partial custom theme never looks broken.

Instead of a fixed `Mode=`, light/dark can also follow the clock:

```ini
[Theme]
TimeBasedMode=0        ; 1 = ignore Mode= above, decide by hour instead
LightStartHour=6
DarkStartHour=18
```

The defaults mean light from 6:00 to 17:59, dark the rest of the time.
Checked fresh every time a window opens, so it switches live - no
restart needed.

`NoColors=1` in `[Settings]` overrides every theme above entirely -
plain system colors instead, everywhere (Alt+Enter dialog, search
window, Lost-file info window, folder tree). Every role that carries meaning
through color also says so in its own text (warnings spell out
"WARNING:", for instance), so nothing becomes unreadable with colors
off - just less visually distinct at a glance.

### Language

By default RecentTab simply speaks Total Commander's language: whatever
you picked under Configuration → Options → Language (`WCMD_DEU.LNG` →
German, `WCMD_RUS.LNG` → Russian, TC's built-in English → English).
`Language=deu` (or any other section name) in `[Settings]` pins a
language regardless of TC. The language is read once per TC session -
after switching TC's language, restart TC.

Interface text comes from the `Language` folder next to the plugin -
one `.lng` file per language (`eng.lng`, `deu.lng`, ...). The file name
is free; the `[deu]`-style section header inside decides which language
it is. Files are read with the plugin's own UTF-8-safe parser rather
than Windows' `GetPrivateProfileString` (which mangles any text beyond
ASCII - umlauts as well as Cyrillic - through the system's ANSI
codepage unless the file has a UTF-16LE BOM). Ships with `eng`, `deu`,
`rus`, `ukr` and `dan`; any key left out or blank falls back to English
automatically.

`RecentTab.lng` next to the plugin holds the names of the extra
columns for Total Commander's own column dialog (read by TC, one
section per TC language, each in the code page of TC's language file).
TC stores the translated name in a custom column view, so a column
added in one language has to be added again after switching TC's
language.

Adding a language: copy `eng.lng` (e.g. to `fra.lng`), change its
section header to TC's
three-letter code (the part after `WCMD_` in TC's own language file
name), translate the values. Placeholders like `%ls`/`%d`/`%lld` must
stay the same and in the same order - a line where they differ is
shown in English instead, rather than risking a crash. Keys ending in
`_one`/`_many` (and `_few` for Russian-style languages) are singular/
plural forms.

One side effect to know about: the `! ...` panel entries are
translated too. A TC button or hotkey that points at one of them by
name (e.g. `\\RecentTab\! REC`) only matches in that language - pin
`Language=` if you rely on such a shortcut.

### Extra columns

Five optional columns, each off by default - turn on only the ones you
actually want, then add them to the panel via Total Commander's own
Shift+F1 "Configure custom columns":

```ini
[Settings]
;ShowChangeType=0
;ShowRelativeTime=0
;ShowSourceFolder=0
;ShowSession=0
;ShowOpened=0
```

![SourceFolder, RelativeTime and Session columns in the panel](screenshots/extra-columns.png)

**`ShowChangeType`** - "New": created while recording. "Changed":
existed before and modified while recording. "Opened": only opened
while recording, not changed (see `WindowsOpened` below). A file that
is written for minutes (a CD rip, a large download) counts as new.

**`ShowRelativeTime`** - a plain date takes a moment to parse at a
glance. "5 minutes ago" doesn't.

**`ShowSourceFolder`** - only useful once you've got more than one
`[Watched:...]` block. Without it, figuring out which rule caught a
given file means reading the full path yourself.

**`ShowSession`** - which recording session (pause/resume cycle) a
file came from - handy for telling "everything from this morning"
apart from "everything from just now" without doing the math on
timestamps yourself.

**`ShowOpened`** - "x" for files opened while recording: through this
panel, and - with `WindowsOpened=1` (default) - anywhere else, read
from Windows' own history (the "Recent items" folder and the taskbar
jump lists). Files that were only opened, not changed, are added to
the list with change type "Opened". Files opened through the panel are
remembered per `OpenedTracking=session` (until TC restarts, default)
or `permanent` (`RecentTab_opened.txt`).

```ini
[Settings]
;WindowsOpened=1
;OpenedTracking=session
```

### Custom icons

All twelve panel entries ship with their own matching icon as an active
default already (see `icons\` and the `[Icons]` section of
`RecentTab_example.ini`) - the same orange-ring, blue-symbol family
throughout, each shape reflecting what its entry does. Every one is a
plain override in `[Icons]`, pointing at your own `.ico`/`.exe`/`.dll`
instead if you'd rather - a relative path like `icons\age.ico`
resolves against this ini's own folder:

```ini
[Icons]
AgeIcon=icons\age.ico
```

See Settings reference → Paths for the complete list of all twelve keys.

### Search - find something in your own history, fast

The normal list shows everything recorded, but scrolling back far
enough gets old. **Search** is a quick, targeted search **within your
own recording history** - not Everything's whole index, just what
you've actually recorded, in your configured folders. No switching
windows, no detour through another app - results land right back in
`\\RecentTab\`, same as the normal list.

![The search window](screenshots/search-window.png)

Find it under `! menu` → `! Search`. A small window opens with
two fields, **FROM** and **TO** - the input is more forgiving than it
looks:

- A **colon** makes your input a time: `17:00`
- A **period, dash, or slash** makes it a date: `04.08.2026` (day
  first - the 4th of August, not April)
- Both together (space-separated) give an exact point in time:
  `04.08.2026 17:00`
- No date given? Assumed to be **today**.
- No time given? FROM defaults to the start of the day, TO to the end
  of it - a date-only TO covers the whole day.
- Leave TO empty for "**until now**".

`! Back to recent files` takes you back to the normal view.
`UseSearch=0` in `[Settings]` hides the search entirely, if you'd
rather not have it available at all.

### The Alt+Enter dialog

Opens a themed, read-only stats window from `! REC`, `! menu`, or any
of the entries inside it: recording status with a live-ticking clock
in the title bar (`ShowLiveClock=0` to turn that off), which theme and
language are currently loaded, your full recording history, lifetime
usage (survives Reset), whether Everything's IPC connection is
currently up and which version it's running, watched folders (flagged
if one doesn't actually exist on disk), any `[Icons]` override that
points at a file that couldn't actually be loaded, and config/state
file paths. Sizes itself to its actual content rather than a fixed
size - grows for long paths, scrolls for long lists.

### Auto-Refresh - the panel updates itself, if you want it to

Off by default. Turn it on and the panel re-reads itself on a timer,
without needing `Strg+R`:

```ini
[Settings]
AutoRefresh=0
AutoRefreshIntervalSec=600
```

Also toggleable at runtime from `! menu` → `! Auto-Refresh: ...` -
pressing Enter on it cycles Off → 1 → 5 → 10 → 30 minutes → Off, no
ini edit or restart needed. That menu toggle only affects the current
session; the ini value is just what it starts at when TC loads the
plugin.

A few things it deliberately checks before firing, so it doesn't do
anything surprising in the background:

- Only fires while the active panel is actually showing RecentTab -
  never re-reads a panel you're not looking at
- `AutoRefreshMaxIdleMin=` - skips it once the system's been unused
  this long (mouse/keyboard idle, not just TC idle)
- `QuietHoursStart=`/`QuietHoursEnd=` - a time window with no
  auto-refresh at all, e.g. overnight
- `AutoRefreshSkipOnBattery=1` - skips it while running on battery

The Alt+Enter dialog shows what actually happened on the last tick -
not just "it ran," but whether the data query itself succeeded, found
changes, found nothing new, or failed outright. The short version: a plain tick counter would show that something was *attempted*, not whether it actually worked - so it deliberately doesn't use one.

### Brightness sliders - nudge a theme without picking new colors

```ini
[Settings]
FontBrightness=0        ; -3 to +3
BackgroundBrightness=0  ; -3 to +3
```

Seven fixed steps each, not a free number - `FontBrightness` shifts
every text color, `BackgroundBrightness` shifts only the background
(a narrower range, since it's the largest surface and more sensitive
to contrast loss). If a particular combination of the two would leave
too little contrast between text and background, both are silently
ignored and a warning appears in the Alt+Enter dialog instead of a
barely-readable result. Fixed, pre-checked steps beat a free number here for the same reason the theme presets themselves are curated rather than arbitrary.

### Bundled fonts

The search window's FROM/TO fields use a monospace font, loaded
privately for this process only - no system-wide install, no admin
rights needed, looks the same regardless of what's installed on the
machine it runs on. Two fonts ship in the `fonts\` folder (both SIL
Open Font License, free to redistribute): JetBrains Mono (the
default) and Fira Code.

```ini
[Settings]
MonoFont=fonts\JetBrainsMono-Regular.ttf
MonoFontName=JetBrains Mono
;MonoFont=fonts\FiraCode-Regular.ttf
;MonoFontName=Fira Code
```

Any other compatible monospace `.ttf` works too - both lines need to
match the file you're pointing at: `MonoFont=` is the file path,
`MonoFontName=` is the font's own internal family name, which isn't
always the same as the file name. A wrong `MonoFontName=` doesn't
error or crash - Windows just silently substitutes another font, and
you only notice from the look. To find the right name for a font
file you're not sure about: right-click it in Explorer → Preview (or
just double-click it) - the preview window's title shows the real
family name.

To use Cascadia Code instead (already installed with Windows, nothing
to download): leave `MonoFont=` blank and set
`MonoFontName=Cascadia Code`.

### Lost files - what disappeared, and when

Off by default. Turn it on and RecentTab starts noticing when
something it was tracking disappears - deleted, moved outside a
watched folder, or renamed all look identical from here, so this never
claims to know which happened, just that something did:

```ini
[Settings]
TrackLostFiles=0
LostFilesTracking=session
```

Shows up as `! Lost` inside `! menu`, with the count visible in TC's
own Size column. Each entry remembers whatever was last known about it

- name, size, dates, which watched folder, which recording session -
  and opening one shows a small info window with all of it, plus a
  "Search again" button that asks Everything for the exact filename
  system-wide, no folder restriction, in case it just moved rather than
  vanished. This is deliberately not a live/instant detector - it only
  knows something's missing between one refresh and the next, never the
  exact moment. Cleared together with the recording history on Reset,
  not separately. See `notes/lost-files/` for the fuller reasoning,
  including why a couple of more ambitious approaches (a live background
  watcher, reading the Recycle Bin) were considered and set aside.

### Folded groups - many files from one action

Many files created one after another in the same subfolder of a
watched folder - unpacking an archive, copying or downloading a
folder - are shown as one placeholder entry at their place in time,
e.g. `5f7b5f1e01b83767 (1285)`:

- **Enter** opens the files in a list of their own, all columns
  included. Backspace returns.
- **F3** shows a summary: number of files, folder, period.
- **`! menu` → `! Hidden`** lists every folded group as a folder.
- Files lying directly in a watched folder (single downloads) are never
  folded.
- `! Lost` folds a deleted group the same way.

```ini
[Settings]
;GroupBursts=1
;BurstMinFiles=50
```

`BurstMinFiles` takes 20 to 50. A group: at least that many files below
the same first-level subfolder of a watched folder, each one at most
two minutes after the previous one. A placeholder cannot be deleted or
renamed through the panel; F5 on it copies the summary text.

### Folder tree - see how your watched folders actually branch out

`! menu` → `! Folder tree` (or Alt+Enter on `! menu` itself) opens a
small standalone window (same visual
style as the search window - thin borders, its own theme, detached
from TC's own look) showing every watched folder as a tree - together
with the folders the recorded files actually sit in, since those are
usually several levels deeper than the watched folder itself.

Folders that share a parent get grouped under it automatically, even
if that parent isn't itself a watched folder - just a visual grouping,
nothing extra tracked. A run of folders that each have exactly one
child - no real branching along the way - collapses onto a single
line rather than five or six indented levels that would carry no
extra information; if files still exist directly in one of those
in-between folders, that count stays visible right next to its name,
not hidden by the collapsing.

A watched folder whose path doesn't exist on disk anymore gets a
distinct, deliberately eye-catching icon (a road barrier, not the same
ghost used for individual lost files elsewhere - a whole missing
configured folder is a different situation from one file disappearing).

The window caps at roughly a standard Lister window's height (TC gives
plugins no way to ask its actual size, so this is an approximation,
not a real measurement) - anything taller scrolls with the mouse
wheel. See `notes/folder-tree/` for the fuller reasoning, including why
GDI+ specifically was needed for this one.

## Settings reference

Every setting that exists, in one place - grouped the same way as
`RecentTab_example.ini` itself (function switches, colors, paths), so
this list and that file always match. The narrative sections above
explain the *why*; this is the *what*, kept intentionally terse. New
settings get one line added here, nothing else rewritten.

**Function switches**

| Setting                                                                                                  | What it does                                                                                                                     |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `ConfirmReset`                                                                                           | Ask "really reset?" before clearing history                                                                                      |
| `SortDescending`                                                                                         | Newest-first (1) or oldest-first (0)                                                                                             |
| `AutoUnsorted`                                                                                           | On opening, reset TC's sort so the plugin's order shows: newest on top, menu in fixed order (1, default) - or keep TC's sort (0) |
| `DebugLogging`                                                                                           | Write `RecentTab_debug.log` - off before sharing a build                                                                         |
| `Language`                                                                                               | `auto` (default) follows TC's language; or a fixed language code from a file in `Language`                                       |
| `IncludeDefaultFolders`                                                                                  | Add your own `[Watched:...]` blocks to the six defaults instead of replacing them                                                |
| `RootButtons`                                                                                            | Which utility entries sit at the root instead of inside `! menu`                                                                 |
| `UseSearch`                                                                                              | 0 hides `! Search` entirely                                                                                                      |
| `ShowLiveClock`                                                                                          | Ticking clock in the Alt+Enter title bar                                                                                         |
| `OnlyExtensions`                                                                                         | Global allowlist of extensions - overrides every exclude while set                                                               |
| `GroupBursts` / `BurstMinFiles`                                                                          | Fold many files from one action into a placeholder (20-50 files) - see Folded groups                                             |
| `ShowChangeType` / `ShowRelativeTime` / `ShowSourceFolder` / `ShowSession` / `ShowOpened`                | The five extra columns - see Columns reference below                                                                             |
| `WindowsOpened`                                                                                          | Files opened outside the panel, from Windows' own history                                                                        |
| `OpenedTracking`                                                                                         | `session` or `permanent` memory for files opened through the panel                                                               |
| `NoColors`                                                                                               | Plain system colors everywhere, no theme                                                                                         |
| `AutoRefresh`                                                                                            | Panel re-reads itself automatically                                                                                              |
| `AutoRefreshIntervalSec`                                                                                 | How often - minimum enforced 3s                                                                                                  |
| `AutoRefreshMaxIdleMin`                                                                                  | Skip auto-refresh once the system's been idle this long                                                                          |
| `QuietHoursStart` / `QuietHoursEnd`                                                                      | No auto-refresh between these two times (e.g. overnight)                                                                         |
| `AutoRefreshSkipOnBattery`                                                                               | Skip auto-refresh while running on battery power                                                                                 |
| `FontBrightness` / `BackgroundBrightness`                                                                | Fine-tune the loaded theme, -3 to +3                                                                                             |
| `MonoFont` / `MonoFontName`                                                                              | Which bundled (or your own) font the search window uses                                                                          |
| `TrackLostFiles`                                                                                         | Notice when a tracked file disappears                                                                                            |
| `LostFilesTracking`                                                                                      | `session` or `permanent` memory for the Lost list                                                                                |
| `LostSearchStrict`                                                                                       | Require exact size+date match for "Search again" to confirm a find                                                               |

**Colors** (`[Theme]`)

| Setting                                                                                        | What it does                                                |
| ---------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| `Name`                                                                                         | `basic` / `gruvbox` / `everforest` / `solarized` / `custom` |
| `Mode`                                                                                         | `dark` or `light`                                           |
| `TimeBasedMode`                                                                                | Switch Mode automatically by the clock instead              |
| `LightStartHour` / `DarkStartHour`                                                             | The switch times, if TimeBasedMode=1                        |
| `Background` / `Foreground` / `Heading` / `Green` / `Accent2` / `Yellow` / `Accent4` / `Muted` | The eight color roles, only used when `Name=custom`         |

**Paths** (machine-specific - not meant to be shared/copied as-is)

| Setting                                                                                                                                                                                                | What it does                           |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------- |
| `Path` (inside `[Watched:Name]`)                                                                                                                                                                       | The folder itself                      |
| `Exclude`                                                                                                                                                                                              | Sub-paths to skip inside that folder   |
| `ExcludeExtensions`                                                                                                                                                                                    | Extensions to skip inside that folder  |
| `RecIcon` / `ResetIcon` / `RefreshIcon` / `MenuIcon` / `AgeIcon` / `BackIcon` / `AutoRefreshIcon` / `SortResetIcon` / `FolderTreeIcon` / `SettingsIcon` / `LostIcon` / `FallbackIcon` / `DeadPathIcon` / `HiddenIcon` | Per-entry icon overrides, all optional |

## Columns reference

All five live in `RecentTab.ini`, off by default, added to the panel
afterward via TC's own Shift+F1 "Configure custom columns".

| Column         | Setting              | Also works inside `! Lost`                                                             |
| -------------- | -------------------- | -------------------------------------------------------------------------------------- |
| Changed / New / Opened | `ShowChangeType=1`   | Yes                                                                            |
| Relative time  | `ShowRelativeTime=1` | Yes                                                                                    |
| Source folder  | `ShowSourceFolder=1` | Yes                                                                                    |
| Session number | `ShowSession=1`      | Yes                                                                                    |
| Opened         | `ShowOpened=1`       | Yes                                                                                    |

## Requirements

- Windows 7 or newer, 32-bit or 64-bit Total Commander
- [Everything](https://www.voidtools.com) installed and running - this
  plugin connects to it directly over its own IPC protocol, no
  additional download or setup needed beyond having Everything itself
  running in the background

## Files in this package

- `RecentTab.wfx` / `RecentTab.wfx64` - the plugin (TC picks the right
  one automatically if both are present)
- `RecentTab_example.ini` - a reference copy of every available
  setting, shipped under this name (not `RecentTab.ini`) on purpose:
  extracting an update never overwrites your own configuration this
  way. Copy it, rename the copy to `RecentTab.ini`, and edit that copy -
  the plugin looks for that exact filename, and works fine with sensible
  defaults even before that file exists at all. After an update,
  compare this file against your own `RecentTab.ini` for anything new.
- `Language\*.lng` - interface text, one file per language; the folder
  **must stay next to the plugin file**, since it's looked up relative
  to the plugin's own location, not TC's config folder
- `RecentTab.lng` - names of the extra columns for Total Commander's
  column dialog (read by TC itself)
- `icons\hidden.ico` - icon of `! Hidden` and of placeholder entries
- `icons\age.ico`, `icons\menu.ico` - the default icons for `! Search` and
  `! menu`, referenced via `[Icons]` - swap them for your own anytime,
  see Custom icons above
- `RecentTab_state.json` - created automatically on first use, not
  part of this package; remembers your recording history
- `RecentTab_opened.txt` - created automatically only if
  `ShowOpened=1` and `OpenedTracking=permanent`; remembers which files
  you've opened through the panel

## Installation

Double-click `RecentTab.zip` inside Total Commander - it recognizes
the installer inside and offers to install automatically, one click.
(Needs Configuration → Options → Packer → "Treat archives like
directories" enabled, which is the default. If the zip was already
opened to view its contents in the same panel, open/close a different
archive once first, then double-click again.)

Alternatively: extract it, or use the `release` folder from a source
build, and double-click `pluginst.inf` - or add the .wfx manually via
Configuration → Options → Plugins → File system plugins (WFX).

First time only: copy `RecentTab_example.ini`, rename the copy to
`RecentTab.ini`, in the same folder. Everything works with plain
defaults even without that step - it just means there's nothing yet to
edit if you want to change something.

## Building from source

MinGW-w64 required (`build_debug.bat` expects `C:\mingw64`, with an
optional `mingw32` subfolder for a 32-bit build alongside the 64-bit
one). After a successful build, a `release` folder and a ready-to-ship
`RecentTab.zip` are assembled automatically next to the script. See
`TESTING.md` for what to check afterward.

## License

MIT - matching this author's other Total Commander plugins
([XYTags](https://github.com/Native2904), [DescriptEdit](https://github.com/Native2904)).

Author: Björn ([Native2904](https://github.com/Native2904))
