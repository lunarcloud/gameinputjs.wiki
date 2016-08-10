# Setup
## GameInput.debug
Boolean, set to true for debug messages in the javascript console.
## GameInput.handleKeyboard
Boolean, set to false if you don't want GameInput JS to handle keyboard binding.
This is useful if your game is a First-Person Shooter, which requires a particular standard keyboard and mouse setup not supported by this library.
## GameInput.onReshufflePlayers(function)
Function to run when gamepads are disconnected/connected
This is useful for triggering game pauses when the controllers are plugged or unplugged.
## GameInput.initialGamePadSetup()
Reruns the detection and will trigger the ReshufflePlayers event
## gi.Type.Keyboard.\[setQWERTY / setDvorak\]()
switches the keyboard layout used. Currently only QWERTY and Dvorak are supported.
## GameInput.\[onButtonDown / onButtonUp\](function(playerIndex, schemaName))
Function to run on button events, returns the player and button triggered.
## GameInput.getPlayer(#).\[onButtonDown / onButtonUp\](button, function)
More specific event setup where you must know the player index and the button (schemaName) you're triggering on.
## GameInput.stopUpdateLoop() with GameInput.update()
You may stop the automatic update loop and manually call update within your game logic's loops.
