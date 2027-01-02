# feel it

**A movies and series app that works with your own Stremio add-ons, made in Arabic first.**

It looks the same on your TV, phone and computer. It comes empty. Add your add-on and you're set.

<img src="pics/home.jpg" alt="The home page" width="100%">

## Download

| Your device | File |
|---|---|
| Android TV, Google TV, TCL, boxes and Android phones | **[tv.apk](https://github.com/nolanyn/feelit/raw/main/tv.apk)**<br>Allow installs from your browser when it asks |
| Windows laptop or PC | **[feelit-windows.exe](https://github.com/nolanyn/feelit/raw/main/feelit-windows.exe)**<br>If you get a blue warning, press More info, then Run anyway |
| Mac, M1 and newer | **[feelit-mac-arm64.dmg](https://github.com/nolanyn/feelit/raw/main/feelit-mac-arm64.dmg)**<br>First Mac version, needs macOS 13 or newer |
| Mac, Intel | **[feelit-mac-intel.dmg](https://github.com/nolanyn/feelit/raw/main/feelit-mac-intel.dmg)**<br>Same as above |
| Linux, 64-bit | **[feelit-linux.AppImage](https://github.com/nolanyn/feelit/raw/main/feelit-linux.AppImage)**<br>Right-click the file, open Properties, let it run as a program, then open it. First Linux version, for Ubuntu 22.04, Mint 21, Debian 12, Fedora 36 or newer |
| LG TVs from 2016, and other webOS TVs like GVC PRO | **[feelit-lg.ipk](https://github.com/nolanyn/feelit/raw/main/feelit-lg.ipk)**<br>You need a computer and developer mode on the TV |
| Samsung TVs from 2017 | **[feelit-samsung.wgt](https://github.com/nolanyn/feelit/raw/main/feelit-samsung.wgt)**<br>You need a computer, and you have to sign the file yourself |

Mac blocks the app the first time. Press Done, go to System Settings, Privacy & Security, scroll down and press Open Anyway. If it says the app is damaged, that's the older file. Delete it and download it again.

On Linux it adds itself to your apps menu, and you can remove it from there with a right-click.

**Already have it?** Update from inside the app.

## Getting started

1. Open the app and paste your add-on link. It ends with `manifest.json`
2. Pick a movie and press play

New to add-ons? Open Guides in the app. Say whether you want it free or fast, and it takes you there one step at a time. When you paste your link, the app tries it and tells you if something is missing.

Have a library in Stremio or Nuvio? You can bring it over once from Settings.

## What it does

| Feature | What you get |
|---|---|
| **Release times** | When the next episode comes out, to the hour and in your time zone, and when a movie does. It tells you once it's out |
| **Pick up anywhere** | Start an episode on the TV and go on from the same minute on your computer or phone |
| **Watch together** | The same movie at the same moment with a friend, each of you at home. They scan a code and join from their browser, with no app and no add-on |
| **Watch offline** | Download a movie or an episode on Android and computers. On a computer you pick the folder |
| **Trailers** | They play inside the app. On older TVs they open in YouTube |
| **Other players** | Rather use VLC, MPC-HC or another player? Pick it once in Settings |
| **TorBox and Real-Debrid** | Paste your key once in Settings and all your add-ons use it. You don't have to have one |
| **Trakt** | Your library, history, ratings and lists, synced both ways |
| **Languages** | Arabic, English, French, Spanish, Portuguese (Portugal and Brazil), German and Turkish |
| **Subtitles** | They show up on their own and line themselves up. You can also fix the timing, save them as a file, and change the font, size, colour and brightness |
| **Ratings** | IMDb and Letterboxd on the poster, with Rotten Tomatoes, Metacritic and others on the movie page |
| **Watchlist** | Type your Letterboxd username and the whole of your watchlist shows up on the home page |
| **Posters and photos** | Tall, square or wide. Change the poster of any movie, and the photo of any actor or director |
| **Device test** | Measures your internet, checks what your device can play, and marks the sources that suit it |
| **Feel it** | Not sure what to watch? Pick a mood and it finds you a movie |
| **Profiles** | Everyone gets their own library and history, with a 4-digit PIN if they want one |
| **Backup** | Move everyone's profile to another device with a code, or keep it all in one file |
| **Skip** | Intros, recaps and end credits, anime included. A button shows up and it's up to you, once you turn it on in Settings |
| **Anime** | Browse by kind, studio and season, once you turn it on in Settings |
| **Content notes** | When a movie starts you see what's in it, like violence or language, then it goes away |
| **Type from your phone** | Scan the code on the TV and type there instead of using the remote |
| **No subscription** | Torrent sources from your add-ons play right in the app on Android, Windows, Mac and Linux, once you turn them on |
| **Swipe** | On a phone, swipe up and down for brightness and sound, and sideways to move through the film |
| **Your look** | Colors, fonts and the order of the home page are up to you |

<table>
<tr>
<td><img src="pics/times.jpg" alt="Release times"><br>Release times (sample dates)</td>
<td><img src="pics/first.jpg" alt="The first screen"><br>The first screen</td>
</tr>
<tr>
<td width="50%"><img src="pics/who.jpg" alt="Choosing a profile"><br>Everyone has a profile</td>
<td width="50%"><img src="pics/film.jpg" alt="A movie page"><br>The movie page</td>
</tr>
<tr>
<td><img src="pics/subtitles.jpg" alt="Subtitles while watching"><br>Subtitles you can fix as you watch</td>
<td><img src="pics/feel.jpg" alt="Picking a mood"><br>Pick a mood</td>
</tr>
</table>

<img src="pics/phone.jpg" alt="feel it on a phone" width="100%">

## Privacy

There's no account to make and we don't run a server. Your library and settings stay on your device.

The app talks to your add-ons, and to these:

| For | It uses |
|---|---|
| Movie info and pictures | TMDB, Cinemeta, Metahub, TVmaze, Wikipedia and Wikidata |
| Release times | TMDB for the day and Trakt for the hour |
| Watching together, and picking up on another device | Free public message servers (EMQX, HiveMQ, Eclipse, Mosquitto). All that goes through them is what you're watching and where you are in it, encrypted with your code. Off until you make a code |
| A friend joining from a browser | The movie goes straight from your device to theirs. Google and Cloudflare help the two devices find each other and never see it |
| Your debrid account | TorBox or Real-Debrid, if you add a key. The key stays on your device |
| Trakt | Your own account, if you link it |
| Device test | Cloudflare, only when you run it |
| Ratings | IMDb through Cinemeta, Letterboxd and Trakt |
| Your Letterboxd watchlist | Letterboxd, if you type your username |
| Subtitles | Your add-ons and SubSense |
| Content notes | Tiffara, only for the movie you're playing, and you can turn it off |
| Skipping | TheIntroDB, IntroDB and AniSkip, with AniList and arm.haglund.dev for anime episode numbers, if you turn it on |
| Profile pictures | Wallhaven and Steam, when you're choosing one |
| Trailers and the how-to clip | YouTube, when you open one |
| Bringing your library over | Stremio or Nuvio, if you ask for it |
| Updates | GitHub |

If you play a torrent source, your device connects to other people's devices and they can see your IP address. It's off until you turn it on, and the app tells you this first. Nothing is uploaded from your device.

## Credits

- Player: [mpv](https://mpv.io), [FFmpeg](https://ffmpeg.org), [Electron](https://www.electronjs.org), [ffmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm) and [AndroidX Media3](https://github.com/androidx/media), with the subtitle reader from [NuvioWeb](https://nuvio.tv)
- Intro times: TheIntroDB and IntroDB
- Fonts: Thmanyah (© Thmanyah), plus IBM Plex, Tajawal, Cairo, Almarai and others. For Latin subtitles: Jost, Montserrat, EB Garamond, Cormorant Garamond and Spectral, all under the [SIL Open Font License](https://openfontlicense.org)
- Extra series posters: [TVmaze](https://www.tvmaze.com), CC BY-SA
- Icons: [Lucide](https://lucide.dev)
- The screenshots show Tears of Steel and Big Buck Bunny, © Blender Foundation, CC BY, along with some old silent films

This product uses the TMDB API but is not endorsed or certified by TMDB.
feel it uses Trakt but is not endorsed or certified by Trakt.

## License

GPL-3.0. The source code is available to anyone who asks. You'll find all the licenses inside the app, on the About page.

The app has no movies in it. What you watch comes from the add-ons you add. Not affiliated with Stremio.

Found a bug or want something added? Message me on [X](https://x.com/9fihli).
