# User Manual for BinEd Editor

BinEd is free and open source hexadecimal stand-alone viewer/editor written in Java.

**Manual is under construction!**

See. https://github.com/exbin/bined/wiki for sources or to fix errors

Example look of the application's GUI

![Editor Screenshot](images/editor_screenshot.png)

# Features

* Data as hexadecimal codes and text preview
* Insert and overwrite edit modes
* Support for selection and clipboard actions
* Scrollbars fixed or optional, character/line or pixel precision
* Support for showing unprintable/whitespace characters
* Support for undo/redo
* Support for encoding selection
* Codes can be also binary, octal or decimal
* Searching for text / hexadecimal code with matching highlighting
* Support for huge files
* Delta mode - Only changes are stored in memory

# How to use

BinEd is available in multiple variants including plugins to other applications.

This manual describes stand-alone editor application. For other variants please visit project's website:

https://bined.exbin.org

## Requirements

Application can be executed on any platform supported for Java 8, including Microsoft Windows, Mac OS / Mac OSX, variants of Linux or BSD. It might be also ok to use any older version of the Java.

For instruction on how to install Java on your operating system please search on Internet or visit:

https://java.com

## Downloading

Application is available on the project's website:

https://bined.exbin.org/editor

To get the file scroll to Downloads section. Please use stable version if you prefer more stable and less problematic application.

For Windows there is currently only installer for x86 32-bit architecture available - after installation it can be used with either 32-bit or 64-bit Java.

For some Linux variants there are Debian and RPM packages available.

For other operating systems please use general ZIP variant / file. It can be also used for Linux or Windows if preferred.

## Installation

Installation package for Windows is typical wizard dialog (created with Nullsoft NSIS tool). Specify in which directory you want to install the application or use default. It will also create shortcuts in start menu in ExBin Project folder. 

Installation on Linux depends on the variant of the system. Some systems allow to perform the installation with simple execution of the downloaded file. Alternatively you might need to use shell commands: 

For Debian-based systems command might be:

    sudo dpkg -i bined_*.deb

For RPM-based systems command might be:

    sudo rpm -i bined-*.rpm

For the general ZIP variant you'll need to extract content of the file into directory of your choice. This action is different on various operating systems - please search on the Internet for instructions on how to do this step on your operating system.

## Executing the application

To start the application directly, there are multiple options. See the directory where your application is installed.

You can start "bined.exe" on MS Windows systems or on systems with Windows emulation (for example via Wine) installed.

"bines.sh" is a simple script which should work on Linux or Mac OSX systems. It might be necessary to assign execution bit on the file (for example via "chmod +x bined.sh" command).

On some systems it might be also possible to execute "bined.jar" depending on how and which variant of the Java is installed.

Application can be also started via command line, but this might also depend on the operating system, Java version and whether are Java tool applications setup for direct execution.

    java -jar bined.jar

Application also accepts few command line parameters, like for opening specific file on start. Try "--help" parameter to see available commands. 

# Main Window

In basic mode, data are shown as matrix of numeric codes and also as regular text at the same time.

![Main Window](images/main_window.png)

Application consists of (from top to bottom):

* Window header with icon, application name and optionally name of the currently opened file
* Main menu strip with menu items for working with file, data editing, view options, tools and application help
* Toolbar strip with quick action buttons, optionally with captions
* Main data area, optionally on right side with values / content analysis panel
* Status bar showing currently selected encoding, cursor position and other states.

# Editing file



# View options

## Choose font

![Select Font Dialog](images/select_font_dialog.png)

## View modes

* Code Matrix - Show matrix of codes representing data of the file
* Text Preview - Show textual characters representing data using currently selected encoding
* Dual - Show both code matrix and text preview next to each other

## Code type

* Binary - shows data as numbers of the base 2. This mode is useful to show actual bits of the data. Values are in range 0 - 11111111
* Decimal - Shows each data byte as decimal value in the range 0 - 255 in typical form which most people is used to
* Octal - Each byte is represented as three values of the base 8, therefore in range 0 - 377. Each figure represents up to 3 bits
* Hexadecimal - Most commonly used form for technical purposes as each byte is represented as two figures of base 16. Value 10 to 15 are shown as alphabet letters A to F which can be optionally of lower or upper case. Each figure represent 4 bits

## Position code type

In status bar cursor position can be shown using different base to code type.

# Code Area

Row starts optionally by row position. Row position can be represented by numbers in octal, decimal or hexadecimal base independent on code base.

Optionally there is header, which represents position offset for the particular code on the given row.

# Status Bar



# Encoding

Text preview section is showing data decoded to textual characters according to currently selected encoding. Java supports universal UNICODE encodings as well as various ISO and platform specific encodings often tailored for specific country/language.

Both encodings with fixed or dynamic size of code are supported. Each character in textual preview section is decoded from particular position therefore characters longer than single byte will overlap.

User can set list of encodings available for quick switching in encodings manager dialog.

[manage_encodings_dialog]

It's possible to move/reorder encodings in the list and add another encoding.

![Add encodins dialog](images/add_encodings_dialog.png)

Encodings can be filtered by name and/or country code.

Active encoding can be either selected by popup menu or cycled through by single click.

# Options Dialog

![Options Dialog](images/options_dialog.png)

## Layout

Layout options specify positions of the printed data. Primary capability is to specify size and frequency of spacing between characters.

## Decorations

Decoration options allow specifying additional cosmetic entities, namely lines and shapes.

## Colors

It is possible to specify colors of text, background, decorations and make it specific for areas like selection or found matches.

# Help

## About dialog

![About Dialog](images/about_dialog.png)
