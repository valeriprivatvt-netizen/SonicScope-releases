# Wavevanta Basic

A free hi-res audio player for Windows and Linux, with tools for your music collection.

**[⬇ Download the latest version](../../releases/latest)** · Windows 10/11 and Linux x86_64 · English, Deutsch, Русский, Français

*Deutsch und Русский: see below.*

## Highlights

- **Bit-perfect hi-res playback:** PCM up to 768 kHz and native DSD, gapless. The DAC gets the file's own rate whenever it accepts it.
- **Sound as true to the recording as your DAC allows:** WASAPI Exclusive (Windows) or a direct ALSA hw device (Linux) bypasses the system mixer, so no other program and no system setting changes the sound. With **Bit-Perfect Output** the file's samples reach the DAC exactly as they are stored, and the Player shows whether the running track really plays bit-perfect. If something has to change, it is done as gently as possible: resampling only when the DAC cannot take the file's rate, with soxr at its highest quality and to the rate that loses least (44.1 kHz goes up to 48 kHz rather than down). The sound path can run in 64-bit floating point. DSD goes to the DAC as native DSD (DoP), without conversion to PCM.
- **Your sound, never in your files:** 16-band parametric EQ, room correction, crossfeed, bass boost and sound profiles per output device. Everything acts on playback only.
- **Know your files:** Track Analysis gives LUFS, DR and true peak, and an ABX blind test of two tracks tells whether you really hear a difference.
- **Tools for the collection:** Library, cue sheet editor, a two-pane file manager and internet radio with recording.

## What's inside

### Player
![Wavevanta Basic: Player tab with the Sound menu and the Mini Player](images/player.jpg)

- **Playback:** PCM up to 768 kHz, native DSD (DoP up to DSD256 where the DAC allows it), bit-exact 32-bit output, gapless, through WASAPI Exclusive on Windows or an ALSA hw device on Linux. Resampling (soxr, highest quality) only when the device needs it, to the rate that loses least.
- **Discs:** audio CDs straight from the drive, and the audio of music DVDs.
- **Playlists:** several playlists as tabs, smart playlists, queue, shuffle by album, crossfade, A-B loop, bookmarks, resume per track and sleep timer. The Source column shows the real codec, such as ⚠ MP3 in .flac. Mini player and media keys.
- **Sound:** gain, balance, Normalize (ReplayGain or EBU R128, by track, album or auto), bass boost, loudness compensation, limiter, stereo widening, headphone crossfeed, speed 50–200 % and FIR room correction. Sound profiles per output device, EQ per album.
- **Displays:** peak/RMS bars or VU needles, live LUFS and DR, spectrum and synchronized lyrics. Also listening statistics, release info from MusicBrainz, Discogs and Wikipedia, and scrobbling to ListenBrainz and Last.fm (off until you enable it).
- **Analysis:** Track Analysis (true peak, LUFS, loudness range, DR, noise floor, phase per band, clipping, lossy lowpass check) and an ABX blind test of two tracks.

### Parametric EQ
![Wavevanta Basic: Parametric EQ tab with 16 bands, the combined response over the spectrum and the Phase menu](images/parametric-eq.jpg)

16 bands, each set freely: type (bell, low or high shelf, high-pass, low-pass, notch, band-pass), frequency from 10 Hz, gain ±14 dB and Q 0.1–20. Type the values or drag a band's marker on the plot (Shift for fine steps, mouse wheel for Q).

