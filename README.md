# Traffic Management List

Sequence of the arrivals, with time and holding.

**English** · [Português](README.pt.md) · [Download](https://github.com/pmlgdfp/Traffic-Management-List/releases/latest) · [Manual in PDF](manual/Traffic-Management-List-Manual-EN.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Traffic-Management-List/total?label=downloads)

![Traffic Management List](images/traffic-management-list.png)

## Install and use, in short

1. Download [`Traffic-Management-List-Quick.exe`](https://github.com/pmlgdfp/Traffic-Management-List/releases/latest/download/Traffic-Management-List-Quick.exe), close EuroScope and double-click it. It installs everything by itself.
2. Open EuroScope: it is already on.
3. The window appears on the radar. Type `.LFRTML` and press <kbd>Enter</kbd> to close it or open it again.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

## Introduction

### What it is

The **Traffic Management List** sorts the arrivals by the time they pass the reference point.

### What it is for

- See the order of the arrivals.
- Know who needs to hold.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in [Releases](https://github.com/pmlgdfp/Traffic-Management-List/releases/latest). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Traffic-Management-List-Quick.exe`](https://github.com/pmlgdfp/Traffic-Management-List/releases/latest/download/Traffic-Management-List-Quick.exe) | Quick. Double-click it and it is done: it finds EuroScope, installs the tool and switches it on. Double-click it again to take it out. |
| [`Traffic-Management-List-Setup.exe`](https://github.com/pmlgdfp/Traffic-Management-List/releases/latest/download/Traffic-Management-List-Setup.exe) | Normal. Installer where you choose the folder. |
| [`Traffic-Management-List.zip`](https://github.com/pmlgdfp/Traffic-Management-List/releases/latest/download/Traffic-Management-List.zip) | The plug-in, this manual and the licences, to copy by hand. |
| [`Traffic-Management-List.dll`](https://github.com/pmlgdfp/Traffic-Management-List/releases/latest/download/Traffic-Management-List.dll) | Only the plug-in. |

### The quick way

1. Close EuroScope.
2. Double-click **Traffic-Management-List-Quick.exe** and accept the permission request of Windows. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. When it says **Done**, open EuroScope: **Traffic Management List** is already on in every profile of the package of your vACC.

> [!TIP]
> To take it out, open **Traffic-Management-List-Quick.exe** again and answer **Yes**. If the vACC sends a new package and the tool no longer appears, open it too: it switches the tool on again.

### The normal way, with the installer

1. Close EuroScope.
2. Open **Traffic-Management-List-Setup.exe**.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends. Then load the plug-in in EuroScope, as shown below.

### By hand

1. Close EuroScope.
2. Copy **Traffic-Management-List.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### The list that was there

The quick way and the installer close the same list that the package of the vACC opens. By hand, close it yourself in its corner: EuroScope remembers it.

### Loading the plug-in in EuroScope

Only for the normal way and by hand. The quick way already does this.

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **Traffic-Management-List.dll**.
3. Click **Traffic Management List** in the list at the top. Below it, move the displays where you want to see it (for example, **Standard ES radar screen**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** open **Traffic-Management-List-Quick.exe** of the new version, or close EuroScope and install over it. The positions of the windows are kept.

**To remove:** open **Traffic-Management-List-Quick.exe** again and answer **Yes**. By hand: in **OTHER SET** > **Plug-ins...**, select **Traffic Management List**, press **Unload** and delete the file. EuroScope goes back to what it was.

## The window

### The Traffic Management List

![The Traffic Management List](images/traffic-management-list-numbered.png)

| No. | What it is |
|---|---|
| **1** | Title bar: drag it to move the window. The square on the right closes it. |
| **2** | Menus of the list: see the next chapter. |
| **3** | Column headers. |
| **4** | One flight per line. The colours are in the table. |
| **5** | Bar to scroll the list. The mouse wheel also scrolls. |

### The columns

| Name | Meaning |
|---|---|
| **C/S** | Callsign. |
| **AFL** | Present level. |
| **ATYP / W** | Type and wake category. |
| **ETO** | Estimated time over the point. |
| **EAT** | Expected approach time, if holding. |
| **STAR / ARWY** | Arrival and runway. |
| **HOLD** | Click to put it on hold. |

### The colours

| Colour | Meaning |
|---|---|
| White | The flight is yours. |
| Light green | It is coordinated with you. |
| Dark green | It is only notified. |
| STAR and runway in bright green | Nobody has assigned them yet. |

## Step by step

### Opening and closing

1. Type `.LFRTML` and press <kbd>Enter</kbd>. The list appears.
2. Drag the title bar to where you want it.
3. Next time it opens in the same place, open or closed as you left it.

### Working with the list

1. **View** chooses whether the header is shown and which columns you see. **Default** goes back to the start.
2. **Font** changes the letter size: **Small**, **Medium** or **Large**.
3. The next word is the order. Click it to choose another one.
4. **Reduced** shows the short list.
5. A word in blue means that the filter or the order is not the usual one.

## Commands

| Command | What it does |
|---|---|
| `.LFRTML` | Opens or closes the list. |

## If something goes wrong

| Problem | What to do |
|---|---|
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/Traffic-Management-List/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `core/parts.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh Traffic-Management-List
```

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
