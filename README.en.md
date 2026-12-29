# <img src="icon.png" width="40" height="40" align="top" alt=""> Steadydown

English | [日本語](README.md)

Steadydown is a Markdown editor for macOS, made for writing long documents. Everything you write is saved as an ordinary `.md` file.

![The Markdown sample open in Steadydown](screenshot.en.png)

Headings and tables take shape as you type. Markdown marks are visible only where the cursor is.

## Why it suits long documents

* **Typing stays quick as the document grows.** Even with one million Japanese characters (about ten paperbacks), each keystroke takes around 0.01 seconds to process. Only the part around what you see is drawn, so length makes very little difference.
* **You can get where you want to go.** Jump to any chapter from the outline, and fold the ones you’re not using. If each chapter is a separate file, you can search the whole folder at once.
* **Your writing is hard to lose.** Documents save automatically and a history is kept as well, so you can bring back just the paragraph you deleted last week. If the app quits unexpectedly before you save, your latest work is restored the next time you open it.
* **It works well for Japanese too.** You can add emphasis dots, and count characters or manuscript pages.

Speed was measured on a Mac with Apple silicon.

## What it doesn’t do

Export to Word, math and diagrams aren’t supported.

## Install

Steadydown requires macOS 14 or later. It’s free.

1. Download the `.dmg` file from the [latest release](https://github.com/hugesesame/steadydown/releases/latest).
2. Open the file and drag Steadydown to the Applications folder.
3. Open Steadydown from the Applications folder.

### The warning when you first open it

The developer isn’t registered with Apple, so macOS shows a warning the first time you open the app. To open it:

1. Click “Done” to close the warning. Don’t click “Move to Trash”.
2. Open System Settings → Privacy & Security, scroll down, and click “Open Anyway”.
3. Click “Open Anyway” again when asked, then enter your Mac password or use Touch ID.

You may not be able to open it on a Mac managed by your company or school.

### If macOS asks about access to a folder

When you open a document in Documents or on the Desktop, macOS may ask whether to allow access. Click “Allow”, because the app needs it to read and save the document.

If you clicked “Don’t Allow”, turn on access for Steadydown in System Settings → Privacy & Security → Files & Folders.

## Using the app

Choose “Help → Steadydown Guide” from the menu bar to learn how to use the app. “Help → Markdown Sample” lets you try out Markdown.

The app is in English or Japanese, following your Mac’s language. You can change it in Settings (⌘,).

## Updates

When a new version is available, a message appears at the bottom of the window. Click “Update” to install it. The documents you had open come back as they were. You can turn off automatic checks in Settings.

## Privacy

Your documents and how you use the app are never sent anywhere. The app connects to the internet only for the following:

* Checking GitHub for a new version, and downloading updates
* Loading images on the internet that are used in a document

Links in the text open in your usual browser.

## Report a problem

Please open an [issue](https://github.com/hugesesame/steadydown/issues), in English or Japanese. Anyone can read issues, so don’t include the contents of your documents or personal information. These details help:

* What you did and what happened
* Your Steadydown version (shown in Settings, ⌘,) and macOS version

## Tested on

The app is tested on Macs with Apple silicon. The download also supports Intel Macs, but it hasn’t been tested on one yet.

This repository contains only the app and its documentation. The source code isn’t public. You can see the licenses of the libraries it uses from the app’s menu.
