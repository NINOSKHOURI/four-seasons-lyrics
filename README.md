# Four Seasons Lyrics

A live wallpaper for [Wallpaper Engine](https://www.wallpaperengine.io/) that turns the song you are playing into a live edit you can sing along to.

![Preview](wallpaper/preview.gif)

- **Every line is a composition.** The words of a line hit one by one, each with its own impact. The key word is huge and sits right inside the sentence, and it knocks the other words away. A camera flies from line to line.
- **On the beat.** The wallpaper works out the tempo of the music and predicts the next beats, so words, cuts and camera hits land on them.
- **Sing along.** Words that are still to come are already visible as outlines, and dots count you in after a break.
- **The picture shows what is sung.** Almost 50 moving scenes (a burning forest, a highway at night, a black hole, an eye, a club) and more than 60 smaller motifs, chosen by words in many languages and tinted in the colours of the song. A line without a clear word keeps the scene of its neighbour or gets one that fits the rest of the song.
- **Words act out their meaning.** Fire burns, frozen words grow icicles, falling words fall.
- **A world for every line.** Lyrics, title, genre and cover decide between love, night, rain, ocean, city, party, gold, fury, spring, summer, autumn and winter.
- **Pause** turns the last picture into a blurred photo. It stays sharp only inside a large glass pause sign, and a ring around it shows how far the song has played.
- **Live translation.** Choose a language and every line gets a subtitle that fills up while it is sung.
- **What the song is about.** The first long break shows the line that comes back most often, small and only once per song.
- **Nothing playing?** Then the screen turns dark and calm: hills, mist and a moon, without neon. Eight other choices, your own picture included, are in the settings. A song that stays paused for five minutes counts as nothing playing.
- **Song changes** shatter the old picture. The new title appears briefly in small type.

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
| Live translation | Off (default), or one of the twelve languages |
| E-mail for MyMemory | Optional, raises the daily limit |
| Show what the song is about | On, Off |
| Theme | Automatic, or one of the twelve worlds |
| Background while no song is playing | Dark and calm (default), mountains, sea, clouds, wolf, Earth, black hole, plain black, own picture |
| Edit effects | Calm, Edit, Insane |
| Highlight key words | Off, Normal, Strong |
| Tint with cover colour | On, Off |
| Lyrics timing | −3 to +3 seconds |
| Own colour | Black = automatic. Any other colour replaces the song colours everywhere |
| Text size, background brightness | 60–120 %, 30–130 % |
| Flashes, particles, song title and cover | On, Off |
| Frame rate | 60 FPS (default), 120, 30, or the limit set in Wallpaper Engine |

The settings panel follows the language of Wallpaper Engine. Every change takes effect at once. If shaking and flashing images bother you, choose **Calm** and turn **Flashes** off.

## If the lyrics stand still or show the wrong song

- Wallpaper Engine pauses wallpapers while another window is in front, depending on your settings. Set *Settings → Performance → Other application focused* and *maximized* to **Keep running**. Leave *fullscreen* on **Pause** or **Stop** so that games get the full power of the computer. A wallpaper cannot change these settings itself.
- Windows reports only one player at a time to Wallpaper Engine. If a browser video is the current one, Spotify stays invisible even while it plays. Close the video tab, or block the browser in *Settings → Media integration → Media blocklist*.
- Only music apps count. The wallpaper ignores everything that reports no album, which is how it tells Spotify from videos on YouTube or TikTok. While a video is playing, the current song keeps running on its own clock. A music player that sends no album name is ignored too.

## Where the lyrics come from

This project contains **no lyrics**. While a song plays, its title and artist are sent to [LRCLIB](https://lrclib.net/) and, if nothing is found there, to [lyrics.ovh](https://lyrics.ovh/). Results are shown live and never saved to disk.

With **Live translation** on, the lines of the playing song are also sent to [MyMemory](https://mymemory.translated.net/), together with your e-mail address if you entered one. Nothing is sent while it is off. MyMemory is free for about 5000 characters a day, enough for roughly three to five songs; with an e-mail address the limit is about ten times higher. The translation is made by a machine. The card about the song is worked out on your computer from words and repetitions, not by an AI.

- Most lyrics are timed per line, so the timing of single words is estimated from syllables and the pace of the song. A word may land up to 0.13 seconds early to hit an audible beat.
- Lyrics without timestamps are spread across the song by line length, so they are only roughly in sync.
- If no lyrics exist, the edit runs without text.
- Some players do not report the position in the song. Lyrics then start from zero when the track changes.

## Companion wallpaper: Four Seasons Visualizer

The `visualizer/` folder holds a second wallpaper for the screens next to the lyrics one. It shows **no lyrics** and sends nothing to the internet. Two scenes you can switch between in Wallpaper Engine:

- **Dancing cover** — the album cover of the playing song breaks into 1800 splinters that move to the bass. Spring forms a butterfly, summer rising sound pillars, autumn a tornado, winter a snowflake.
- **Valley flight** — a flight through a valley whose mountains are raised by the music, with the sun or moon crossing the sky as the song plays.

Both travel through spring, summer, autumn and winter like the lyrics wallpaper. If the player reports no cover, a generic four-season placeholder is shown instead.
