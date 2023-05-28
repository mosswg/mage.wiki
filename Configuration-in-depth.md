# Intro
The configuration is done over usb serial at 115200 baud. Typically, a command is sent to the keyboard and no response is expected. Currently, the only exception is 'fetch' which expects the configuration as a response. All commands are indicated by a four or three plus state magic. For example, change is "CHNG". Each command then has the possibility to have arguments. For example, the change command then sends state, column, row, and key all in binary. Other than the magic, all data should be in binary.

# Send config
The magic to send a config is "CFG + state". For example, to send the normal state, "CFG\1" is sent. This is bound checked, so sending "CFG\4" for example would send an error message over serial and not modify the config.

# Change config
### TODO

# Save config
The magic to save is "SAVE". This takes no arguments and saves the entire config to flash.

# Restore config
The magic to restore is "RSTR". This takes no arguments and copies the flash config to the current config.

# Fetch
The magic for fetch is "FCH + state". This takes no additional arguments, and the mage responds with the config of the state. The mage sleeps for 5ms before sending a response to allow time for the received to start reading. Without this delay, the configurator can sometimes miss the beginning of the config.