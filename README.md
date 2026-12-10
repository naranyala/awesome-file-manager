# Awesome File Managers

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated catalog of file managers and closely related tools, projects, and references. The focus is **Linux and Android**, with cross-platform options and useful file-management utilities included too.

> Contributions are welcome. Please read [Contributing](#contributing) before submitting a link.

## Contents

- [Linux](#linux)
  - [Graphical file managers](#graphical-file-managers)
  - [Terminal file managers](#terminal-file-managers)
  - [File search and navigation](#file-search-and-navigation)
  - [Disk usage and cleanup](#disk-usage-and-cleanup)
- [Android](#android)
  - [File managers](#file-managers)
  - [Android and Linux together](#android-and-linux-together)
- [Cross-platform file managers](#cross-platform-file-managers)
- [File operations and synchronization](#file-operations-and-synchronization)
- [Network and remote filesystems](#network-and-remote-filesystems)
- [Compression and archives](#compression-and-archives)
- [Developer resources](#developer-resources)
- [Contributing](#contributing)

## Linux

### Graphical file managers

- [Files (Nautilus)](https://apps.gnome.org/Nautilus/) - GNOME's default file manager, with tabs, search, previews, and remote locations.
- [Dolphin](https://apps.kde.org/dolphin/) - KDE's feature-rich file manager with split views, service menus, and configurable panels.
- [Thunar](https://docs.xfce.org/xfce/thunar/start) - Fast, lightweight file manager from the Xfce project.
- [Nemo](https://github.com/linuxmint/nemo) - Cinnamon's file manager, forked from Nautilus 3.4.
- [Caja](https://github.com/mate-desktop/caja) - MATE desktop's file manager, forked from Nautilus 2.6.
- [PCManFM-Qt](https://github.com/lxqt/pcmanfm-qt) - Lightweight Qt file manager used by LXQt.
- [Double Commander](https://doublecmd.sourceforge.io/) - Open-source, cross-platform, two-panel file manager with a Total Commander-inspired workflow.
- [Krusader](https://krusader.org/) - Advanced KDE twin-panel file manager with archive and remote-file support.
- [SpaceFM](https://github.com/IgnorantGuru/spacefm) - Multi-panel file manager with tabbed browsing and extensive customization.
- [GNOME Commander](https://gcmd.github.io/) - Two-pane graphical file manager for GNOME.

### Terminal file managers

- [Midnight Commander](https://midnight-commander.org/) - Classic text-mode two-panel file manager and visual shell.
- [ranger](https://github.com/ranger/ranger) - Console file manager with Vim-like controls and a preview pane.
- [lf](https://github.com/gokcehan/lf) - Lightweight terminal file manager written in Go.
- [nnn](https://github.com/jarun/nnn) - Small, fast terminal file manager with plugins and disk-usage analysis.
- [yazi](https://github.com/sxyazi/yazi) - Fast terminal file manager with asynchronous I/O and image previews.
- [vifm](https://vifm.info/) - Console file manager with Vim-like key bindings.
- [broot](https://github.com/Canop/broot) - Interactive tree navigation and file management in the terminal.
- [xplr](https://github.com/sayanarijit/xplr) - Hackable, terminal-based file explorer.
- [clifm](https://github.com/leo-arch/clifm) - Command-line file manager with a shell-like interface.

### File search and navigation

- [fd](https://github.com/sharkdp/fd) - User-friendly alternative to `find` for locating files and directories.
- [fzf](https://github.com/junegunn/fzf) - General-purpose fuzzy finder, commonly used to navigate files from the shell.
- [ripgrep](https://github.com/BurntSushi/ripgrep) - Fast recursive text search that respects common ignore files.
- [FSearch](https://github.com/cboxdoerfer/fsearch) - Fast graphical file search utility for Linux.
- [ANGRYsearch](https://github.com/DoTheEvo/ANGRYsearch) - Fast GTK file search utility.

### Disk usage and cleanup

- [Filelight](https://apps.kde.org/filelight/) - Explore disk usage with interactive charts.
- [Disk Usage Analyzer (Baobab)](https://apps.gnome.org/DiskUsageAnalyzer/) - GNOME tool for analyzing folder and disk usage.
- [ncdu](https://dev.yorhel.nl/ncdu) - Interactive disk-usage analyzer for the terminal.
- [dust](https://github.com/bootandy/dust) - Intuitive disk-usage viewer for the terminal.
- [Czkawka](https://github.com/qarmin/czkawka) - Find duplicate files, empty folders, similar images, and other redundant data.
- [rmlint](https://rmlint.readthedocs.io/) - Find duplicate and otherwise unwanted files, with configurable cleanup actions.

## Android

### File managers

- [Material Files](https://github.com/zhanghai/MaterialFiles) - Open-source file manager with Material Design, multiple tabs, and root support.
- [Amaze File Manager](https://github.com/TeamAmaze/AmazeFileManager) - Open-source file manager with tabs, theming, and cloud/network features.
- [Ghost Commander](https://github.com/ghostcommander/ghostcommander) - Open-source two-panel file manager with plugin-based access to network storage.
- [Total Commander for Android](https://www.ghisler.com/android.htm) - Two-panel file manager with plugins for additional protocols and archives.
- [MiXplorer](https://mixplorer.com/) - Feature-rich file manager with archive, network, and customization options.
- [Solid Explorer](https://www.solidexplorer.net/) - Dual-pane file manager with cloud and network storage support.
- [X-plore File Manager](https://www.lonelycatgames.com/apps/xplore) - Dual-pane file manager with broad storage, archive, and network features.
- [Files by Google](https://files.google.com/) - File browsing, sharing, and storage cleanup app for Android.
- [FX File Explorer](https://www.nextapp.com/fx/) - Android file manager with multi-window browsing and network/cloud add-ons.

### Android and Linux together

- [KDE Connect](https://kdeconnect.kde.org/) - Connect Android and Linux devices for file transfer, notifications, and remote controls.
- [LocalSend](https://localsend.org/) - Open-source, cross-platform local-network file sharing without an account.
- [Syncthing](https://syncthing.net/) - Continuous peer-to-peer folder synchronization; Android clients are available from the project and community.
- [Warpinator](https://github.com/linuxmint/warpinator) - Share files between computers on a local network; Android client: [Warpinator for Android](https://github.com/slowscript/warpinator-android).
- [SFTP](https://en.wikipedia.org/wiki/SSH_File_Transfer_Protocol) - Securely browse or transfer files between Android and Linux using an SFTP-capable app and server.

## Cross-platform file managers

- [Double Commander](https://doublecmd.sourceforge.io/) - Open-source dual-pane manager for Linux, Windows, and macOS.
- [muCommander](https://www.mucommander.com/) - Open-source, dual-pane file manager written in Java.
- [Midnight Commander](https://midnight-commander.org/) - Terminal file manager available on many Unix-like systems and other platforms.
- [FileZilla](https://filezilla-project.org/) - FTP, FTPS, and SFTP client for transferring files to and from servers.
- [rclone](https://rclone.org/) - Command-line manager for files across cloud storage providers and local filesystems.

## File operations and synchronization

- [rsync](https://rsync.samba.org/) - Efficient local and remote file synchronization and copying.
- [Syncthing](https://syncthing.net/) - Continuous, decentralized file synchronization between devices.
- [FreeFileSync](https://freefilesync.org/) - Open-source folder comparison and synchronization tool.
- [Unison](https://github.com/bcpierce00/unison) - Bidirectional file synchronization for Unix, macOS, and Windows.
- [GNU Coreutils](https://www.gnu.org/software/coreutils/) - Essential command-line tools for copying, moving, listing, and managing files.
- [GNU findutils](https://www.gnu.org/software/findutils/) - Tools for finding and acting on files, including `find` and `xargs`.
- [GNU Parallel](https://www.gnu.org/software/parallel/) - Run shell jobs in parallel, including batch file operations.
- [gio](https://manpages.debian.org/stable/libglib2.0-bin/gio.1.en.html) - Command-line interface to GIO for local and supported remote files.

## Network and remote filesystems

- [GVfs](https://wiki.gnome.org/Projects/gvfs) - GNOME virtual filesystem layer for locations such as SMB, SFTP, and WebDAV.
- [KIO](https://api.kde.org/frameworks/kio/html/) - KDE framework for local and remote file operations and protocols.
- [SSHFS](https://github.com/libfuse/sshfs) - Mount a remote directory over SSH using FUSE.
- [Samba](https://www.samba.org/) - SMB/CIFS file and print services for Linux and Unix systems.
- [NFS](https://nfs.sourceforge.net/) - Network File System for sharing directories across Unix-like systems.
- [rclone](https://rclone.org/) - Browse, copy, sync, and mount many cloud and remote storage backends.
- [WebDAV](https://www.rfc-editor.org/rfc/rfc4918) - HTTP extension for authoring and managing remote resources.
- [Android Storage Access Framework](https://developer.android.com/guide/topics/providers/document-provider) - Android APIs and user interface for selecting and accessing documents from providers.

## Compression and archives

- [7-Zip](https://www.7-zip.org/) - File archiver with a high-compression format and broad archive support.
- [PeaZip](https://peazip.github.io/) - Open-source graphical archive manager for Linux and other platforms.
- [Ark](https://apps.kde.org/ark/) - KDE archive manager with support for many archive formats.
- [File Roller](https://gitlab.gnome.org/GNOME/file-roller) - GNOME archive manager.
- [libarchive](https://www.libarchive.org/) - Portable library and command-line tools for reading and writing archive formats.

## Developer resources

- [freedesktop.org Trash Specification](https://specifications.freedesktop.org/trash-spec/latest/) - Interoperable desktop trash and recycle-bin behavior.
- [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/latest/) - Standard locations for user-specific configuration, data, and cache files.
- [XDG user directories](https://wiki.archlinux.org/title/XDG_user_directories) - Common user folders such as Desktop, Documents, and Downloads.
- [Android Storage overview](https://developer.android.com/training/data-storage) - Android storage models, permissions, and scoped storage guidance.
- [Android Storage Access Framework](https://developer.android.com/guide/topics/providers/document-provider) - Build document providers and apps that work with user-selected files.
- [GIO](https://docs.gtk.org/gio/) - GLib APIs for files, streams, mounts, and virtual filesystems.
- [KIO API](https://api.kde.org/frameworks/kio/html/) - KDE APIs for file access, jobs, and remote protocols.

## Contributing

Contributions are welcome. Please submit a pull request with a short description of the project and its official homepage or source repository.

- Keep entries relevant to file browsing, organization, transfer, synchronization, storage, or file-system integration.
- Prefer actively maintained projects and official project links.
- Place new entries in the most relevant category and keep descriptions concise and factual.
- Avoid duplicates, referral links, and projects that are only loosely related.
- Use alphabetical order within a category where practical.
