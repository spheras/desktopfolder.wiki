## Building and running
### Building for the first time
```bash
meson build
cd build
meson configure -D prefix=/usr
```
This configures the build environment in the `build` directory and navigates inside it.

### Build, install and run the app with debug messages
```bash
sudo ninja install && env G_MESSAGES_DEBUG=all com.github.spheras.desktopfolder
```
If using Nemiver use the one-liner [here](#build-install-and-run-the-app-with-nemiver).

## Running with a debugger
### Install Nemiver
Nemiver is GNOME's GUI debugger. It can be really useful for locating the source of crashes and bugs.

Install nemiver with `sudo apt install nemiver`.

### Build, install and run the app with Nemiver
```bash
sudo ninja install && env G_MESSAGES_DEBUG=all nemiver com.github.spheras.desktopfolder
```

### GTK Inspector
To enable the GTK Inspector on your elementary installation:
```bash
gsettings set org.gtk.Settings.Debug enable-inspector-keybinding true
```

This enables the inspector for your whole system. You can disable this again by changing `true` to `false` at the end of the command.

To use the GTK Inspector:
- Make sure the window you want to debug is active.
- Put your mouse over the element you want to inspect and press Ctrl+Shift+I.

## Packaging
### Building .deb
From the root directory of the project:
```
debuild -uc -us
```

To execute rules:
```
./debian/rules install
```

### Snap creation
Install snap if you don't already have it:
```
sudo apt install snapcraft
```

*What does the below do?*

```
sudo docker pull snapcore/snapcraft
```

```
sudo docker run -v $PWD:$PWD -w $PWD snapcore/snapcraft snapcraft
