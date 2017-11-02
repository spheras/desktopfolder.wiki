# Bug reports
If you're reporting a bug, please use this template:

```
### System Information
- OS: elementary OS 0.4 Loki
- Desktop Folder version: 1.0.2

<!-- If you downloaded (cloned) it from GitHub, you can just write "master" for the version.
If you can get the commit SHA that you built from as well (copy from `git log` and put parenthesis around it),
that would be helpful. See the example below. -->


### Preface
<!-- Summary or explanation of the problem. Provide context if appropriate. Put notes here if you have nothing to put here.
If you have absolutely nothing at all to put in here, just remove the section. -->


### Steps to reproduce
1. 
2. 
3. 
4. 
...

### Expected result
<!-- What you expected to happen -->


### Actual result
<!-- What actually happened -->

<!-- If it's appropriate for the issue, including a picture or GIF can be helpful,
especially if it's related to something visual -->


### Terminal output
<!-- Remove the two bashslashes before the backticks -->

\```
$ com.github.spheras.desktopfolder
...terminal output...
\```
```

## Example
Here's a filled out example:

**Title**: Error when opening image files from context menu option

```
<!-- EXAMPLE -->
### System Information
- OS: elementary OS 0.4 Loki
- Desktop Folder version: master (b7268ed339b1dfab573e0f9f8bb1cca14f2f0c92)


### Preface
I like to open my photos from the desktop. I've been able to do this before but since the recent update I've not been able to.


### Steps to reproduce
1. Drag a photo on to a panel
2. Rename it to "dfp"
3. Right click the image (not left click)
4. Press Open


### Expected result
My image opens in Photos or the default image app.


### Actual result
Desktop Folder shows an error saying "Error: Cannot open file, no such file or directory".

![attached image that i dragged and dropped](http://example.com/attached_image.jpg)

The error only appears once. It works fine if the name of the image is not "dfp". It only happens when I right click on the
image file and choose Open, it doesn't happen when I left click on it.


### Terminal output

<!-- Remove the two bashslashes before the backticks -->

\```
$ com.github.spheras.desktopfolder
(com.github.spheras.desktopfolder:9206): Gtk-DEBUG: Connecting to session manager
** (com.github.spheras.desktopfolder:9206): DEBUG: Application.vala:84: startup event
** (com.github.spheras.desktopfolder:9206): DEBUG: Application.vala:72: activate event

** (com.github.spheras.desktopfolder:9206): CRITICAL **: desktop_folder_folder_manager_get_view: assertion 'self != NULL' failed
** (com.github.spheras.desktopfolder:9206): DEBUG: FolderWindow.vala:268: Move to Trash
** (com.github.spheras.desktopfolder:9206): DEBUG: FolderWindow.vala:268: Properties
13699072** (com.github.spheras.desktopfolder:9206): DEBUG: FolderManager.vala:120: Monitoring: /home/aled/Desktop
** (com.github.spheras.desktopfolder:9206): DEBUG: FolderWindow.vala:268: Move to Trash
** (com.github.spheras.desktopfolder:9206): DEBUG: FolderWindow.vala:268: Properties
13699072** (com.github.spheras.desktopfolder:9206): DEBUG: FolderManager.vala:120: Monitoring: /home/aled/Desktop/eyrtuhjk
** (com.github.spheras.desktopfolder:9206): DEBUG: FolderWindow.vala:268: Move to Trash
** (com.github.spheras.desktopfolder:9206): DEBUG: FolderWindow.vala:268: Properties
13699072** (com.github.spheras.desktopfolder:9206): DEBUG: FolderManager.vala:120: Monitoring: /home/aled/Desktop/New Panel
** (com.github.spheras.desktopfolder:9206): DEBUG: Application.vala:378: Monitoring: /home/aled/Desktop

** (com.github.spheras.desktopfolder:9206): DEBUG: FolderWindow.vala:280: ERROR! User is reading a template!
\```
<!-- EXAMPLE -->
```