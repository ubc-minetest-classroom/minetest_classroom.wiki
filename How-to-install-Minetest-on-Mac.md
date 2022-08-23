1. Make sure you have Homebrew installed (https://brew.sh/).
2. Enter `brew install minetest` into the terminal.
3. Once the game is finished installing: 
- It may give you instructions including a file path you will need to paste into the terminal to open the game (this seems to only happen on some Macs, and should look something like `/usr/local/opt/minetest/minetest.app/Contents/MacOS/minetest` or `/opt/homebrew/opt/minetest/minetest.app/Contents/MacOS/minetest`). If so, save this path or (recommended) create a shortcut command in the terminal so that you can just open the game by entering `minetest`. 
- If you do not get any file path or instructions once installing is complete, you should be able to run the game using `minetest`. 
- If neither of the above options work, remove Minetest using `brew remove minetest`, reinstall it using `brew install --build-from-source --HEAD minetest`, and try again.
4. To access the minetest folder (in order to add/edit mods, worlds, etc.), open Minetest, go to the "About" tab, and click "Open User Data Directory".