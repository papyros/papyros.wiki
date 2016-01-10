We plan to use OSTree for system versions. But we can also use it for apps and app runtimes. GNOME is working on [App Bundles and Sandboxing](https://wiki.gnome.org/Projects/SandboxedApps), and we should reuse as much of their work as possible.

The system itself only contains:

 * Basic ArchLinux system
 * Qt 5, used by the compositor itself
 * Desktop framework, used by the compositor
 * Material Design framework used by the compositor itself
 * Papyros shell
 * [XDG App](https://github.com/alexlarsson/xdg-app), the tool for managing app bundles

Then, the `io.papyros.Platform` runtime would contain:

 * A specific version of Qt 5
 * Material Design framework
 * libpapyros
 * KDE frameworks
 * Any other packages

This would ensure we can have a rolling base OS with apps that depend on different runtimes and support upgrading apps and the OS independently without problems.

TODO:

 - [ ] Set up server to host the runtime
 - [ ] Create a tool to create runtimes based on a list of Arch packages or custom PKGBUILDs
 - [ ] Create tool to create app bundles based on a PKGBUILD