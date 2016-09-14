Welcome to the gameinputjs wiki!

We should report bugs against non-standard mappings for [Chrome](https://code.google.com/p/chromium/issues/entry?template=Defect%20report%20from%20user&cc=scottmg@chromium.org&labels=Type-Feature,Pri-2,Area-Internals,Feature-Gamepad) and [Firefox](https://bugzilla.mozilla.org/) eventually.

The [official standard mapping](https://dvcs.w3.org/hg/gamepad/raw-file/default/gamepad.html#remapping) is defined as gi.Schema.StardardSchema and many gamepads follow the same button config.

Because browsers should be mapping gamepads onto the standard mapping, and not every javascript application/game developer, this library will eventually (hopefully) be just a means of supplementing the mapping information with custom mappings, button names/symbols, device icons, and event handling.