- **Two modes:** *Simple* with three knobs (Tilt, Bass, Treble) to get started, *Advanced* with all 16 bands. The Simple curve carries over into Advanced for fine-tuning.
- **Three phase modes:** *zero-phase*, *minimum-phase* (like an analog EQ, the ringing comes after the transient, the best choice for vinyl rips with clicks) and *linear-phase (FIR)*.
- **What you really hear:** neighbouring bands overlap, so the bold curve and the *Delivers* column show the sum of all bands at every frequency, not only what each band is set to.
- **Left and right apart:** any band can get its own gain for the right channel, for an unequal room or ears.
- **Per band:** switch it off without losing its settings, or solo it to hear only that band.
- **Aim, don't guess:** *Show spectrum* draws a track's spectrum behind the curve, so a cut lands on the resonance you can see.
- **Same sound at every rate:** the bands follow their analog models, so a curve sounds the same at 44.1 kHz and at 352.8 kHz.
- **Presets and exchange:** built-in genre and vinyl curves, your own presets with a preview before loading, and import and export as JSON or as an **Equalizer APO / REW** filter list, for example from a room measurement or a headphone curve from AutoEQ.
- **Compare fairly:** undo, redo and a history of every step. Ctrl+Shift+E switches the EQ off and on from anywhere for an A/B comparison, and the Player's *EQ Level Compensation* measures how much louder the EQ makes a track, so the louder side does not simply win.
- **Only where it should:** the EQ acts on playback only, never on your files. A band at 0 dB costs nothing, and native DSD (DoP) passes it untouched.

### Radio
![Wavevanta Basic: Radio tab with the Real Quality check, VU meters and My Stations](images/radio.jpg)

MP3, AAC/HE-AAC, Ogg Vorbis, Ogg Opus and lossless FLAC streams, also over HLS and MPEG-DASH. 281 stations from 52 countries are built in, and about 60,000 more can be searched at radio-browser.info. A Real Quality check shows where a stream's highs really end, and a leveller brings every station to the same loudness. Recording (also back to the start of the current title) keeps the stream as it is, without re-encoding. Recordings can also be scheduled.

### Playlist Editor
![Wavevanta Basic: Playlist Editor with 38 tracks and the CUE Sheet Entries window](images/playlist-editor.jpg)

Creates and edits cue sheets, finds tracks from silence or by ear and takes over titles from MusicBrainz, Discogs and Wikipedia. It splits a recording into track files and writes tags without re-encoding.

### Library
![Wavevanta Basic: Library in the cover grid with the Quick view list](images/library.jpg)

A database of your music folders with a search language, for example `artist:"miles davis" year:1955..1965 rate>=176400 lossy:no`. It has saved searches, quick views, and list, cover and tree views. Ratings and tags live in the database, and it never writes to your audio files. It also finds duplicates, missing files and missing covers.

### File Manager
![Wavevanta Basic: File Manager with two panes, audio columns and the Tools menu](images/file-manager.jpg)

Two panes with tabs and safe copying. It compares folders and shows audio columns (length, "FLAC 24/192"). It renames from tags, unpacks archives and finds files by tags, rate or format. It checks files (FLAC/WavPack checksums, damaged MP3 or WAV), whole albums, and duplicates by audio content. It writes ReplayGain tags, embeds covers, and connects to FTP/SFTP and network shares.

## Formats

| | |
|---|---|
| Playback | WAV, RF64, Wave64, FLAC, AIFF, WavPack, DSD (.dsf/.dff), ALAC, MP3, Ogg Vorbis, Opus, CAF; AAC with ffmpeg |
| Discs | Audio CD, audio of DVD-Video (with ffmpeg 7 or later) |
| Radio | MP3/MP2, AAC/HE-AAC, Ogg Vorbis, Ogg Opus, FLAC/Ogg FLAC; HLS, MPEG-DASH |
| Playlists | M3U/M3U8, CUE, PLS |

The interface is in English, German, Russian and French (**View ▸ Language**). **Help ▸ Guide** (F1) explains every tab.

## ⚠️ Windows: "Windows protected your PC" / "Der Computer wurde geschützt"

Wavevanta Basic is free software and is **not** shipped with a paid code-signing
certificate, so Windows may show a SmartScreen warning or block the file on
first run. **This does not mean the file is malware** — Windows simply does
not recognize it yet.

**English**
- **SmartScreen dialog:** click *More info* → *Run anyway*.
- **File blocked:** right-click the downloaded **ZIP** → *Properties* →
  bottom, under *Security*, tick *Unblock* → *OK*. Then extract and run.
