[How to get the Steam Deck UI on Windows/any Linux OS!](https://www.reddit.com/r/SteamDeck/comments/t57l4t/how_to_get_the_steam_deck_ui_on_windowsany_linux/)
Windows:

Open the folder C:\Program Files (x86)\Steam\package\

Create a file simply named beta if it isn't already there and replace all of its content with this text: steampal_stable_9a24a2bf68596b860cb6710d9ea307a76c29a04d

Then on a link to Steam (for example on your Desktop) right click, go to Properties and add this to the "Target:" text field: -gamepadui (make sure there's a space before the -)

Linux:

Open the folder ~/.steam/steam/package

Create a file simply named beta if it isn't already there and replace all of its content with this text: steampal_stable_9a24a2bf68596b860cb6710d9ea307a76c29a04d

Then run steam with the argument -gamepadui