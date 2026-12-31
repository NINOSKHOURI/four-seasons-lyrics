# Four Seasons Lyrics

A live wallpaper for [Wallpaper Engine](https://www.wallpaperengine.io/) that turns the song you are playing into a journey through the year.

![Preview](wallpaper/preview.jpg)

Every song is split into four movements. In spring the words grow and leave as petals, in summer they burn, in autumn the wind takes them, and in winter they freeze and shatter. The bass drives the movement, and lines that repeat most often take over the whole screen in the colour of the album cover.

## Install

1. Download this repository (**Code → Download ZIP**) and unpack it.
2. Open Wallpaper Engine → **Wallpaper Editor** → **Create Wallpaper** and choose `wallpaper/index.html`.
3. Play a song in Spotify or any other player that shows up in the Windows media overlay.

*Media integration support* must be on in Wallpaper Engine (Settings → General). It is on by default.

## Where the lyrics come from

This project contains **no lyrics**. While a song plays, its title and artist are sent to [LRCLIB](https://lrclib.net/) and, if nothing is found there, to [lyrics.ovh](https://lyrics.ovh/). Results are shown live and never saved to disk.

- Lyrics without timestamps are spread across the song by line length, so they are only roughly in sync.
- If no lyrics exist, the cover dances to the music instead.
- Some players do not report the position in the song. Lyrics then start from zero when the track changes.

## Settings

| Setting | Options |
|---|---|
| Season names | English, Deutsch |

## Companion wallpaper: Four Seasons Visualizer

The `visualizer/` folder holds a second wallpaper for the screens next to the lyrics one. It shows **no lyrics** and sends nothing to the internet. Two scenes you can switch between in Wallpaper Engine:

- **Dancing cover** — the album cover of the playing song breaks into 1800 splinters that move to the bass. Spring forms a butterfly, summer rising sound pillars, autumn a tornado, winter a snowflake.
- **Valley flight** — a flight through a valley whose mountains are raised by the music, with the sun or moon crossing the sky as the song plays.

Both travel through spring, summer, autumn and winter like the lyrics wallpaper. If the player reports no cover, a generic four-season placeholder is shown instead.

## Deutsch

Live-Hintergrund für Wallpaper Engine: Jeder Song läuft einmal durch Frühling, Sommer, Herbst und Winter, und der Text blüht, brennt, verweht und gefriert im Takt. Songtexte sind nicht enthalten, sie werden beim Abspielen live geladen. Dafür gehen Titel und Künstler an LRCLIB und, falls dort nichts ist, an lyrics.ovh.
