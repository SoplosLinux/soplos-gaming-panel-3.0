# Changelog

All notable changes to Soplos Gaming Panel are documented in this file.

## [3.0.0-3] - 2026-12-09

### Fixed

- On real hardware the images of the window were drawn as black squares until
  something made them repaint. The previous revision forced the shared-memory
  rendering of WebKitGTK on every machine; it is now forced only in virtual
  machines, where it is needed, and on real hardware WebKitGTK uses its own
  renderer. Either variable set by the user is still respected.

## [3.0.0-2] - 2026-12-09

### Fixed

- In virtual machines, with WebKitGTK 2.54 the window showed only the parts
  that changed, in pieces and flickering. Turning off the DMA-BUF renderer of
  WebKitGTK, which kept the window from staying blank on virtual GPUs, is what
  triggers this in 2.54. The renderer now stays on and uses shared memory
  instead of the graphics card (`WEBKIT_DMABUF_RENDERER_FORCE_SHM`). Either
  variable set by the user is respected.

## [3.0.0-1] - 2026-11-27

### Changed

- The descriptions of the schedulers follow scx 1.1.5. scx_rburst, scx_reevdf,
  scx_rlocal and scx_rvtime have a description in the eight languages and are
  marked as experimental; scx_tickless is marked as experimental too.
  scx_rustland and scx_rlfifo, which scx removed, are gone from the list and
  from the translations.

### Fixed

- The corner of the window showed the Debian revision of a version without a
  stage ("3.0.0-1"). It now shows "3.0.0"; About still shows the whole
  version.

## [3.0.0] - 2026-11-18

First stable release.

### Added

- Settings, overlay: eight new cells (disk, fans, voltage, battery, sched_ext
  scheduler with the CPU governor, profile, time played and clock); show the
  overlay with the game (it appears when a game starts and goes away when it
  ends, without touching the switch of the user); refresh every 0.5, 1 or 2
  seconds, which the monitor follows too; and an alert temperature for the
  processor and the graphics card, from which the figure turns red.
- Settings, session and tray: start in the tray when the session starts the
  panel (`--autostart`); closing the window can quit the panel instead of
  leaving it in the tray; and a notification of the desktop when the game
  mode turns on or off, with the name of the game. The notifications and the
  overlay that comes with the game read the files the daemon leaves in /run,
  without asking the daemon.
- Settings, appearance: the theme can be fixed to light or dark or follow the
  desktop, and temperatures can be shown in degrees Fahrenheit, in the
  window and the overlay.
- Settings, data: export and import the settings to a file, restore the
  defaults, and clear the history of games (the daemon deletes it, as it
  writes it as root).
- Monitor: the battery of the laptop, leaving out the batteries of a mouse or
  a pad.
- Game mode: what each scheduler of sched_ext does, in a line under the
  choice and in a list of every scheduler with a mark for the ones made for
  games, the experimental ones and the ones only for testing. The texts come
  from the README of each scheduler in scx 1.1.4.
- Rewrite in the stack of the 3.0 programs of Soplos Linux (Tauri 2, Svelte 4,
  TypeScript, Tailwind), replacing the Python prototype.
- Window without system frame, with the Soplos palette, light and dark themes
  that follow the desktop, and the eight languages of the other programs:
  English, Español, Deutsch, Français, Italiano, Português, Română and Русский.
- Tray icon that keeps the program alive with the window closed, and the menu
  that shows or hides the panel, turns the overlay on or off and quits.
- Global shortcuts: heard by the program itself on X11; registered in the
  desktop on Wayland (GNOME custom keybinding and Xfce keyboard shortcut).
- CLI flags `--toggle`, `--show` and `--hud-toggle`, used by the shortcuts and
  by a second launch.
- `config.json` with the choices of the user, written whole at a time, and the
  page of settings that changes the shortcuts, the session and the overlay.
- Overlay over the game in two shapes: a small card in a corner and a panel of
  the height of the screen. Its cells are ticked one by one: processor use,
  temperature and watts, clocks, graphics use, temperature and VRAM, memory,
  FPS, frametime and network. A file of the version before the list keeps the
  cells it had.
- MangoHud page that offers the keys of its file as boxes and fields, grouped
  in sections that open and close, adds a key by hand, and points MangoHud at a
  log of its own so the panel can read the frames per second. Comments and
  unknown keys of the file are never touched.
- Library of the games installed for the user, read from the desktop menu and
  from the manifests of Steam without opening a client: it starts them the way
  the menu does, keeps a cover the user chooses, and gives each one its profile
  and its scheduler. The time played comes from the daemon.
- Monitor with the use of the processor, the graphics card, the memory and the
  swap, the temperatures, the fans, the voltages and the watts, the network and
  the disks, the processes with the most load, and a chart of the last minute,
  five minutes, fifteen minutes or hour.
