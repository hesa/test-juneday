An editor, or "text editor", is a program you use when you want to edit
plain text files. There are a huge number of editors available, and you
should chose (and learn) one that you find convenient. Some of the more
capable editors include Emacs and Vi, but those have a rather steep
learning curve. For programming, you can use any editor, but we strongly
discourage you to use Microsoft Notepad (partly because how it is
incapable of handling line-endings). You can read about editors on
Wikipedia, before continuing reading on this page. Here's the link on
Wikipedia: [Read more on text editors (on
Wikipedia)](https://en.wikipedia.org/wiki/Text_editor) .

\_\_FORCETOC\_\_

## Recommended editors

In this material we mainly use the **[Atom](Editor.md#Atom_editor)**
editor and we therefor recommend you using that. In some of our videos
we use **Emacs**, which is the authors' choice of editor. However we do
not recommend starting with Emacs. Emacs itself is worthy of a course
and nothing we have time to do right here and now.

We have chosen Atom (and Emacs) for the following reasons. They are:

- licensed as
  [<https://en.wikipedia.org/wiki/Free_and_open-source_software>\| Free
  and Open Source software]
- available for most platforms (GNU/Linux, MacOS, Windows, \*BSD)
- easy to learn how to use

## Atom editor

*Atom is a text editor that's modern, approachable, yet hackable to the
core—a tool you can customize to do anything but also use productively
without ever touching a config file.* - [Home page for
Atom](https://atom.io/)

### Installing and setting up Atom

Go to the Atom homepage and follow the installation instructions there.

For Windows users we have a video helping you to install Atom:

1.  Installing Atom (on Windows 10) [(eng)](https://vimeo.com/172736237)

#### Making things smoother on Windows

We need to add the path to Atom to the PATH environment variable in
Windows. Assuming:

- Atom is installed
- You user name has no space in it

we provide a short guide on how to fix that:

- right-click on the Atom shortcut on your Desktop.
  - choose "Properties"
  - In "Target" field you can see the place where atom is installed.
    Typically something like `C:\Users\username\AppData\Local\atom`.
  - Close the Properties window.
- Open the file explorer and
  - click your way to the place where Atom is installed.
  - Enter the "bin" folder.
  - Mark the path (typically `C:\Users\username\AppData\Local\atom\bin`)
    by clicking the fieldjust beneath the menubar.
  - Copy the path (press ctrl-c)
- Press the window "button" at the left lower corner on your Desktop
- Enter "environment" (or "miljö" if Swedish) and choose "Edit the
  system environment variables"
  - Click "Environment variables"
  - Among the "System variables" you'll find PATH (or path or Path)
    - mark this
    - press "Edit"
    - click "New"
    - Paste the copied text
      (`C:\Users\username\AppData\Local\atom\bin`), by clicking Ctrl-v
    - Press "Ok"
  - Press "Ok"
- Close and restart cygwin

... and it should work.

#### Making things smoother on MacOs

If you want to (who doesn't?) launch Atom in an easy way on MacOS do the
following (assuming Atom was downloaded to the `Downloads` folder. Make
sure you're located in your home folder, typically by simply typing `cd`
followed by enter):

``` bash
cd
sudo mkdir /usr/local/bin
sudo cp -r Downloads/Atom.app /Applications/
sudo ln -s /Applications/Atom.app/Contents/Resources/app/atom.sh /usr/local/bin/atom 
```

***Note:**If the second command
`sudo cp -r Downloads/Atom.app /Applications/` fails and the third
succeeds you can discard the failure of the second command.*

After this you should be able to launch atom like this:

``` bash
atom
```

and if you want to launch atom and open a file (`hi-there.txt`) at the
same time:

``` bash
atom hi-there.txt
```

If Atom doesn't work for you, you should consider a different editor for
your Mac, such as
[TextWrangler](http://www.barebones.com/products/textwrangler/). Refer
to TextWrangler's installation instructions if you have problems
installing it. We don't care what editor you run in the end, our goal is
for you to have an editor and not a full-blown [IDE](IDE.md).

#### Fixing Atom so that you can type backslash "\\ (Windows only)

When using Atom on Windows you can't write backslah "\\. On other OS:es
it seems to work fine - so if your using GNU/Linux, MacOS or any of the
BSD variants out there: discard this section.

You need to install an extension in Atom in order for backslash to work
on a Swedish keyboard (for some stupid reason).

Open Atom and choose "Settings" under the File menu. Then click on
"Install" in the settings window. Search for the "Package" called
"keyboard-localization" and click "install". When it is installed, click
on "Settings" next to the package. Scroll down and choose the keyboard
layout called "sv_SE" from the drop-down list.

Now, you can confirm that you can type backslash. If you still can't do
it, contact a supervisor or teacher (and write an angry email to Atom
developers).

### Using Atom

#### Starting Atom

We recommend starting Atom from the [shell](shell.md) the following
way:

1.  go to the directory where the files you want to work with are stored
2.  And do any of the following:
    1.  Start Atom and don't load any files.
          
        \* `atom`
    2.  Start Atom and load a file (e.g `Main.java` in the
        `org/example/` directory).
          
        \* `atom org/example/Main.java`

Before, you hade to strart atom on windows with the command `atom.cmd`.
That seems not to be true on every system. On some systems, just `atom`
seems to be fine!

In **Windows** you may need to start atom with the command **atom.cmd**
(which might be in a different directory from that of atom.exe - adopt
your PATH accordingly).

#### Keyboard shortcuts

`Ctrl-s` saves the file in the current buffer/window

`Ctrl-f` find in the file in the current buffer/window

`Ctrl-n` create a new file

`Ctrl-w` close current tab/window

`Ctrl-q` quit

##### Some Windows 10 Atom oddities

On Windows 10 (with a user name of "rikard"), the Atom installation
seems to use the following setup:

These executables are installed:

- `C:\Users\rikard\AppData\Local\atom\atom.exe` (Windows executable)
- `C:\Users\rikard\AppData\Local\atom\bin\atom.cmd` (a bat file -
  windows script)
- `C:\Users\rikard\AppData\Local\atom\bin\atom` (no file suffix, a bash
  script)
- `C:\Users\rikard\AppData\Local\atom\app-1.19.3\atom.exe` (Windows
  executable)
- `C:\Users\rikard\AppData\Local\atom\app-1.19.3\resources\cli\atom.sh`
  (a bash script)

If you use `C:\Users\rikard\AppData\Local\atom\bin\` for the Windows
PATH variable, then you will execute
`C:\Users\rikard\AppData\Local\atom\bin\atom` when typing `atom` in bash
in Cygwin.

That script will call
`C:\Users\rikard\AppData\Local\atom\app-1.19.3\resources\cli\atom.sh`
which is another bash script. This script, in turn, will use `cmd.exe`
to call `C:\Users\rikard\AppData\Local\atom\bin\atom.cmd` which in turn
will call `C:\Users\rikard\AppData\Local\atom\app-1.19.3\atom.exe`. As
if this weird call-chain wasn't strange enough, there are problems with
the scripts:

1.  `C:\Users\rikard\AppData\Local\atom\bin\atom` has the wrong type of
    line-ending for a bash script - needs to be changed to LF (rather
    than the CRLF it is installed with)
2.  `C:\Users\rikard\AppData\Local\atom\app-1.19.3\resources\cli\atom.sh`
    has a bug which doesn't handle absolute paths used as arguments to
    atom. Needs to be bugfixed to use `cygpath -w` for the arguments

## Verify your installation

### Windows Atom

Close any running cygwin terminals and start a new one **after you have
finished installing atom**.

In your home directory, type the following command:

``` Bash
$ atom textfiles/testfile.txt
$
```

Make sure atom opens and you get a new prompt (the dollar sign) in the
terminal, so that you can keep issuing commands in the terminal and work
with atom in a separate process (a window not attached to the bash
prompt in your terminal). If not, contact your supervisor or teacher for
advice.

In the Atom editor, type some text, e.g. `This is just a test.` and save
the file (Ctrl-S).

Close Atom and back in your terminal, issue the following command:

``` Bash
$ cat textfiles/testfile.txt
This is just a test.
$
```

The highlighted text should be the contents of your `testfile.txt` which
you created using atom in the `textfiles` directory. If the directory is
still empty, consult your supervisor or teacher. As a last resort,
install a different editor than Atom, such as Notepad++ .

This test of course requires that you followed our instructions in the
Bash section above and have created the `textfiles` directory first.

### Mac OS Atom

Verify that you can create a new textfile with atom directly from the
command line by typing the following:

``` Bash
$ atom textfiles/testfile.txt
```

Type something in the newly created textfile and save it. Confirm that
the file was created in `~/textfiles/testfile.txt` for instance by using
`cat textfiles/testfile.txt` or `ls textfiles/testfile.txt`. This of
course requires that you followed our instructions in the Bash section
above and have created the `textfiles` directory first.

## Getting started with the Atom editor

### Videos

1.  Starting the [Atom](Editor.md#Atom_editor) [editor](editor.md)
    on Windows 10 [(eng)](https://vimeo.com/172740205)
2.  Getting started with Atom [(eng)](https://vimeo.com/172747148)

**Note:** If `atom.cmd` doesn't work for you, try typing simply `atom`.
Before, you had to use `atom.cmd` on Windows, but it seems it is not
necessary anymore. Try out what works for you. {{#ev:vimeo\|172740205}}

{{#ev:vimeo\|172747148}}

### Atom Links

- [Home page for Atom](https://atom.io/)
- [Wikipedia page about
  Atom](https://en.wikipedia.org/wiki/Atom_(text_editor))

## Emacs

### Installing emacs in Cygwin

Start the Cygwin setup program again (setup-x86_64.exe) and in the
Select Packages window, change the View drop-down list to "Packages" and
search for "emacs" (don't press Enter after typing in the search
phrase!). In the results list, expand the "editors" category and select
"emacs: The extensible..." (first item shown in screenshot) and the
"emacs-w32: emacs binaries using the native Windows GUI".

When you select those items, the "Skip" text changes to the version
number to be installed, e.g. "25.2-1".

Now click next etc to finish the installation.

Restart the Cygwin terminal and type:

``` Bash
$ emacs TestFile.txt &
```

The ampersand `&` is necessary to start the emacs window in the
background, so that you can keep using the terminal. Otherwise bash will
wait for the emacs process to finish before you can use the terminal
again.

If you are familiar with emacs, you can use it in the terminal itself
without opening a GUI application. Just start it like this:

``` Java
$ emacs -nw TestFile.txt
```

Note that now you shouldn't run it in the background! To get back to the
terminal, press Ctrl-Z to pause emacs. To get back to emacs again (after
e.g. compiling a program or so), just type `fg` in the terminal and
emacs will come back alive.

We recommend that you (if you have the time) follow the emacs tutorial
linked on the startup screen of the GUI version of emacs, so that you
can learn how to use keyboard shortcuts for all editing and file
handling. When you get used to using only the keyboard, you'll be able
to run `emacs -nw` to run emacs in the terminal. If you don't have time,
it's also fine to stick to the graphical (GUI) version of the editor and
run it in its own window in the background (so that you can use menus
and the mouse to do your work).
<img src="InstallEmacsInCygwin.png" title="InstallEmacsInCygwin.png"
width="1024" alt="InstallEmacsInCygwin.png" />

### Installing emacs in GNU/Linux

Search your package manager to find the correct package and install it.

Ubuntu/Debian example: `sudo apt-get install emacs`

### Installing emacs in Mac OS X

[this link might help
(www.emacswiki.org/emacs/EmacsForMacOS)](https://www.emacswiki.org/emacs/EmacsForMacOS)

### Cheat-sheet - Emacs reference card

- <https://www.gnu.org/software/emacs/refcards/pdf/refcard.pdf>
- <http://www.cs.williams.edu/~freund/cs010/emacs_cheat_sheet.html>

# Other editors

## Visual Studio Code

You can [download Visual Studio
Code](https://code.visualstudio.com/download) from the project's web
page. The editor is [licensed](https://code.visualstudio.com/License)
under an MIT license.

This editor is increasingly popular among developers and is available
for Windows, GNU/Linux and MacOS. It has a very large extensions
repository which allows you to configure it to your liking (you can
almost make it reminiscent of Emacs) and include code support for many
programming languages. We haven't tested it under Cygwin yet and will
update this text when we have.

<a href="Category:Terms" class="wikilink"
title="Category:Terms">Category:Terms</a>
<a href="Category:Editor" class="wikilink"
title="Category:Editor">Category:Editor</a>