- **Smart App Control:** if active, it can only be turned off system-wide
  (Windows Security → App & browser control → Smart App Control). Affects only
  freshly set-up Windows 11 systems.

**Deutsch**
- **SmartScreen-Fenster:** auf *Weitere Informationen* → *Trotzdem ausführen*.
- **Datei blockiert:** Rechtsklick auf die heruntergeladene **ZIP** →
  *Eigenschaften* → unten bei *Sicherheit* den Haken *Zulassen* setzen → *OK*.
  Danach entpacken und starten.
- **Smart App Control:** lässt sich nur systemweit abschalten (Windows-
  Sicherheit → App- & Browsersteuerung → Smart App Control). Betrifft nur neu
  eingerichtete Windows-11-Systeme.

**Русский**
- **Окно SmartScreen:** нажмите *Подробнее* → *Выполнить в любом случае*.
- **Файл заблокирован:** правый клик по скачанному **ZIP** → *Свойства* →
  внизу в разделе *Безопасность* установите флажок *Разблокировать* → *ОК*.
  Затем распакуйте и запустите.
- **Smart App Control:** отключается только для всей системы (Безопасность
  Windows → Управление приложениями и браузером → Smart App Control).
  Затрагивает только недавно установленные системы Windows 11.

> **Tip / Tipp / Совет:** Unblock the **ZIP** *before* extracting — then all
> extracted files inherit the permission and the app starts without further
> warnings.

## Download and start

Pick a file from the [latest release](../../releases/latest):

| System | File | How to start |
|---|---|---|
| Windows 10/11, 64-bit | `WavevantaBasic_x-y-z.zip` | Unpack it anywhere and double-click `WavevantaBasic.exe`. Nothing is installed. |
| Linux x86_64, any distribution | `WavevantaBasic-x.y.z-linux-x86_64.tar.gz` | Unpack it and start `WavevantaBasic` in that folder. |
| Debian / Ubuntu | `wavevanta-basic_x.y.z_amd64.deb` | `sudo apt install ./wavevanta-basic_x.y.z_amd64.deb` |
| Linux, single file | `wavevanta-basic-x.y.z-x86_64.AppImage` | `chmod +x` it, then run it. |

- **Linux** also needs `libportaudio2` (sound output) and `libwavpack1` (WavPack and DSD).
- Each release lists the **SHA-256** checksum of every file, so you can check your download.

## Settings and your data

- **Where:** with the `.zip` and `.tar.gz`, in the `configs` folder beside `WavevantaBasic.exe` (Linux: `WavevantaBasic`), so program and settings stay together and can be copied to another computer. With the `.deb` and AppImage, in `~/.vinyl_noise_reduction`. If Wavevanta cannot write into its own folder (for example under `C:\Program Files`), it uses `C:\Users\<name>\.vinyl_noise_reduction` instead. **File Manager ▸ ★ (Ctrl+D) ▸ Places ▸ This app's settings folder** opens it.
- **What:** settings, playlists, history and bookmarks, sound profiles, your EQ presets and radio stations, and the Library database with ratings and play counts. Your audio files are never stored there.
- **Updating (.zip, .tar.gz):** unpack the new version into a new folder, close Wavevanta and copy the old `configs` folder into the new one, replacing the files. Do not unpack over the old folder, or your own EQ presets will be overwritten. With the `.deb` and AppImage there is nothing to do.
- **Backup:** close Wavevanta, then copy the settings folder.
- **Start over:** **Help ▸ Reset Local Data…** clears everything the app remembers (presets and language are kept, your audio files are not touched).

## Licence

Wavevanta Basic is free for personal, non-commercial use. You may pass it on free of charge, as long as the copy is complete and unchanged. The full terms are in [LICENSE](LICENSE).

The open-source components it contains are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), with their licence texts in [licenses](licenses). Every download includes both. The source code of Wavevanta itself is not published.

## Problems and questions