- GameMode control and supervision: profiles, the levers of the kernel with
  their value while a game runs, an automatic profile when a game starts, one
  profile per game, and the history and the total time per game.
- sched_ext schedulers switched over D-Bus (`org.scx.Loader`), with one
  scheduler per game and the previous one given back when the game closes.
- VCache of AMD as a lever, with the value each game asks for.
- One password for a whole administrator step, through pkexec and the polkit
  action of the package; the files it touches are copied first to
  `/var/lib/soplos-gaming-panel/backup`.
- Start with the session through `~/.config/autostart`.
- Fallback installation of GameMode and MangoHud, and of the overlay tools of
  Soplos Welcome, when they are missing.
- Debian packaging: desktop entry, AppStream metadata, manual page, polkit
  policy and systemd unit of the daemon.
- Five screenshots of the pages of the program, taken with the interface in
  English, in `src-tauri/resources/screenshots/`, in the README, in the
  AppStream metadata and in the package.

### Fixed

- MangoHud: ticking an option wrote it as `key=` with an empty value, which
  MangoHud reads as 0 and turns the option off, so every option ticked in the
  panel disappeared from the overlay. Options that are only on or off are now
  written as the key alone, as MangoHud and GOverlay expect. The panel also
  reads those lines (the ones GOverlay writes) as options that are on, and a
  later copy of a key is dropped when the key is set. Options with a value
  write a default (font size 24, position top-left, toggle key Shift_R+F12)
  instead of the key alone.
- MangoHud: the configuration is always `~/.config/MangoHud/MangoHud.conf`.
  The Flatpak path the panel looked for did not exist; the Flatpaks of Steam,
  Lutris and Heroic mount that folder of the host and read the same file.
- MangoHud log: it used `output_file`, which MangoHud no longer reads. It now
  sets `output_folder`, `autostart_log`, `log_duration` and `log_interval`
  (without an interval MangoHud writes nothing while the game runs). The
  folder is one a game inside the Flatpak of Steam can write in, and the
  overlay reads the frames per second from the newest log still being
  written, leaving the summary out.
- Library: the games of Lutris are read from its database (`pga.db`, apt or
  Flatpak) instead of `lutris -l`. Lutris is a single instance application:
  with its window open the question went to that window and no game came
  back. Games hidden in Lutris are left out.
- Library: the clients of other stores (Battle.net, Epic Games Store, EA app,
  Ubisoft Connect, GOG Galaxy, Amazon Games and any launcher) are no longer
  listed as games, from Lutris or from the menu; nor are Proton, the Steam
  Linux Runtime and the Steamworks redistributables.
- Library: the games of Steam start through `steam://rungameid/`, which the
  Steam installed answers, apt or Flatpak; `steam -applaunch` failed with the
  Flatpak, which has no `steam` command on the host.
- GameMode: changing the scheduler or its mode asked for the password every
  time. The daemon of the panel does it now, as root, only for the user the
  socket is closed to; the window asks the scheduler service itself only when
  the daemon cannot.
- GameMode: the system tweaks, the sensor chips and starting or stopping the
  service asked for the password. They go through a polkit action of their
  own (`--run-tweaks`, `allow_active` yes), checked again as root and unable
  to install anything; installing packages still asks for the password.
- Copyright: the file named `soplos-theme-manager` as the upstream package and
  pointed at its repository; it now names `soplos-gaming-panel`.
- Manual page: it documents the `--daemon` and `--daemon-restore` flags of the
  systemd unit, the covers of the library, the log of MangoHud and the folder
  of the backup, and its header carries the date of the release.
- The panel took itself for a game: its entry says `Game`, and its daemon is
  the same program, so the automatic profile went on as soon as the service
  started and never went off. The panel and the clients of the stores (Steam,
  Heroic, Lutris, Bottles, itch and others) are no longer games, neither for
  the daemon nor in the library.
- The games of Steam were never found while they ran: their program is not in
  any entry of the menu. They are found by the `reaper` Steam starts each game
  under, named after their manifest, and the profile given to them in the
  library is used.
- The systemd unit could not keep its state: `/run/soplos-gaming-panel` did not
  exist at boot and `/var/lib/soplos-gaming-panel` was read only under
  `ProtectSystem=strict`, so the automatic settings and the history were never
  saved. systemd now makes both (`RuntimeDirectory=`, `StateDirectory=`).
- The GameMode page broke as soon as a game was running (`scx.available()`
  on the plain data that comes from the daemon).
- Restoring the dirty page limits wrote `vm.dirty_bytes=0`, which the kernel
  refuses, and the state stayed stuck. The ratio of each pair is saved and
  restored instead.
