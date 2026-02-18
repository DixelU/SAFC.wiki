Allows surjective conversion of note velocities using a user-defined graph.
I.e. every input will have its valid output. No values lost (bruh)

The core mechanism is a **piecewise linear function** — it interpolates linearly between user-placed points on a 2D map.

> **Note on wrapping:** If a line segment hits a horizontal border of the map, it wraps to the opposite side and continues in the same direction. This is  wont be fixed in an observable future.

| Volume map as of 1.4.5.0 |
| --- |
| <img width="536" height="625" alt="image" src="https://github.com/user-attachments/assets/d1cc5be7-1d7d-467f-a4ac-bf0088dab267" /> |


| # | Element | Description |
|---|---------|-------------|
| 1 | Map visualiser | The main editing area. In Single mode: click to place a point. In Double mode: click to start/end a line segment. |
| 2 | Coordinate display | Shows the coordinates of the currently hovered point on the plane. |
| 3 | Standard velocity range indicator | A green square marking the standard velocity range (0–127). Values outside are non-standard. |
| 4 | Hovered point indicator | Highlights the hovered point and draws perpendiculars from each border to it. |
| 5 | Shape x^y | Draws the function x^y on the map, where y is taken from field 8. |
| 6 | Erase points | Clears all points from the map. |
| 7 | Delete map | Removes the volume map module from this MIDI entirely. |
| 8 | Degree input field | The exponent y used by the x^y shape function (item 5). |
| 9 | Simplify map | Removes points that lie on (or nearly on) the same line as their neighbours. |
| 10 | Trace map | For every possible input value, calculates the output and places the exact resulting point on the map. |
| 11 | Mode switcher | Toggles between Single (place individual points) and Double (draw line segments) modes. |