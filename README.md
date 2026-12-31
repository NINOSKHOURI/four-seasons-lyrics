# Four Seasons Lyrics

A live wallpaper for [Wallpaper Engine](https://www.wallpaperengine.io/) that turns the song you are playing into a live edit you can sing along to.

![Preview](wallpaper/preview.jpg)

- **Cut to the beat.** The album cover is the footage. It is zoomed, mirrored, sliced and cut on the kick, calmer in the verses and harder in the chorus.
- **Sing along.** The current line stays in one place and fills in word by word. The next line is already visible below it, and dots count you in after a break.
- **Key words hit.** The most important word of a line slams onto the screen for a moment. It is picked from the title, the song's theme, repeated words and stressed endings.
- **A world for every song.** Title, lyrics, genre and cover decide between love, night, rain, ocean, city, party, gold, fury, spring, summer, autumn and winter.
- **Song changes** shatter the old picture and introduce the new song with its cover and title.

## Install

Subscribe on the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3866905630), or install it by hand:

1. Download this repository (**Code → Download ZIP**) and unpack it.
2. Open Wallpaper Engine → **Wallpaper Editor** → **Create Wallpaper** and choose `wallpaper/index.html`.
3. Play a song in Spotify or any other player that shows up in the Windows media overlay.

*Media integration support* must be on in Wallpaper Engine (Settings → General). It is on by default.

## Settings

| Setting | Options |
|---|---|
| Language on screen | English (default), Deutsch, Русский, Magyar, Español, Français, Italiano, Português, Polski, Türkçe, Українська, Nederlands |
| Theme | Automatic, or one of the twelve worlds |
| Edit effects | Calm, Edit, Insane |
| Highlight key words | Off, Normal, Strong |
| Tint with cover colour | On, Off |
| Lyrics timing | −3 to +3 seconds |

The settings panel follows the language of Wallpaper Engine. If shaking and flashing images bother you, choose **Calm**.

## Where the lyrics come from

This project contains **no lyrics**. While a song plays, its title and artist are sent to [LRCLIB](https://lrclib.net/) and, if nothing is found there, to [lyrics.ovh](https://lyrics.ovh/). Results are shown live and never saved to disk.

- Most lyrics are timed per line, so the timing of single words is estimated.
- Lyrics without timestamps are spread across the song by line length, so they are only roughly in sync.
- If no lyrics exist, the edit runs without text.
- Some players do not report the position in the song. Lyrics then start from zero when the track changes.