Please open an [issue](../../issues). Say which version and system you use, and what you did before the problem appeared.

---

## Deutsch

Wavevanta Basic ist ein kostenloser Hi-Res-Audioplayer für Windows und Linux, mit Werkzeugen für die eigene Musiksammlung: Player (bis 768 kHz, natives DSD, bit-perfekt), parametrischer EQ, Internetradio mit Aufnahme, Cue-Sheet-Editor, Bibliothek und Dateimanager. Die Oberfläche gibt es auf Deutsch (**Ansicht ▸ Sprache**).

**[⬇ Neueste Version herunterladen](../../releases/latest)**

- **Windows:** die `.zip` entpacken und `WavevantaBasic.exe` starten. Es wird nichts installiert. Meldet Windows „Der Computer wurde durch Windows geschützt“, auf **Weitere Informationen → Trotzdem ausführen** klicken. Das Programm ist nicht signiert.
- **Linux:** `.tar.gz`, `.deb` oder AppImage, wie in der Tabelle oben. Zusätzlich werden `libportaudio2` und `libwavpack1` gebraucht.
- **Einstellungen:** im Ordner `configs` neben `WavevantaBasic.exe`, beim `.deb` und AppImage in `~/.vinyl_noise_reduction`. Darf Wavevanta nicht in seinen Ordner schreiben (etwa unter `C:\Program Files`), landen sie in `C:\Users\<Name>\.vinyl_noise_reduction`.
- **Update:** die neue Version in einen neuen Ordner entpacken, Wavevanta schließen und den Ordner `configs` aus dem alten Programmordner in den neuen kopieren. Nicht über den alten Ordner entpacken, sonst werden Ihre eigenen EQ-Presets überschrieben. Beim `.deb` und AppImage ist nichts zu tun.
- **Neuanfang:** **Hilfe ▸ Lokale Daten zurücksetzen...** löscht alles, was sich das Programm merkt. Presets, Sprache und Ihre Audiodateien bleiben.

Die Nutzung ist für private, nicht-kommerzielle Zwecke kostenlos. Weitergeben dürfen Sie das Programm kostenlos, vollständig und unverändert. Die Bedingungen stehen in [LICENSE](LICENSE).

## Русский

Wavevanta Basic — бесплатный Hi-Res аудиоплеер для Windows и Linux с инструментами для музыкальной коллекции: плеер (до 768 кГц, нативный DSD, bit-perfect), параметрический эквалайзер, интернет-радио с записью, редактор cue, библиотека и файловый менеджер. Интерфейс есть на русском (**Вид ▸ Язык**).

**[⬇ Скачать последнюю версию](../../releases/latest)**

- **Windows:** распакуйте `.zip` и запустите `WavevantaBasic.exe`. Установка не нужна. Если Windows пишет «Система Windows защитила ваш компьютер», нажмите **Подробнее → Выполнить в любом случае**. Программа не подписана.
- **Linux:** `.tar.gz`, `.deb` или AppImage, см. таблицу выше. Также нужны `libportaudio2` и `libwavpack1`.
- **Настройки:** в папке `configs` рядом с `WavevantaBasic.exe`, для `.deb` и AppImage — в `~/.vinyl_noise_reduction`. Если Wavevanta не может записывать в свою папку (например, `C:\Program Files`), они попадают в `C:\Users\<имя>\.vinyl_noise_reduction`.
- **Обновление:** распакуйте новую версию в новую папку, закройте Wavevanta и скопируйте папку `configs` из старой папки программы в новую. Не распаковывайте поверх старой папки, иначе ваши пресеты эквалайзера будут перезаписаны. Для `.deb` и AppImage ничего делать не нужно.
- **Сброс:** **Справка ▸ Сбросить локальные данные...** удаляет всё, что программа запомнила. Пресеты, язык и ваши аудиофайлы сохраняются.

Программа бесплатна для личного некоммерческого использования. Передавать её другим можно бесплатно, только полностью и без изменений. Условия описаны в [LICENSE](LICENSE).
