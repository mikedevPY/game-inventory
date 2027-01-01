# game-inventory
Game inventory with statistics of ownership by platform, genre, achievements 

First of all, i really appreciate your support whether you give it a star or not, this is my first project vibe-coded with Claude, there are things that will be: either misplaced or out of taste of some. This is why i leave the project open so you can modify it by yourself to your own personal preference. I am a gamer and this is a simple and useful tool that i really would have liked to have for free in my time back in the day, and now that i am able to i would like to share it with you all, because at the end of the day, we like to see our games in one place and brag to our friends the amount of achievements we have :D 

All the data will be stored within a .csv file that you can export outside your device and keep it with you. 

If you wish you can modify the project, enhance it and share it with people who you believe it will be useful to, if you ever share it, be so kind to remember to mention my authorship with vibe-coding.

The website will run locally on your own computer, there is no connection to anywhere, but since it has been vibe-coded, i would suggest you to go through your antivirus, anti-malware or anti-anything just in case anyway and if you find it, please let the community know and if you are able to fix it, feel free to do so and share it with the community what you have found.

Thank you!

## Screenshots

### Statistics

![Statistics: games per platform, per genre and per launcher, finished games, achievements and game owning tendency](screenshots/statistics.png)

### Inventory

![Inventory: the list of games with finished and 100% achievements tick boxes](screenshots/inventory.png)

## What it does

- Add games with a title, platform, genre and, for PC games, a launcher
- Tick off the games you have finished and the ones at 100% achievements
- Sort from A to Z, Z to A, by genre or by platform, or search
- Keep a separate watchlist that doesn't count in the statistics
- See a history of the games that left your watchlist, marked as in your inventory or deleted
- See charts of games per platform, games per genre, finished games, achievements and your game owning tendency
- Keep everything in one `.csv` file on your own computer, and import others into it
- Switch between light and dark mode

## Use it

Download `index.html` (or the whole project with **Code**, then **Download ZIP**) and open it in Chrome or Edge. There is nothing to install or build.

## Publish it with GitHub Pages

1. In the repository, open **Settings**, then **Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Choose the `main` branch and the `/ (root)` folder, then save.

GitHub shows the site's address on that page once it is ready.

## Where your games are kept

In a `.csv` file on your computer, and nowhere else. Nothing is uploaded, and the page is blocked from sending data anywhere. Each visitor opens their own file.

| Browser | How saving works |
| --- | --- |
| Chrome or Edge on a computer | Every change is written straight into the open file |
| Firefox, Safari, and most phones | The page works on the file you opened. Use **Save .csv file** to download the changed list, and open that newest copy next time |

The browser itself only remembers your light or dark choice, the sort order, the open tab and, in Chrome and Edge, which file was open last.

You can edit the file in a spreadsheet too. Extra columns are kept. Close it there before changing games on the page, because Excel locks open files. `.gitignore` keeps `.csv` files out of the repository, so your list isn't shared by accident.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole site: page, styles and code |
| `screenshots/` | The pictures on this page |
| `.gitignore` | Keeps `.csv` game lists out of the repository |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

The only thing loaded from elsewhere is the Rethink Sans font from Google Fonts. Without it, the site uses your system font.
