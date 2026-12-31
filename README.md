# Four Seasons Lyrics

A live wallpaper for [Wallpaper Engine](https://www.wallpaperengine.io/) that turns the song you are playing into a live edit you can sing along to.

![Preview](wallpaper/preview.jpg)

- **Every line is a composition.** The words of a line hit one by one, each with its own impact. The key word is huge and sits right inside the sentence, and it knocks the other words away. A camera flies from line to line.
- **Sing along.** Words that are still to come are already visible as outlines, and dots count you in after a break.
- **The picture shows what is sung.** Eyes, fire, moon, money, city, rain: more than 60 motifs in many languages, in the colours of the song. Lines without one get the album cover, cut to the beat.
- **A world for every line.** Lyrics, title, genre and cover decide between love, night, rain, ocean, city, party, gold, fury, spring, summer, autumn and winter.
- **Pause** brakes the picture like a tape. The colour drains and the words orbit the pause sign until you press play.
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
| Frame rate | 60 FPS (default), 120, 30, or the limit set in Wallpaper Engine |

The settings panel follows the language of Wallpaper Engine. If shaking and flashing images bother you, choose **Calm**.

## If the lyrics stand still or show the wrong song

- Wallpaper Engine pauses wallpapers while another window is in front, depending on your settings. Set *Settings → Performance → Other application focused* and *maximized* to **Keep running**.
- Only music apps count. The wallpaper ignores everything that reports no album, which is how it tells Spotify from videos on YouTube or TikTok. While a video is playing, the current song keeps running on its own clock. A music player that sends no album name is ignored too.

## Where the lyrics come from

This project contains **no lyrics**. While a song plays, its title and artist are sent to [LRCLIB](https://lrclib.net/) and, if nothing is found there, to [lyrics.ovh](https://lyrics.ovh/). Results are shown live and never saved to disk.

- Most lyrics are timed per line, so the timing of single words is estimated.
- Lyrics without timestamps are spread across the song by line length, so they are only roughly in sync.
- If no lyrics exist, the edit runs without text.
- Some players do not report the position in the song. Lyrics then start from zero when the track changes.

## Companion wallpaper: Four Seasons Visualizer

The `visualizer/` folder holds a second wallpaper for the screens next to the lyrics one. It shows **no lyrics** and sends nothing to the internet. Two scenes you can switch between in Wallpaper Engine:

- **Dancing cover** — the album cover of the playing song breaks into 1800 splinters that move to the bass. Spring forms a butterfly, summer rising sound pillars, autumn a tornado, winter a snowflake.
- **Valley flight** — a flight through a valley whose mountains are raised by the music, with the sun or moon crossing the sky as the song plays.

Both travel through spring, summer, autumn and winter like the lyrics wallpaper. If the player reports no cover, a generic four-season placeholder is shown instead.