- A profile turned on by hand went off three seconds later with the automatic
  profile on, choosing another profile while one was on did nothing, and a
  profile turned off by hand during a game came back by itself. The daemon now
  only takes away the profile it put on for a game, switches profiles by
  restoring first, and leaves a game turned off by hand alone until it ends.
- The CPU governor and the energy preference were written only to the first
  core; each core has its own cpufreq policy, and they are written to all.
  The mode of `amd_pstate` is no longer switched while the machine runs: that
  starts every policy again and the restore could not put them back in order.
- The disk scheduler was set on the first disk found, which could be a USB
  stick, and to `none` on hard disks too. Only internal disks without moving
  parts are used, and the udev rules of the tweak trigger only the disks.
- The daemon kept answering one client at a time with no time limit, and its
  socket stayed open to every user until the service restarted. Requests have
  a time limit and a size limit, and the socket goes to the user of the panel
  as soon as there is one.
- The frames per second of MangoHud were read from a log fixed when the
  program started, read whole every second, and with the names of the columns
  expected on its first line. The log is looked up every time, only its start
  and its end are read, and the names are looked for among the first lines.
- The library left out every game and emulator of Flatpak and took the command
  of an action of an entry for the one of the game. The program of a Flatpak
  comes from its `--command=`, variables before a program are skipped, and only
  the main group of an entry is read. The library shows only the games of the
  user that opens it.
- Eleven names of levers and the group of the network showed their key, and two
  errors came in Spanish; they are now in the eight languages and in English.
- The kernels page never found BTF (`DEBUG_INFO_BTF` without its `CONFIG_`).
- The game mode could not be turned off on machines with an energy
  preference (amd-pstate, intel_pstate): the restore put the preference back
  while the governor was still at `performance`, which those drivers refuse,
  so the restore failed and the profile stayed. The preference now goes before
  the governor, so it comes back after it, and whatever a restore cannot write
  is tried again once the rest is back, which also frees a state saved by the
  older order.
- An error of the GameMode page vanished at once: the reading of the daemon,
  every two seconds, wiped it. An error of something the user did now stays
  until the next action.
- The game mode could not be turned off on any machine with transparent huge
  pages: their node lists its options with the chosen one in brackets
  (`always [madvise] never`), the daemon saved that whole line and the kernel
  refused it on the restore (Invalid argument). Only the chosen option is saved
  now (the disk scheduler is read the same way), and a state saved the old way
  is cleaned when it is restored, so a machine stuck in game mode comes out of
  it after the upgrade.
- A failed restore showed a block of JSON; it now says which levers could not
  go back and why, one a line.
- Every lever was written in two writes, the value and then the newline. Each
  write to `/sys` is a request of its own, and the node of the huge pages took
  the value and refused the newline alone (Invalid argument): the restore had
  worked, was reported as failed, and the game mode stayed on. A value and its
  newline now go in one write, as `echo` does.
- After an upgrade with the panel open, every step that asks for the password
  failed with `Error accessing /usr/bin/soplos-gaming-panel (deleted)`: the
  panel started itself again through pkexec at the path of its own process,
  which the kernel names "(deleted)" once the file is replaced. The mark is
  taken away, for pkexec, for the shortcuts written in the desktop and for
  the start with the session.

### Changed

- The overlay is a widget of the desktop, not a window. On Wayland it is a
  layer-shell surface (Plasma, and Xfce 4.22) anchored to its corner or its
  side, which no tiling takes; on GNOME, which does not speak layer-shell, the
  extension of the package (`soplos-gaming-overlay@soplos.org`) keeps it above,
  on every workspace and in its place, and Forge is told to let it float; on
  X11 it is marked as a panel, as before. New dependency: `libgtk-layer-shell0`.
- The games of Lutris, native or Flatpak, come from Lutris itself, with their
  covers, and start as Lutris starts them.
- When a game was started through GameMode, the automatic profile leaves the
  CPU governor to GameMode: both wrote it, and the one that finished last won.
- The global shortcuts are registered in Plasma on Wayland, as launchers with
  their combination in `kglobalshortcutsrc`, instead of an error.
- The footer shows the desktop and the session, as the other 3.0 programs.
- The machine is read only while the window or the overlay is shown, and the
  overlay asks the daemon for its state every five seconds instead of every
  second: it walked every entry and every process each time.
- Maintainer scripts: the service is stopped before the package is removed, so
  the levers go back to their values, restarted on an upgrade, and its state
  is removed on purge. New dependencies: `pciutils`, `x11-utils`, `xdotool`
  and `wmctrl`, which the overlay and the monitor use.
- The schedulers of sched_ext come with the panel: it depends on `scx-loader`,
  the D-Bus service it asks to start and switch them, and on `scx-scheds`, the
  schedulers. Debian packages neither; Soplos builds them (scx-deb). They only
  run on a kernel with sched_ext, the gaming kernels of Soplos.
