### Features ###

* Provide an out-of-the-box experience for end users
* Nice graphical installer
* Atomic upgrades and the ability to roll back to a previous, working version if something goes wrong
* Readonly filesystem to prevent messing up the base OS
* Rolling release to always deliver the latest software and apps
* Use cross-distro app packaging using App Bundles

### Goals ###

* Create a Papyros Core that consists of OSTree, xdg-app, and a base Arch system. 
* Along with this we would have the scripts and tools necessary to generate a Papyros Core system or a full Papyros system with the desktop shell, login screen, and other GUI features
* Infrastructure for distributing new versions of Papyros and Papyros Core over HTTP to installations via OSTree

### Technologies to Use ###

* [Arch Linux](http://archlinux.org)
* [OSTree](https://wiki.gnome.org/Projects/OSTree)
* [App Bundles and xdg-app](https://wiki.gnome.org/Projects/SandboxedApps)
* [Calamares cross-distro OS installer](https://github.com/calamares/)

### Discussions on Google+ ###

* [Discussion of a Ubuntu derivative](https://plus.google.com/118041699477509681969/posts/8UuYQJwQJ62)
* [Package management on Arch and OSTree](https://plus.google.com/106453893944374462549/posts/5Qu4F33pnwL)
* [Why build an entire OS](https://plus.google.com/104758954131237736295/posts/dXqpWWF5C3L)
* [App bundling using xdg-app](https://plus.google.com/117574309170420884411/posts/NjGUUHW1yi4)
* [Why not a GNU free distro](https://plus.google.com/115726800045049427581/posts/LgcQRLkGabu)