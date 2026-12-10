# Awesome File Managers

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A broad, curated catalog of file managers and the ecosystem around them: desktop and mobile apps, command-line tools, remote storage, file operations, libraries, APIs, and experiments. **Linux and Android are the primary focus**, but useful projects for other platforms are included.

This catalog includes free and paid, open-source and proprietary, maintained and experimental projects. Pricing, licensing, availability, and maintenance status can change; check each project's own page before relying on those details. Entries are not endorsements.

> Contributions are welcome, including small personal projects, research prototypes, plugins, and historical projects. See [Contributing](#contributing).

## Contents

- [Linux](#linux)
  - [Graphical file managers](#graphical-file-managers)
  - [Terminal and command-line file managers](#terminal-and-command-line-file-managers)
  - [Personal, experimental, and historical projects](#personal-experimental-and-historical-projects)
- [Android](#android)
  - [Open-source file managers](#open-source-file-managers)
  - [Proprietary and commercial file managers](#proprietary-and-commercial-file-managers)
  - [Android and Linux together](#android-and-linux-together)
- [Other platforms and cross-platform managers](#other-platforms-and-cross-platform-managers)
- [Web and self-hosted file managers](#web-and-self-hosted-file-managers)
- [File discovery, indexing, and navigation](#file-discovery-indexing-and-navigation)
- [File operations and synchronization](#file-operations-and-synchronization)
- [Remote access, sharing, and cloud storage](#remote-access-sharing-and-cloud-storage)
- [Filesystems, mounts, and storage](#filesystems-mounts-and-storage)
- [Archives and compression](#archives-and-compression)
- [Metadata, previews, and file types](#metadata-previews-and-file-types)
- [Libraries and frameworks](#libraries-and-frameworks)
- [Plugins and extensions](#plugins-and-extensions)
- [Specifications and developer resources](#specifications-and-developer-resources)
- [Contributing](#contributing)

## Linux

### Graphical file managers

- [Files (Nautilus)](https://apps.gnome.org/Nautilus/) - GNOME's default file manager, with tabs, search, previews, and remote locations.
- [Dolphin](https://apps.kde.org/dolphin/) - KDE's feature-rich file manager with split views, service menus, and configurable panels.
- [Thunar](https://docs.xfce.org/xfce/thunar/start) - Fast, lightweight file manager from the Xfce project.
- [Nemo](https://github.com/linuxmint/nemo) - Cinnamon's file manager, forked from Nautilus 3.4.
- [Caja](https://github.com/mate-desktop/caja) - MATE desktop's file manager, forked from Nautilus 2.6.
- [PCManFM](https://github.com/lxde/pcmanfm) - Lightweight GTK file manager from LXDE.
- [PCManFM-Qt](https://github.com/lxqt/pcmanfm-qt) - Qt file manager used by LXQt.
- [Pantheon Files](https://github.com/elementary/files) - Elementary OS file manager.
- [Krusader](https://krusader.org/) - Advanced KDE twin-panel file manager with archive and remote-file support.
- [GNOME Commander](https://gcmd.github.io/) - Two-pane graphical file manager for GNOME.
- [4Pane](https://4pane.co.uk/) - Four-pane graphical file manager for Linux.
- [Worker](https://www.boomerangsworld.de/cms/worker) - Configurable, keyboard-oriented file manager for X11.
- [qtFM](https://github.com/rodlie/qtfm) - Small, tabbed Qt file manager.
- [Double Commander](https://doublecmd.sourceforge.io/) - Open-source, cross-platform, two-panel file manager with a Total Commander-inspired workflow.
- [SpaceFM](https://github.com/IgnorantGuru/spacefm) - Multi-panel file manager with tabbed browsing and extensive customization.

### Terminal and command-line file managers

- [Midnight Commander](https://midnight-commander.org/) - Classic text-mode two-panel file manager and visual shell.
- [ranger](https://github.com/ranger/ranger) - Console file manager with Vim-like controls and a preview pane.
- [lf](https://github.com/gokcehan/lf) - Lightweight terminal file manager written in Go.
- [nnn](https://github.com/jarun/nnn) - Small, fast terminal file manager with plugins and disk-usage analysis.
- [yazi](https://github.com/sxyazi/yazi) - Fast terminal file manager with asynchronous I/O and image previews.
- [vifm](https://vifm.info/) - Console file manager with Vim-like key bindings.
- [broot](https://github.com/Canop/broot) - Interactive tree navigation and file management in the terminal.
- [xplr](https://github.com/sayanarijit/xplr) - Hackable, terminal-based file explorer.
- [clifm](https://github.com/leo-arch/clifm) - Command-line file manager with a shell-like interface.
- [fff](https://github.com/dylanaraps/fff) - Small terminal file manager written in POSIX shell.
- [joshuto](https://github.com/kamiyaa/joshuto) - Ranger-like terminal file manager written in Rust.
- [rnr](https://github.com/ericchiang/rnr) - Minimal terminal file manager written in Go.
- [vifm.vim](https://github.com/vifm/vifm.vim) - Vim plugin for using vifm as a file selector.

### Personal, experimental, and historical projects

Small, one-person, unfinished, and older projects are included because they can be useful references or starting points. Check project activity and supported platforms before adopting them.

- [Polo](https://github.com/teejee2008/polo) - Feature-rich GTK file manager project with dual-pane and archive features.
- [Sunflower](https://github.com/qarmin/sunflower) - Twin-panel file manager written in Python and GTK.
- [Tux Commander](https://github.com/tuxcmd/tuxcmd) - Two-panel file manager for Linux.
- [emelFM2](https://emelfm2.net/) - GTK file manager with a two-pane interface.
- [SpaceFM](https://github.com/IgnorantGuru/spacefm) - Personal project with a configurable multi-panel interface; check current maintenance status.

## Android

### Open-source file managers

- [Material Files](https://github.com/zhanghai/MaterialFiles) - Open-source file manager with Material Design and multiple tabs.
- [Amaze File Manager](https://github.com/TeamAmaze/AmazeFileManager) - Open-source file manager with tabs and theming.
- [Ghost Commander](https://github.com/ghostcommander/ghostcommander) - Open-source two-panel file manager with plugin-based network access.
- [Twig](https://github.com/dev2ex/twig) - Dual-pane Android file manager that unifies local storage, archives, network shares, restic, and Jellyfin/Emby libraries in one tree.
- [Fossify File Manager](https://github.com/FossifyOrg/File-Manager) - Open-source file manager from the Fossify suite.
- [AOSP DocumentsUI](https://android.googlesource.com/platform/packages/apps/DocumentsUI/) - Android's system document picker and file-browsing interface; availability and behavior depend on Android build.

### Proprietary and commercial file managers

These products are free to download, freemium, paid, or proprietary in varying combinations. Confirm current pricing and licensing with the vendor.

- [Total Commander for Android](https://www.ghisler.com/android.htm) - Free-to-use two-panel file manager with plugins for additional protocols and archives.
- [MiXplorer](https://mixplorer.com/) - Feature-rich file manager with archive, network, and customization options; paid distribution options are also available.
- [Solid Explorer](https://www.solidexplorer.net/) - Dual-pane file manager with cloud and network storage support.
- [X-plore File Manager](https://www.lonelycatgames.com/apps/xplore) - Dual-pane file manager with broad storage, archive, and network features.
- [Files by Google](https://files.google.com/) - File browsing, sharing, and storage cleanup app for Android.
- [FX File Explorer](https://www.nextapp.com/fx/) - Android file manager with multi-window browsing and network/cloud add-ons.
- [Root Explorer](https://play.google.com/store/apps/details?id=com.speedsoftware.rootexplorer) - Paid file manager for rooted Android devices.
- [Cx File Explorer](https://play.google.com/store/apps/details?id=com.cxinventor.file.explorer) - File manager with network and cloud storage features.

### Android and Linux together

- [KDE Connect](https://kdeconnect.kde.org/) - Connect Android and Linux devices for file transfer, notifications, and remote controls.
- [LocalSend](https://localsend.org/) - Open-source, cross-platform local-network file sharing without an account.
- [Syncthing](https://syncthing.net/) - Continuous peer-to-peer folder synchronization; Android clients are available from the project and community.
- [Warpinator](https://github.com/linuxmint/warpinator) - Share files between computers on a local network; Android client: [Warpinator for Android](https://github.com/slowscript/warpinator-android).
- [SFTP](https://www.rfc-editor.org/rfc/rfc4253) - Securely browse or transfer files between Android and Linux using an SFTP-capable app and server.

## Other platforms and cross-platform managers

- [Double Commander](https://doublecmd.sourceforge.io/) - Open-source dual-pane manager for Linux, Windows, and macOS.
- [muCommander](https://www.mucommander.com/) - Open-source, dual-pane file manager written in Java.
- [Midnight Commander](https://midnight-commander.org/) - Terminal file manager available on many Unix-like systems and other platforms.
- [fman](https://fman.io/) - Proprietary, cross-platform dual-pane file manager; commercial licensing.
- [FileZilla](https://filezilla-project.org/) - Open-source FTP, FTPS, and SFTP client for transferring files to and from servers.
- [rclone](https://rclone.org/) - Command-line manager for files across cloud storage providers and local filesystems.
- [Windows File Explorer](https://support.microsoft.com/windows/file-explorer-in-windows-ef370130-1cca-9dc5-e0df-2f7416fe1cb1) - Built-in Windows file manager.
- [Total Commander](https://www.ghisler.com/) - Shareware dual-pane file manager for Windows.
- [Directory Opus](https://www.gpsoft.com.au/) - Commercial file manager for Windows with extensive customization.
- [XYplorer](https://www.xyplorer.com/) - Commercial tabbed file manager for Windows.
- [FreeCommander](https://www.freecommander.com/) - Dual-pane file manager for Windows, with free and paid editions.
- [OneCommander](https://onecommander.com/) - Modern file manager for Windows with free and paid tiers.
- [Finder](https://support.apple.com/guide/mac-help/the-finder-mchlp2605/mac) - Built-in macOS file manager.
- [ForkLift](https://binarynights.com/) - Commercial dual-pane file manager and transfer client for macOS.
- [Path Finder](https://www.cocoatech.io/) - Commercial file manager for macOS.
- [Commander One](https://commander-one.com/) - Dual-pane macOS file manager with free and paid editions.
- [Q-Dir](https://www.softwareok.com/?seite=Freeware/Q-Dir) - Four-pane file manager for Windows.

## Web and self-hosted file managers

- [File Browser](https://filebrowser.org/) - Self-hosted web interface for managing files on a server.
- [Cloud Commander](https://cloudcmd.io/) - Web file manager with a terminal and editor.
- [Filestash](https://www.filestash.app/) - Web client for browsing files across storage backends and protocols.
- [Nextcloud Files](https://nextcloud.com/files/) - Self-hosted file sync and sharing with a web file interface.
- [ownCloud](https://owncloud.com/) - Self-hosted file sync, sharing, and collaboration platform.
- [SFTPGo](https://sftpgo.com/) - File-transfer server with a web client and support for multiple storage backends.
- [Tiny File Manager](https://tinyfilemanager.github.io/) - Small web-based file manager written in PHP.

## File discovery, indexing, and navigation

- [fd](https://github.com/sharkdp/fd) - User-friendly alternative to `find` for locating files and directories.
- [findutils](https://www.gnu.org/software/findutils/) - GNU tools for finding and acting on files, including `find` and `xargs`.
- [fzf](https://github.com/junegunn/fzf) - General-purpose fuzzy finder, commonly used to navigate files from the shell.
- [ripgrep](https://github.com/BurntSushi/ripgrep) - Fast recursive text search that respects common ignore files.
- [FSearch](https://github.com/cboxdoerfer/fsearch) - Fast graphical file search utility for Linux.
- [ANGRYsearch](https://github.com/DoTheEvo/ANGRYsearch) - Fast GTK file search utility.
- [Recoll](https://www.recoll.org/) - Desktop full-text search tool for Unix-like systems.
- [Tracker](https://tracker.gnome.org/) - GNOME project for indexing, searching, and managing desktop content.
- [Everything](https://www.voidtools.com/) - Fast indexed file search utility for Windows.
- [Filelight](https://apps.kde.org/filelight/) - Explore disk usage with interactive charts.
- [Disk Usage Analyzer (Baobab)](https://apps.gnome.org/DiskUsageAnalyzer/) - GNOME tool for analyzing folder and disk usage.
- [ncdu](https://dev.yorhel.nl/ncdu) - Interactive disk-usage analyzer for the terminal.
- [dust](https://github.com/bootandy/dust) - Intuitive disk-usage viewer for the terminal.
- [Czkawka](https://github.com/qarmin/czkawka) - Find duplicate files, empty folders, similar images, and other redundant data.
- [rmlint](https://rmlint.readthedocs.io/) - Find duplicate and otherwise unwanted files, with configurable cleanup actions.
- [dupeGuru](https://dupeguru.voltaicideas.net/) - Cross-platform duplicate-file finder.

## File operations and synchronization

- [GNU Coreutils](https://www.gnu.org/software/coreutils/) - Essential command-line tools for copying, moving, listing, and managing files.
- [rsync](https://rsync.samba.org/) - Efficient local and remote file synchronization and copying.
- [Syncthing](https://syncthing.net/) - Continuous, decentralized file synchronization between devices.
- [FreeFileSync](https://freefilesync.org/) - Folder comparison and synchronization tool with free and donation editions.
- [Unison](https://github.com/bcpierce00/unison) - Bidirectional file synchronization for Unix, macOS, and Windows.
- [GNU Parallel](https://www.gnu.org/software/parallel/) - Run shell jobs in parallel, including batch file operations.
- [gio](https://docs.gtk.org/gio/) - Command-line and API access to local and supported remote files through GIO.
- [rclone](https://rclone.org/) - Copy, sync, and mount local, cloud, and remote storage.
- [BorgBackup](https://www.borgbackup.org/) - Deduplicating backup program with compression and encryption.
- [restic](https://restic.net/) - Encrypted, deduplicating backup program for local and remote repositories.
- [Déjà Dup](https://apps.gnome.org/DejaDup/) - GNOME backup application with scheduling and remote storage support.
- [Kopia](https://kopia.io/) - Encrypted backup and snapshot management for desktop and server use.

## Remote access, sharing, and cloud storage

- [GVfs](https://wiki.gnome.org/Projects/gvfs) - GNOME virtual filesystem layer for locations such as SMB, SFTP, and WebDAV.
- [KIO](https://api.kde.org/frameworks/kio/html/) - KDE framework for local and remote file operations and protocols.
- [SSHFS](https://github.com/libfuse/sshfs) - Mount a remote directory over SSH using FUSE.
- [Samba](https://www.samba.org/) - SMB/CIFS file and print services for Linux and Unix systems.
- [NFS](https://nfs.sourceforge.net/) - Network File System for sharing directories across Unix-like systems.
- [WebDAV](https://www.rfc-editor.org/rfc/rfc4918) - HTTP extension for authoring and managing remote resources.
- [SFTP](https://www.rfc-editor.org/rfc/rfc4253) - Secure file transfer protocol commonly used over SSH.
- [Nextcloud](https://nextcloud.com/) - Self-hosted file sync and sharing platform.
- [Syncthing](https://syncthing.net/) - Peer-to-peer synchronization without a central cloud service.
- [LocalSend](https://localsend.org/) - Cross-platform local-network file sharing.
- [KDE Connect](https://kdeconnect.kde.org/) - Device integration and file transfer between Linux desktops and Android.
- [Warpinator](https://github.com/linuxmint/warpinator) - Local network file sharing from Linux Mint.
- [Cyberduck](https://cyberduck.io/) - Graphical client for cloud storage and server protocols; free and paid distribution options.
- [Mountain Duck](https://mountainduck.io/) - Commercial tool for mounting server and cloud storage as a disk.
- [Transmit](https://panic.com/transmit/) - Commercial file-transfer client for macOS.
- [FileZilla](https://filezilla-project.org/) - FTP, FTPS, and SFTP client.

## Filesystems, mounts, and storage

- [FUSE](https://github.com/libfuse/libfuse) - Interface for implementing userspace filesystems on Unix-like systems.
- [UDisks](https://github.com/storaged-project/udisks) - Storage device and filesystem management service for Linux.
- [udisksctl](https://storaged.org/doc/udisks2-api/latest/udisksctl.1.html) - Command-line utility for interacting with UDisks.
- [libmtp](https://github.com/libmtp/libmtp) - Library and tools for communicating with MTP devices.
- [libgphoto2](http://www.gphoto.org/proj/libgphoto2/) - Library for accessing digital cameras.
- [GIO](https://docs.gtk.org/gio/) - GLib APIs for files, streams, mounts, and virtual filesystems.
- [GVfs](https://wiki.gnome.org/Projects/gvfs) - GIO backends for network, removable, and virtual filesystems.
- [KIO](https://api.kde.org/frameworks/kio/html/) - KDE framework for file access, jobs, and remote protocols.
- [ext4](https://www.kernel.org/doc/html/latest/filesystems/ext4/) - Linux journaling filesystem.
- [Btrfs](https://btrfs.readthedocs.io/) - Linux filesystem with snapshots, checksums, and volume-management features.
- [ZFS](https://openzfs.org/) - Advanced filesystem and volume manager.
- [XFS](https://www.kernel.org/doc/html/latest/filesystems/xfs.html) - High-performance journaling filesystem supported by Linux.
- [NTFS-3G](https://github.com/tuxera/ntfs-3g) - Userspace NTFS driver for Linux and other systems.
- [exFAT](https://github.com/relan/exfat) - Userspace exFAT filesystem implementation.
- [Android Storage Access Framework](https://developer.android.com/guide/topics/providers/document-provider) - Android APIs and UI for selecting and accessing documents from providers.
- [Android MediaStore](https://developer.android.com/training/data-storage/shared/media) - Android API for indexing and accessing shared media files.

## Archives and compression

- [7-Zip](https://www.7-zip.org/) - File archiver with a high-compression format and broad archive support.
- [PeaZip](https://peazip.github.io/) - Open-source graphical archive manager for Linux and other platforms.
- [Ark](https://apps.kde.org/ark/) - KDE archive manager with support for many archive formats.
- [File Roller](https://gitlab.gnome.org/GNOME/file-roller) - GNOME archive manager.
- [libarchive](https://www.libarchive.org/) - Portable library and command-line tools for reading and writing archive formats.
- [p7zip](https://github.com/p7zip-project/p7zip) - Unix port of 7-Zip; check project status and platform support.
- [unar](https://theunarchiver.com/command-line) - Command-line archive extraction utility.

## Metadata, previews, and file types

- [Tika](https://tika.apache.org/) - Toolkit for detecting and extracting metadata and text from many file formats.
- [libmagic](https://www.darwinsys.com/file/) - Library used by the `file` command to identify file types from content.
- [ExifTool](https://exiftool.org/) - Read, write, and edit metadata in media and document files.
- [ffmpegthumbnailer](https://github.com/dirkvdb/ffmpegthumbnailer) - Generate video thumbnails using FFmpeg.
- [Tumbler](https://docs.xfce.org/xfce/tumbler/start) - Thumbnailing service used by Xfce applications.
- [glycin](https://gitlab.gnome.org/GNOME/glycin) - Sandboxed image loader and thumbnailing project for GNOME.
- [Tracker Miners](https://tracker.gnome.org/) - Extract metadata and content for GNOME search and indexing.
- [shared-mime-info](https://gitlab.freedesktop.org/xdg/shared-mime-info) - Shared database of MIME type information.
- [XDG Thumbnail Managing Standard](https://specifications.freedesktop.org/thumbnail-spec/latest/) - Desktop thumbnail cache conventions.

## Libraries and frameworks

### Linux and desktop

- [GIO](https://docs.gtk.org/gio/) - GLib API for files, streams, mounts, monitors, and virtual filesystems.
- [GVfs](https://wiki.gnome.org/Projects/gvfs) - Backends that extend GIO to remote and virtual locations.
- [KIO](https://api.kde.org/frameworks/kio/html/) - KDE jobs, workers, file access, and protocol integration.
- [libfm](https://github.com/lxde/libfm) - Core library used by LXDE file-management components.
- [libfm-qt](https://github.com/lxqt/libfm-qt) - Qt file-management library used by LXQt components.
- [libarchive](https://www.libarchive.org/) - C library for reading and writing multiple archive formats.
- [libfuse](https://github.com/libfuse/libfuse) - Userspace filesystem development library and tools.
- [UDisks](https://github.com/storaged-project/udisks) - D-Bus service and API for storage devices and mounts.
- [GLib GFile](https://docs.gtk.org/gio/class.File.html) - GIO abstraction for local and remote file operations.
- [Qt QFileSystemModel](https://doc.qt.io/qt-6/qfilesystemmodel.html) - Qt model for displaying a local filesystem in item views.
- [Java NIO.2](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/package-summary.html) - Java APIs for paths, files, directories, and filesystem providers.
- [Apache Commons VFS](https://commons.apache.org/proper/commons-vfs/) - Java abstraction for accessing files across multiple filesystem types.

### Android

- [Storage Access Framework](https://developer.android.com/guide/topics/providers/document-provider) - Android document providers, picker, and URI-based access model.
- [AndroidX DocumentFile](https://developer.android.com/reference/androidx/documentfile/provider/DocumentFile) - Support-library API for document-provider trees and files.
- [AndroidX MediaStore](https://developer.android.com/reference/android/provider/MediaStore) - APIs for querying and managing shared media collections.
- [libsu](https://github.com/topjohnwu/libsu) - Android library for interacting with root shell environments.
- [Okio](https://github.com/square/okio) - Kotlin/Java I/O library useful for file and stream handling.
- [Apache Commons Compress](https://commons.apache.org/proper/commons-compress/) - Java library for archive formats and compression.

### General-purpose and language ecosystems

- [libuv](https://github.com/libuv/libuv) - Cross-platform asynchronous I/O library, including filesystem operations.
- [Rust `walkdir`](https://github.com/BurntSushi/walkdir) - Recursive directory traversal library.
- [Rust `notify`](https://github.com/notify-rs/notify) - Cross-platform filesystem notification library.
- [Rust `trash`](https://github.com/Byron/trash-rs) - Cross-platform API for moving files to the system trash.
- [Node.js `fs`](https://nodejs.org/api/fs.html) - Filesystem APIs for Node.js applications.
- [Python `pathlib`](https://docs.python.org/3/library/pathlib.html) - Object-oriented filesystem path API in Python.
- [Python `watchdog`](https://github.com/gorakhargosh/watchdog) - Filesystem event monitoring library for Python.
- [Go `io/fs`](https://pkg.go.dev/io/fs) - Standard interfaces for filesystem access in Go.

## Plugins and extensions

- [Thunar extensions](https://docs.xfce.org/xfce/thunar/using-the-file-manager#plugins) - Extensions and custom actions for Thunar.
- [Nautilus Python](https://gitlab.gnome.org/GNOME/nautilus-python) - Python extensions for Nautilus.
- [Nemo extensions](https://github.com/linuxmint/nemo-extensions) - Extensions and actions for Nemo.
- [KDE Service Menus](https://develop.kde.org/docs/apps/dolphin/service-menus/) - Add custom actions to Dolphin's context menu.
- [Total Commander plugins](https://www.ghisler.com/plugins.htm) - Plugins for archives, filesystems, and protocols.
- [Android file-manager plugins](https://github.com/ghostcommander/ghostcommander) - Ghost Commander supports separately distributed protocol plugins.
- [ranger plugins](https://github.com/ranger/ranger/wiki/Plugins) - Community extensions and integrations for ranger.
- [nnn plugins](https://github.com/jarun/nnn/tree/master/plugins) - Scripts that extend nnn's file workflows.
- [yazi plugins](https://yazi-rs.github.io/docs/plugins/overview) - Plugins and themes for Yazi.

## Specifications and developer resources

- [freedesktop.org Trash Specification](https://specifications.freedesktop.org/trash-spec/latest/) - Interoperable desktop trash and recycle-bin behavior.
- [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/latest/) - Standard locations for user configuration, data, and cache files.
- [XDG user directories](https://wiki.archlinux.org/title/XDG_user_directories) - Common user folders such as Desktop, Documents, and Downloads.
- [XDG Desktop Entry Specification](https://specifications.freedesktop.org/desktop-entry/latest/) - Desktop application and action metadata.
- [XDG Thumbnail Managing Standard](https://specifications.freedesktop.org/thumbnail-spec/latest/) - Thumbnail generation and cache conventions.
- [Android Storage overview](https://developer.android.com/training/data-storage) - Android storage models, permissions, and scoped-storage guidance.
- [Android app-specific storage](https://developer.android.com/training/data-storage/app-specific) - App-private storage and external app-specific directories.
- [Android shared media storage](https://developer.android.com/training/data-storage/shared/media) - Shared media access through MediaStore.
- [Android Storage Access Framework](https://developer.android.com/guide/topics/providers/document-provider) - Build document providers and apps that work with user-selected files.
- [GIO documentation](https://docs.gtk.org/gio/) - GLib documentation for files and virtual filesystems.
- [KIO API](https://api.kde.org/frameworks/kio/html/) - KDE APIs for file access, jobs, and remote protocols.
- [Linux VFS documentation](https://www.kernel.org/doc/html/latest/filesystems/vfs.html) - Linux kernel Virtual Filesystem layer.
- [SFTP protocol](https://www.rfc-editor.org/rfc/rfc4253) - SSH transport protocol and associated file transfer references.
- [WebDAV specification](https://www.rfc-editor.org/rfc/rfc4918) - HTTP extensions for managing remote resources.

## Contributing

Contributions are welcome. Submit a pull request with a short, factual description and an official homepage, source repository, package page, or documentation link.

- Include desktop apps, mobile apps, command-line tools, libraries, APIs, protocols, plugins, research prototypes, personal projects, and historical projects when relevant to file management.
- Include commercial, paid, freeware, open-source, and proprietary projects; do not imply that a project is free or open source unless its own licensing and pricing information supports that claim.
- Mark unfinished or inactive projects as experimental or historical where known. Do not remove a project solely because it is small or no longer active; make its status clear instead.
- Prefer primary project sources. For abandoned or hard-to-find projects, use an archived source or a reliable project-history page and note that status.
- Avoid duplicates, referral links, unrelated software, and unsupported claims about features, price, licensing, or maintenance.
- Add entries to the most relevant category and keep descriptions concise. Alphabetical order is helpful but not required.
