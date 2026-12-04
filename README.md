Some quick and dirty tweaks to the vial-qmk firmware for the sofle.

Space is a huge issue; there are a decent number of features disabled (most notably, `MOUSEKEY_ENABLE`) to make room for the RGB features, and even then I only have three animations activated. There is a grand total of 456 bytes to work with.
There also seems to be a power issue if the LEDs are on full blast. The `max_brightness` number is just a rough guess that seems to work okay. Finally, the LEDs seem to be mapped wrong, at least on my prebuilt keebmaker model. I'll try and fix that later.

Use `make sofle/rgb:vial`
