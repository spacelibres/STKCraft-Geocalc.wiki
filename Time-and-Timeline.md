# Time and Timeline

The workspace uses STKCraft-time for its time operations and for the timeline's UTC/ET conversion. Select **Time systems**, choose an example, then calculate. When a result contains an ET value, **Use result ET on timeline** passes it to the same timeline used by geometry calculations.

[![UTC leap-second conversion](https://raw.githubusercontent.com/wiki/spacelibres/STKCraft-Geocalc/images/04-time-conversion.jpg)](https://raw.githubusercontent.com/wiki/spacelibres/STKCraft-Geocalc/images/04-time-conversion.jpg)

The selected leap-second kernel governs accepted UTC conversions. UT1 and spacecraft-clock operations also require configured EOP and SCLK data. See the [web configuration guide](https://github.com/spacelibres/STKCraft-Geocalc/blob/main/web/README.md) and [STKCraft-time](https://github.com/spacelibres/STKCraft-time).

The embedded numerical-workflow capture records the earlier 0.2.1 development UI. See [current presentation screenshots](Screenshots#version-023-presentation) for the 0.2.3 bilingual design.

The 0.2.4 geometry and web-time registry lockfiles select STKCraft-time 0.2.5 for qualification. The compatible dependency range remains unchanged.
