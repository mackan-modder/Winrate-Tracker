# Winrate Tracker

This mod <cg>tracks winrate</c> using your recent runs and your uses it to calculate your <cy>time to get 100%</c> from 0. 

The <cg>winrate</c> gets presented with text labels in the bottom left corner. 

Three main labels are implemented in the mod:
- <cp>Winrate.</c> Your winrate from 0.
- <cp>Winrate now.</c> Your winrate from your current percentage.
- <cp>Time for 100%</c>. The <cy>estimated time</c> to beat the beat the level from 0.

In the settings you can choose which labels to display. These labels lets you track your consistency as you play. More labels may be added in the future!

The <cp>Winrate</c> and <cp>Time for 100%</c> can also be found in the menu located in the pause menu and level page.

Extra labels include: 
- <cp>Run Rarity</c>. Says how <cy>rare</c> your current run is. The inverse of <cr>Winrate now.</c>

Keybinds include:
- Pausing/unpausing tracking of runs
- A keybind that allows resets midrun while also counting the run for winrate

There is support for linking levels together using the menu with a percentage sign on the level page.

The <cg>winrate</c> gets updated with a Exponential Moving Average(EMA) algorithm and will lag behind your "true" <cg>winrate</c> as you improve on the level. (You can change how fast your winrate changes by adjusting Alpha in the settings).

When playing from a startposition or checkpoint, I've added a safezone where winrate doesn't get updated for 1.2 seconds(you can change this in the settings).

<cy>Disclaimer! The creation of this mod has been streamed/recorded on my youtube channel: [Here is a link to the playlist! Come check it out if you'd like.](https://www.youtube.com/playlist?list=PLPUCtOoQdh8BEpDWf24AqSjPZfKtrFoCi)</c>

Special thanks to: 
- Death Tracker
- Playtime Tracker
for inspiration and cross referencing how to do stuff(menus scared me a lot).

Also
- @Davinchik3
- Alva 
for joining me on the stream!