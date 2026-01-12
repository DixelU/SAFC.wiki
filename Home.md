# SAFC - Simple *and fast* converter

| SAFC icon as is in v1.6 |
| --- |
| <img width="256" height="256" alt="_SAFC_-4" src="https://github.com/user-attachments/assets/de6bcb09-5cf1-4491-a5b6-d724c00637dd" /> |

SAFC - is a low level (as of abstractions) midi converter (merger) with quite a few of low-level features written entirely (GUI + core) in C++.  

This converter's main desire was *and still is* mainly repairment of corrupted midis and [`PPQ`](https://github.com/DixelU/SAFC/wiki/Direct-cutoff-of-different-definitions-from-older-Manual.)/[`Tempo`](https://github.com/DixelU/SAFC/wiki/Direct-cutoff-of-different-definitions-from-older-Manual.) change. This is why it has *converter* in its name. Ability to merge midis with different PPQ values came as a side effect of this.

The following manual will cover a few features one-by one and will be slowly expanding in the future.
Though, i'd recommend to read this [text](https://github.com/DixelU/SAFC/wiki/Direct-cutoff-of-different-definitions-from-older-Manual.) before proceeding. 

## 1. Introduction
As you open and maximize SAFC - you will see the following. The first thing to keep in mind while using this version of converter - every interactable object is wrapped in some window-like object. So, you may say that SAFC is multi-windowed in some sense, though it doesn't use multiple `MS Windows` windows, but rather draws these windows inside the main window. 

|  SAFC's main window  |
| :---: |
| <img width="740" height="746" alt="image" src="https://github.com/user-attachments/assets/67f79d54-ce08-42ae-bfb2-0699a887d946" /> |

Since all the UI is being drawn using a very basic framework, every single piece of UI was boiled down to the least amount of visible features. 
The main window can be separated into 5 solid blocks. Each will be described in a wiki subpages. 

| Blocks numeration |
| :---: |
|  |


1. [List of loaded MIDIs](https://github.com/DixelU/SAFC/wiki/List-of-loaded-MIDIs)
2. [List manipulation buttons.]()
3. [Global settings prompt triggers.]()
4. [Modules global removal shortcuts.]()
5. [Settings and conversion trigger.]()

## 2. GUI Interactions.

Since UI was entirely made-up in a special "quasi-framework", some clarifications about it are needed.

- Inner windows. Windows behave essentially in a same way as you may expect them to behave in `MS Windows` or most of any other modern user friendly OS.  
You can drag them, hover one above the other, pop one of windows to the top by clicking it. Obviously they cannot be detached from the app into the OS.
- UI scaling. Since inner width of a pixel is fixed, and cannot be changed during UI initialization - the UI might look quite too tiny on modern resolutions (4K/8K). You can always change the pixel width on runtime by pressing `Alt+Arrow up/down`. 
- **Fonted mode**.  
(Implications were made of reader being acknowledged of all of the above)  
An experimental feature enabling usage of one of your system fonts (`Arial` by default) in the GUI. In case if you experience some difficulties, you are able to turn it off, and fall back to the older stick-based text rendering, by going to [`Settings`]()->`Disable Fonts`. I should note that the settings of fonts (height, height-to-width ratio) are quite delicate. Meaning that any change may require you to reload UI (you can do it either by pressing `F5` or reloading `SAFC`)
- **Background ID**. That's all what is left of old shader-overlay experiment. Right now it controls nothing but a color of background. List of those:
  - `0...3` - default orange-blue gradient.
  - `3...` (with following exceptions) - dark gray background
  - `69` - the background that's turning on `1st of April`
  - `100` - (inaccesible) - white background - `SAFC birthday - 31st of August`
