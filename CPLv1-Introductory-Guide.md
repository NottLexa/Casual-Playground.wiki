# Introduction

**This is an official introductory guide for Casual Playground Language, version 1. This guide will help you to start programming addons for Casual Playground.**

Before we begin, please, pay attention to few things:

* For now, there's no IDE that supports CPL, but **we will refer to it as soon as CPL will get one**; for now, use your favourite text editor for writing CaPl addons.
* If you have installed a desktop build of Casual Playground on your device, you can use its environment to compile your addon.
* Remember that Casual Playground reads addon files using UTF-8 decoding. Encode your scripts with UTF-8.

# Part I: Creating an addon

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

Probably the easiest thing you can make on CPL is a cell, aka **cell code**: a file that stores all the configurations for cell's properties and behaviour. So we're gonna make a custom cell for your addon firstly.

### 1. Create .cpl file

CPL uses `.cpl` as file format for all cell codes (aka cell's configuration file that ). Create a new .cpl file in your working directory.
* File name must be limited to Latin letters, numbers and underlines (`_`), to be compatible with CPL.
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

# Part II: Adding some additional cell chapters + textures

There's a lot of different chapters that can be added to a cell.

## LOCALIZATION chapter

As Casual Playground supports GUI and cell localization, you can add a translation for your cell's name and description for any language you want.
To add localization for a cell, you have to add `LOCALIZATION` chapter to your cell code:

```
VERSION 1

CELL "My First Cell" "Hello world!"

LOCALIZATION
...
```

`LOCALIZATION` is a very special chapter, comparing to the ones we've already written. You can localize your cell's name and description to multiple languages. That's why `LOCALIZATION` chapter includes **indented chapter lines**.

All consecutive indented chapter lines are related to the same chapter that is written before them. To make an indented line, you have to put 4 space symbols before anything you write in the indented line. Indents in CPL, as well as in some other programming languages such as Python, have their own levels. Only 4 spaces at the start of the line mean the 1st indention level. 8 mean the 2nd level, 12 mean the 3rd and so on.

`LOCALIZATION` chapter requires only one level of indention for each indented chapter line. And the each of them should have the same pattern:
```
<lang> <name> [desc]
```
Where:
* `lang` - is the language code from ISO 639-2 that denotes the language that you want to translate cell's name and description to.
* `name` - is the cell's name for the language you chose as \<lang\>.
* `desc` *(unnecessary)* - is the cell's description for the language you chose as \<lang\>. 

For example:
```
VERSION 1

CELL "My First Cell" "Hello world!"

LOCALIZATION
    rus "Моя первая клетка" "Привет мир!"
```

Now, you can change your language in Casual Playground files *(probably the only one way for now, will add setting in-game later)*. Edit `settings.json` and change `'localization'` property's value to *ISO 639-2*'s code of your needed language, and then you can see the cell you've created before renamed, as now `LOCALIZATION` chapter rewrites cell's name and description to the chosen language translation.

## NOTEXTURE chapter

You've probably noticed that your cell's color is boring white. You can change your cell's color with one-line `NOTEXTURE` chapter.

This chapter changes cell's color to the written RGB value, with red, blue and green color values are separated with spaces:
```
NOTEXTURE <r> <g> <b>
```
Each of these 3 parameters are integer numbers set in range from 0 to 255 inclusively.

After NOTEXTURE is set, you may see your cell's color right in the cell menu, as well as on the cell board.

## Image texture

According to its name, `NOTEXTURE` chapter changes cell's color in the case if cell hasn't any own texture. You can set an image texture, by putting PNG image file in the same directory with your CPL file, and with the same name as the CPL file (expect for file extension).

For example, you can add `mycell.png` file to your addon directory, this will add an image texture for the cell `mycell.cpl` creates.