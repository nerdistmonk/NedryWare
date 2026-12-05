# NedryWare

A collection of shell programs for Arch Linux. Most have a terminal (fzf) interface, and several assume a Wayland desktop such as sway.

Each program is a single file. Copy the ones you want to a folder in your `$PATH` and make them executable (`chmod +x`). The tools each program needs are listed with it.

## Data integrity

**chksum** - Keeps an MD5 manifest of every file in and below the current folder, and checks the files against it later to catch bitrot. Run `chksum <manifest name>`, then choose:
- `u` (update): creates the manifest on first use. After that, it hashes new and changed files and drops deleted ones.
- `v` (verify): re-hashes every file and writes only the ones that failed to `0results.txt`.

MD5 detects accidental corruption, not deliberate tampering.

## Files and folders

- **ff** - Asks for a search term and lists matching files below the current folder, with their sizes.
- **fido** - Asks for a search term and opens it in fzf's file finder.
- **dex** - Lists a folder (or the current one) with `lsd`, one entry per line, without quotes around names. Needs `lsd`.
- **renamer** - Changes one file extension to another for every matching file in a folder, e.g. `.rom` to `.j64`. If a file with the new name already exists, it skips that file and says so. Takes an optional folder.
- **lowercaser** - Renames every file and folder below the current folder to lowercase (handy for Wine). It shows the folder in red and only continues if you press `Y`. Linux names are case-sensitive, so check the folder first. If the lowercase name is already taken, it skips that item and says so.
- **truncate_names** - Shortens file names longer than 24 characters, keeping the extension. Asks for confirmation first. If two names would shorten to the same name, the second is skipped. Takes an optional folder.
- **symfixer** - Repairs broken symlinks in a folder by pointing each one at a file of the same name next to the link. If there's no such file, the link is left unchanged and listed as not fixed.

## Disks and drives

- **tuiparted** - A full disk tool, run as root. Needs `fzf` and `parted`. It can:
  - create partition tables (GPT or MBR) and partitions, and format them as ext4, xfs, FAT32 or NTFS;
  - set labels and the ESP/boot flag, take ownership, check and repair filesystems, and delete partitions;
  - wipe disks or partitions (header wipe, zero fill, random fill or SSD discard);
  - back up and restore whole disks as images, or systems as tar archives (raw, gzip, bzip2, xz, zstd or 7z);
  - mount and unmount disk images.
- **drive-manager** - Pick a partition in fzf to mount it, or unmount it if it is already mounted. Uses `udisksctl`; works with USB drives.
- **eject** - Lists drives, asks for a device name (`sdX`) and powers it off for safe removal.

## Disc images (CHD)

**cuechd**, **gdichd**, **cdichd**, **isochd** - Convert every `.cue`, `.gdi`, `.cdi` or `.iso` file in the current folder, and up to two folders down, to compressed `.chd` images. Needs `chdman` (from MAME).

## Packages (pacman)

- **pacmaster** - Browse installed packages, largest first, with details in a side panel. Keys:
  - remove a package (`^d`), update the system (`^u`), clean the cache (`^c`);
  - list and remove orphans (`^o`) or AUR/foreign packages (`^f`);
  - switch to the repository list to install new packages (`^i`).
- **pacmanlog** - Shows the last 500 lines of the pacman log, with removals in red and installs in yellow. Use `--all` for the whole log.
- **pacmanloglite** - Shows only installs, removals and errors, newest first (500 lines, or `--all`).
- **paclogc** - Shows install and remove history with `paclog` (from `pacutils`).

## System

- **sysinfoc** - A terminal alternative to HardInfo. It shows:
  - system, CPU, memory, storage, PCI, graphics, network, audio, motherboard and USB details;
  - users, groups, environment variables, development tools, kernel modules and boots.

  It also has CPU/memory, GPU and disk benchmarks. Needs `fzf`, `inxi` and `pciutils`; `sysbench`, `hwinfo` and `vkmark` add extra detail and tests.
- **sysinfo** - Shows a full hardware summary with `inxi`.
- **sysinfob** - Shows a short hardware list with `hwinfo`.
- **eventviewer** - Browse the system journal (last 500 entries) in colour. Keys:
  - `^x` shows the newest entries first, `^e` adds explanations, `^b` shows only the current boot, `^p` only warnings and errors;
  - `Enter` copies an entry to the clipboard;
  - `^c` clears the kernel log and trims the journal to one day.
