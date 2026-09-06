# Global settings

Open **Settings...** from the main window. Defaults in this window apply to newly added MIDIs; use [per-file properties](Props.-and-sets.) and **A2A** deliberately when changing existing inputs. Review event-removal defaults before assuming a conversion preserves all instruments and controllers.

SAFC stores application preferences in the Windows registry. The [CLI](SAFC-CLI-%28Beta%29) also restores settings, so a configuration file does not automatically start from factory defaults.

## Embedded sound in upcoming 1.10

SYNCore-enabled builds add **SYNCore...** to this window. Open it to choose an SF2/SFZ bank, return to the built-in sine instrument, or configure synthesis rate, buffering, cohort limit, render threads, phase mode, gain, and limiter. Press **Stop** in the player or editor before applying sound changes; pausing alone does not release the playback lock.

These preferences affect embedded player and editor audio. [MP4 export](MP4-Export) takes the same synthesis preferences when rendering starts; its AAC sample rate is a separate output setting. See [SYNCore output](SYNCore-Output) for the controls and accepted ranges. These sound settings are separate from conversion defaults and are not copied to MIDI files by **A2A**.

## Conversion and interface settings

![Application settings dialog in SAFC v1.9.1.0](https://raw.githubusercontent.com/wiki/DixelU/SAFC/images/v1.9.1.0/global-settings.png)

*Global settings in the v1.9.1.0 development build. Values shown are the capture machine's preferences, not recommended or factory defaults. Hover the colored checkboxes and input fields for their names.*

<details>
<summary>Earlier settings illustration (v1.7.0.0)</summary>

| Global application settings as of 1.7.0.0 |
| --- |
| <img alt="image" src="https://github.com/user-attachments/assets/88731bf5-c1c6-4e9f-b196-ef5c7830d42a" /> |

</details>

Example values in the table below refer to the earlier illustration.


| Element | Seen as | Description |
|---------|---------|-------------|
| Default checkbox settings | Blue-ish rectangle with `Global settings for new MIDIs` writing on top | Default values for checkboxes (except Max threads count), mirroring the options in Props. and Sets. Applied to newly added MIDIs |
| Max threads count | `23` | Maximum number of threads used during processing |
| Background ID | `0` | Visual theme identifier. |
| Font name input | `Arial` | Name of the font to use in fonted rendering mode. Press Enter to apply. _The font name is rendered in legacy mode on purpose_ |
| Check for autoupdates | | Toggles SAFC's automatic self-updating routine |
| Character height-to-width ratio | `2.500000` | Sets character default bounding box ratio; - *Adjust with mouse wheel on the gray plate or via the input field (press Enter)* |
| Character height-to-width ratio stepping | `0.010000` | Adjust how much the ratio changes on wheel scroll |
| Character height | `15.00000` | Sets the character height for text rendering; - *Adjust with mouse wheel on the gray plate or via the input field (press Enter)* |
| Enable / Disable fonts | `Disable fonts` | Toggles font-based text rendering. **Automatically closes SAFC** |
| Apply | `Apply` | Applies all current settings. |


| SAFC with disabled fonts (legacy text rendering mode) as of 1.7.0.0 |
|---|
| <img alt="image" src="https://github.com/user-attachments/assets/29a7f26f-ad6d-49dd-9021-e5e90301f9cd" /> |
