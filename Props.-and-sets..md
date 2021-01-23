|**Props. and sets. window** as is in 1.2.4.3|
|:---:|
|![](https://media.discordapp.net/attachments/788457493135228960/802457474312962058/unknown.png)|
|This page was cut off from the Manual.png|

Can be called by clicking the MIDI in list by right button. Shows settings of that particular MIDI, 
1. **Filename** mapped into ASCII table. If filename is in Unicode - this string will be incomprehensible, yet internally it would be still fine.  
2. **Per-MIDI `PPQ`** override field. It's not recommended to change this field, since it's added only for allowing some tempo/ppq interchanged shifts. 
3. **Tempo override** field. If zero, none of tempo events will be overridden. In other case they will, and there will be added additional tempo event to a first track, even if **«Ignore tempos»** option is on. 
4. **Offset input** field. Allows to time-shift the particular MIDI. Is measured in *new* ticks of this particular MIDI.
5. **Group ID** input field. i.e identifier of the thread that will process this MIDI. Value updates every time you add MIDI
6. **Remove empty tracks option.** If selected, the track will be deleted in case of having no «important» events.
7. **Remove merge «remnants» option.** If selected, remnants will be deleted.
8. **Replace all instruments with piano.**
9. **Ignore tempo events.** Tempo events will not pass the PPQ recalculation stage.
10. **Ignore pitch bending events.** ...
11. **Ignore note events.** ...
12. **Ignore everything except specified.** *Specified events are notes, pitches and tempos.
13. **A2A `~Apply to all`**. The settings in checkboxes will be applied to every MIDI in the list on click. 
14. **Inplace merge toggle.** Enables/Disables inplace merge for specified MIDI.
15. [**Volume map.**]() Creates Volume map module and calls Volume map’s GUI window
16. [**Cut&Transpose.**]() Creates C&T module and calls C&T’s GUI window.
17. [**Pitch map.**]() - Placeholder for pitch map's GUI call
18. **Apply.** Applies the settings in the window to the specified MIDI.
19. **Collect Info.** Calls Single MIDI Info Collector window . 
20. **Selection start tick.** Marks the start of select region.
21. **Selection length.** Sets the selection length. If negative value is assigned - selection will not be applied.
22. **Info field**