- **cpuey** - Sets the CPU frequency governor, the AMD GPU performance level, or NVIDIA persistence mode, depending on the hardware found.
- **appsall** - Lists every program in your `$PATH` with a preview of its man page, or its pacman package info if there's no man page. Press Enter to launch one.
- **ttyclocky** - Shows a large terminal clock with `tty-clock`.
- **memclear** - Drops the kernel's file caches to free memory.
- **screenres** - Pick a monitor and one of its modes to change resolution and refresh rate on Wayland. Needs `wlr-randr`.

## Audio

- **equalizer** - Edit the bands and preamp of a PipeWire parametric EQ config (`~/.config/pipewire/defaulteq.txt`). `^d` switches the EQ on or off and `^r` restarts PipeWire; audio is muted while it restarts. The EQ filter must already be set up in PipeWire.
- **resetsound** - Restarts PipeWire, pipewire-pulse and WirePlumber, and closes pavucontrol-qt.

## Video, screen and images

- **ffmpeg-tui** - A step-by-step ffmpeg menu for converting one or many video or audio files. You choose:
  - the container, video and audio codecs, and quality settings;
  - resolution, deinterlacing, sample rate, channels and subtitles.

  It has presets that make QuickTime videos playable on Mac OS 7.6. `Ctrl+C` stops the whole batch and deletes the unfinished file; files that fail are listed at the end.
- **camcord** - Screen recorder for Wayland. Records a region or the full screen as a GIF (saved and copied to the clipboard) or an MP4 with audio (saved to `~/Videos`). It can stop after a set time; otherwise run it again to stop. Needs `wf-recorder`, `slurp`, `ffmpeg`, and optionally `gifsicle`.
- **sshot** - Select a screen region and save it as `screenshot.png`. Needs `slurp` and `grim`.
- **gifwall** - Plays a video or GIF fullscreen, looped and muted, with `mpv`.
- **fontview** - Pick an installed font and see a sample of it. Needs ImageMagick and `swayimg`.
- **charmapme** - Search Unicode characters by name and copy one to the clipboard. Needs `python` and `wl-clipboard`.
- **glxgears-vulkan** - Runs a quick Vulkan graphics test with `vkmark`.

## PDFs and documents

- **macpdf** - Converts a PDF to an older PDF 1.3 that classic Mac OS can open. Writes `output.pdf`.
- **optimypdf** - Shrinks every PDF in the current folder by re-rendering its pages as JPEGs (120 DPI by default). Results go in `output/`.
- **pdf2png** - Saves each page of a PDF as a PNG.
- **pdf2bmp** - Converts a file to an 800×800 BMP with ImageMagick.
- **pdf2txt** - Extracts a PDF's text, keeping the layout, to `<file>.txt`.
- **txt2word** - Turns a `.txt` file into a Word-compatible `.rtf`, letting you choose fonts for individual lines or ranges of lines.
- **sortex** - Sorts the lines of text on the Wayland clipboard.
- **scanman** - Scan with a SANE scanner. Choose the scanner, colour mode, resolution and format (PDF, JPG or PNG); scans are saved to `~/Scans`. Needs `sane` and `fzf`, plus `img2pdf` for PDF output. *Tested only with SANE's built-in test scanner, not real hardware.*

## Network and chat

- **bashirc** - A minimal IRC client using `nc`, set up for the OFTC network. Asks for a nickname and channel.
- **catchat** - Direct computer-to-computer chat over `nc`, with simple file sending (`/send <file>`). One side runs `catchat listen [port]`, the other `catchat connect <ip> [port]`. Needs `openbsd-netcat`.
- **pyserver** - Shares a folder over HTTP on port 64999 using Python. Run `pyserver [folder]`; with no folder it shares the current one.
- **wgethttp** - Saves a web page, plus the pages it links to on the same site, for offline viewing. Run `wgethttp [depth] <address>`; depth is how many links deep to follow (default 1). Needs `wget`.

## License

GPL v2. See [LICENSE](LICENSE).
