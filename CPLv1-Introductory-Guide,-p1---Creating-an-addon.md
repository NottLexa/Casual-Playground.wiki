## Introduction

**This is an official introductory guide for Casual Playground Language, version 1. This guide will help you to start programming addons for Casual Playground.**

Before we begin, please, pay attention to few things:

* For now, there's no IDE that supports CPL, but **we will refer to it as soon as CPL will get one**; for now, use your favourite text editor for writing CaPl addons.
* If you have installed a desktop build of Casual Playground on your device, you can use its environment to compile your addon.
* Remember that Casual Playground reads addon files using UTF-8 decoding. Encode your scripts with UTF-8.

## Setting the environment for your addon

First of all, you have to set a directory for your addon in your Casual Playground game files.

Open your Casual Playground directory, then its subdirectory `casualplayground`, where all the game's content and code is located. After that, move to the subdirectory `data`, then `addons`.

In short, move to `.../casualplayground/data/addons`.

Now you need to create your own addon directory inside, where all your addon files will be contained. The directory's name should be unique. In CPLv1, addon's directory's name should be made of Latin letters, numbers and underlines (`_`), but must start with Latin letter.

| Correct | Incorrect |
| :-----: | :-------: |
| `AuthorName_AddonName` | `AuthorName.AddonName` |
| `Addon123` | `Addon 123` |
| `super_cool_addon_i_swear` | `super cool addon, i swear!` |

Great! Now, this directory will be your workspace.

## Creating your first cell

Probably the easiest thing you can make on CPL is a cell. So we're gonna make a custom cell for your addon firstly.

### 1. Create .cpl file

CPL uses `.cpl` as file format for all CPL scripts. Create a new .cpl file in your working directory.
* File name must be limited to Latin letters, numbers and underlines (`_`), to be compatible with CPL scripts.
* First letter in file's name must be a Latin letter.

The name of your file is not cell's display name. It must be easy, preferably short but understandable as well. For example:

| Correct | Incorrect |
| :-----: | :-------: |
| `mycell.cpl` | `My cell.cpl` |
| `LIFE_IS_GOOD.cpl` | `LIFE-IS-GOOD!!!!.cpl` |
| `file.cpl` | `file..cpl` |

Nice. Now, you can open your addon file in any text editor you want.

### 2. Set script header

Each .cpl file should be started with uppercase keyword `VERSION` that tells CPL compiler of your Casual Playground which one CPL version you will be using. To choose CPLv1, file should be started with `VERSION 1`.

```
VERSION 1
```

What we did type now is a **chapter**. Version Chapter is a _required initial chapter_, as it is necessary for EVERY .cpl file no matter what type of script it is.

Now, we have to indicate to CPL compiler that the script we are writing is for a new cell. In CPLv1 you do it with `CELL [name] [desc]`, where `name` and `desc` are being string (text) arguments, which will be passed as the cell's display name and description shown up in the description window if addon is included in game. String values (as arguments here) must be typed inside either single quote marks (`'`) or double ones (`"`):

```
VERSION 1

CELL "My First Cell" "Hello world!"
```

> Note: display name and description aren't necessary chapter's arguments. If you leave `CELL` chapter with only one string argument, which means that only the cell's display name will be set, description will be set to default `"No description given."`.
>
> You can leave `CELL` with no name and description, but when addon file will be compiled in game, name will be set to `"Cell"` and description will be set to `"No description given."`.

> Note: if you want to insert a symbol inside a string value that you use as a string value wrapper (either single quote marks (`'`) or double ones (`"`)), you have to insert a backslash (`\`) before this symbol so it becomes [an escape character](https://en.wikipedia.org/wiki/Escape_character): `\"`/`\'`. Escape characters are ignored by compiler when finding the end of string value so it just leaves a quote symbol inside a string value.
>
> For example, you can write `CELL "Cool cell" "Our professor once said, \"Nothing can be cooler than this cell\"!"`; If compiled and included in game, this cell will have display name `Cool cell` and description `Our professor once said, "Nothing can be cooler than this cell"!`.
>
> If you want to include `\` in string value, insert it with another backslash before it: `\\`.

Okay, this is the minimum Casual Playground's CPL compiler requires to compile your cell in-game. You can already run your Casual Playground and include your addon in a new board.

### 3. Test it!

If you did everything right, you will see your addon in the start menu, in "include" panel:

![figure 1](https://i.imgur.com/8cm6thw.png)

Now you can include your addon by clicking on the box at the left, and then click "Start" button.
Now, if you open your object menu with Tab, you will see your cell in the object list. It must be titled with a display name you gave to your cell.

![figure 2](https://i.imgur.com/EjzW5jD.png)

Hooray! We've created our first cell. But does nothing and looks very boring. We still need to customize our cell, which will be the next part of this introductory guide.