# SAFC - Simple *and fast* converter

![SAFC Icon](https://cdn.discordapp.com/attachments/473803344859627530/788454950250348604/SAFC_idk.png "SAFC icon as is of v1.2.4.0") 

SAFC - is a low level (as of abstractions) midi converter (merger) with quite a few of low-level features written entirely (GUI + core) on C++.  

This converter's main desire was *and still is* mainly repairment of corrupted midis and ppq/tempo change. This is why it has *converter* in its name.   Ability to merge midis with different ppq came as a side effect of this. 

The following manual will cover a few features one-by one and will be slowly expanding in the future.

## 1. Introduction
As you open and maximize SAFC - you will see the following picture. The first thing to keep in mind while using this version of converter - every interactable object is wrapped into windows. So, you may say that SAFC is multiwindowed in some sense, though it doesn't use multiple `MS Windows` windows, but rather draws these windows inside the main window. 
![SAFC main window](https://cdn.discordapp.com/attachments/788457493135228960/788457966901788692/unknown.png "SAFC main window")
Since all the UI is being drawn using a very basic framework, every single piece of UI was boiled down to the least amount of visible features. 
The main window can be separated into 5 solid blocks. Each will be described in a wiki subpages. 

![](https://cdn.discordapp.com/attachments/788457493135228960/788462048609697862/-1.png "Blocks numeration")

1. [List of loaded MIDIs](https://github.com/DixelU/SAFC/wiki/List-of-loaded-MIDIs)
2. [List manipulation buttons.]()
3. [Global settings prompt triggers.]()
4. [Modules global removal shortcuts.]()
5. [Settings and conversion trigger.]()
