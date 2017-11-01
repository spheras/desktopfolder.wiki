### Table of Contents

- [Building and running](#building-and-running)
- [Debugging](#debugging)
- [Automatic code formatting](#automatic-code-formatting)
- [Translating](#translating)
- [Packaging](#packaging)

## Building and running
### Building for the first time
```bash
meson build
cd build
ninja
```

### Build, install and run the app with debug messages
If using Nemiver use the one-liner [here](#build-install-and-run-the-app-with-nemiver).
```bash
sudo ninja install && env G_MESSAGES_DEBUG=all com.github.spheras.desktopfolder
```

## Debugging
### Install Nemiver
Nemiver is GNOME's GUI debugger. It can be really useful for locating the source of crashes and bugs.
```bash
sudo apt install nemiver
```

### Build, install and run the app with Nemiver
```bash
sudo ninja install && env G_MESSAGES_DEBUG=all nemiver com.github.spheras.desktopfolder
```

### GTK Inspector
```bash
gsettings set org.gtk.Settings.Debug enable-inspector-keybinding true
```

- Make sure the window you want to debug is active.
- Put your mouse over the element you want to inspect and press Ctrl+Shift+I.

## Automatic code formatting
### Install uncrustify
**Don't use `sudo apt install uncrustify`!**

Run this one-liner to install the latest release of uncrustify:
```bash
cd ~/Downloads && wget https://github.com/uncrustify/uncrustify/archive/uncrustify-0.65.tar.gz && tar -xf uncrustify-0.65.tar.gz && cd uncrustify-uncrustify-0.65/cmake/ && cmake .. && sudo make install
```

If you want to run it step by step instead:
```bash
cd ~/Downloads
wget https://github.com/uncrustify/uncrustify/archive/uncrustify-0.65.tar.gz
tar -xf uncrustify-0.65.tar.gz
cd uncrustify-uncrustify-0.65/cmake/
cmake ..
sudo make install
```

This means everyone is using the same version, so the output is consistent.


### Use uncrustify
Go to `src/` and run uncrustify like this:
```bash
uncrustify --replace --no-backup -c ../etc/uncrustify-elementary-vala.cfg */*.vala *.vala
```

**Make sure you don't end comment lines with a \ (backslash).**

Otherwise uncrustify turns the next line into a comment as well:

```vala
// This prints a \
my_function ();
```
```vala
// This prints a
// my_function ();
```

It's okay if you put any character after it though:
```vala
// This prints a \ character.
// (or) This prints a \.
my_function ();
```

## Translating
### Generate pot file
```
ninja com.github.spheras.desktopfolder-pot
```

It's recommended to use a GUI like Poedit.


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
```