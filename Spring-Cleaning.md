Please feel free to edit this wiki page with additional TODO items or ideas.

### TODO List

 - [ ] Port projects to CMake
 - [ ] Clean up the repository structures
   - [ ] Rename any occurrences of Quantum OS to Papyros
   - [ ] Clean up broken references
 - [ ] Fix binding loops
 - [ ] Improve the window manager
 - [ ] Make sure launching apps work from inside the shell
 - [ ] Fix any crashes or freezes

### Restructure the compositor repository

1)

	data/
		wayland-sessions/
			papyros.desktop.in
			CMakeLists.txt
		CMakeLists.txt
	shell/
		stages/
			desktop/
			desktop_classic/
			mobile/
			presentation/
			media_center/
		components/
		Shell.qml
		Compositor.qml
		...

2)

	src/
		qml/
			popups/
				...
			Shell.qml
			Window.qml
			... (general files and folders that contain reusable code)
		js/
			window.js
			...
		cpp/
			compositor.cpp
			...
		session/
			papyros-session
			...
		CMakeLists.txt
		...

### Use existing frameworks wherever possible

 We should reuse the KDE Frameworks and other libraries wherever possible to reuse good code and reduce technical debt. 
 
 * [Solid](http://api.kde.org/frameworks-api/frameworks5-apidocs/solid/html/index.html) - Use this for device detection and possibly battery info.
 * [Sonnet](http://api.kde.org/frameworks-api/frameworks5-apidocs/sonnet/html/index.html) - Use for spellchecking.
 * [KUnitConversion](http://api.kde.org/frameworks-api/frameworks5-apidocs/kunitconversion/html/index.html) - Unit conversion in the calculator and dashboard.
 * KCoreAddons
   * [KFormat](http://api.kde.org/frameworks-api/frameworks5-apidocs/kcoreaddons/html/classKFormat.html) - Use KFormat for formatting data sizes in Files 
   * [KUser](http://api.kde.org/frameworks-api/frameworks5-apidocs/kcoreaddons/html/classKUser.html) - User info in the shell
 * [QtXDG](https://github.com/lxde/libqtxdg) has a nice DesktopFile implementation


### Investigate using GreenIsland or parts of Hawaii shell

 * GreenIsland would let us write a plugin for the shell
 * Hawaii has QML plugins we may be able to reuse

### Style existing apps

As perfect as our own apps might be, there is  a need to make all the existing apps fit into the general material design style, therefore we have to

 * Create a style sheet for Qt apps
 * Create a style sheet for GTK+ apps

     (Both could reuse code from the [Paper theme](http://snwh.org/paper/))
 * Make future and current QtQuick Controls Styles be compatible with the clean QtQuick Controls. See [this issue](https://github.com/papyros/qml-material/issues/115).