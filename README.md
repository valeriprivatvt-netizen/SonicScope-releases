# SonicScope

A free hi-res audio player for Windows and Linux, with tools for your music collection.

![SonicScope](image/SonicScope.jpg "SonicScope")

**[⬇ Download the latest version](../../releases/latest)** · Windows 10/11 and Linux x86_64 · English, Deutsch, Русский

*Deutsch und Русский: see below.*

## Highlights

- **Bit-perfect hi-res playback:** PCM up to 768 kHz and native DSD, gapless. The DAC gets the file's own rate whenever it accepts it, and a signal-path line names anything that changes the samples on the way.
- **Your sound, never in your files:** 16-band parametric EQ, room correction, Tube / Analog colour, Night Mode, crossfeed and sound profiles per output device. Everything acts on playback only.
- **Know your files:** Quality & Lineage tells whether a FLAC was once an MP3 and whether a hi-res rate is real. Track Analysis gives LUFS, DR and true peak, and an ABX blind test tells whether you really hear a difference.
- **Tools for the collection:** Library, Converter, CD ripper, cue sheet editor, a two-pane file manager and internet radio with recording.
- **Phone remote:** control the Player and the Radio from a phone's browser, with nothing to install.

## What's inside

### Player
- **Playback:** PCM up to 768 kHz, native DSD (DoP up to DSD256 where the DAC allows it), bit-exact 32-bit output, gapless, through WASAPI Exclusive on Windows or an ALSA hw device on Linux. Resampling (soxr, highest quality) only when the device needs it, to the rate that loses least. Output also to network players (UPnP/DLNA).
- **Discs:** audio CDs straight from the drive, and the audio of music DVDs.
- **Playlists:** several playlists as tabs, smart playlists, queue, shuffle by album, crossfade, A-B loop, bookmarks, resume per track, sleep timer, watch folder, skip silence. The Source column shows the real codec, such as ⚠ MP3 in .flac.
- **Sound:** gain, balance, Normalize (ReplayGain or EBU R128, by track, album or auto), bass boost, loudness compensation, limiter, stereo widening, headphone crossfeed and speed 50–200 %. Also Night Mode, Tube / Analog (triode, push-pull or tape, or your own setting), channel tools (mono, swap, polarity), hearing protection and FIR room correction. Sound profiles per output device, EQ per album.
- **Displays:** peak/RMS bars or VU needles, live LUFS and DR, spectrum, phase scope, spectrogram and synchronized lyrics. Also listening statistics, release info from MusicBrainz, Discogs and Wikipedia, and scrobbling to ListenBrainz and Last.fm (off until you enable it).
- **Analysis:** Track Analysis (true peak, LUFS, loudness range, DR, noise floor, phase per band, clipping, lossy lowpass check) and an ABX blind test, either of two tracks or of the filters on against off.
- **Phone remote:** scan a QR code and the phone shows the playing playlist with cover, any other playlist, a Library search and the sound switches, or the Radio with your stations. It works on your own network only, through a link with a secret key.

### Parametric EQ
16 bands (bell, shelf, high- and low-pass, notch, band-pass), ±14 dB, Q 0.1–20, in zero, minimum or linear phase. Left and right can be set apart. A simple mode (tilt, bass, treble) gets you started, and presets come built in. Ctrl+Shift+E switches the EQ off and on for an A/B comparison.

### Radio
MP3, AAC/HE-AAC, Ogg Vorbis, Ogg Opus and lossless FLAC streams. 281 stations from 52 countries are built in, and about 60,000 more can be searched at radio-browser.info. A Real Quality check shows where a stream's highs really end, and a leveller brings every station to the same loudness. Recording (also back to the start of the current title) keeps the stream as it is, without re-encoding. Recordings can also be scheduled.

### Converter
Converts to WAV/RF64, FLAC, WavPack, ALAC, DSD (.dsf), MP3, AAC, Ogg Vorbis and Opus, whole folder trees in parallel. It is bit-exact where possible: dither only where the samples need it, no clipping, and no rates or bit depths above what the source really has. It can normalize to a peak or loudness (LUFS) target and carries over tags and covers.

### Disc Ripper
Rips CDs to WAV, FLAC or WavPack. Accurate mode reads every sector twice, and suspicious sectors are reported. Includes drive offsets, titles and covers from CD-Text and MusicBrainz, and ReplayGain measured during the rip. There is no check against the AccurateRip database.

### Playlist Editor
Creates and edits cue sheets, finds tracks from silence or by ear and takes over titles from MusicBrainz, Discogs and Wikipedia. It splits a recording into track files and writes tags without re-encoding.

### Library
A database of your music folders with a search language, for example `artist:"miles davis" year:1955..1965 rate>=176400 lossy:no`. It has saved searches, quick views, and list, cover and tree views. Ratings and tags live in the database, and it never writes to your audio files. It also finds duplicates, missing files and missing covers.

### File Manager
Two panes with tabs and safe copying. It compares folders and shows audio columns (length, "FLAC 24/192"). It renames from tags, unpacks archives and finds files by tags, rate or format. It checks files (FLAC/WavPack checksums, damaged MP3 or WAV), whole albums, and duplicates by audio content. It writes ReplayGain tags, embeds covers, and connects to FTP/SFTP and network shares.

### Quality & Lineage
Was this file ever an MP3 or AAC? Is its 96 or 192 kHz real? Are its 24 bits really used? The answers come as a colour-coded verdict with a report, and the file is never changed.

### Viewer
Shows and edits Markdown, HTML and JSON, including the app's guides and reports.

## Formats

| | |
|---|---|
| Playback | WAV, RF64, Wave64, FLAC, AIFF, WavPack, DSD (.dsf/.dff), ALAC, MP3, Ogg Vorbis, Opus, CAF; AAC with ffmpeg |
| Convert to | WAV/RF64, FLAC, WavPack, ALAC, DSD (.dsf), MP3, Ogg Vorbis, Opus; AAC with ffmpeg |
| Rip to | WAV, FLAC, WavPack |
| Discs | Audio CD (play and rip), audio of DVD-Video (play, with ffmpeg 7 or later) |
| Radio | MP3/MP2, AAC/HE-AAC, Ogg Vorbis, Ogg Opus, FLAC/Ogg FLAC |
| Playlists | M3U/M3U8, CUE, PLS |

The interface is in English, German and Russian (**View ▸ Language**). **Help ▸ Guide** (F1) explains every tab.

## ⚠️ Windows: "Windows protected your PC" / "Der Computer wurde geschützt"

SonicScope is free software and is **not** shipped with a paid code-signing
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
| Windows 10/11, 64-bit | `SonicScope_x-y-z.zip` | Unpack it anywhere and double-click `SonicScope.exe`. Nothing is installed. |
| Linux x86_64, any distribution | `SonicScope-x.y.z-linux-x86_64.tar.gz` | Unpack it and start `SonicScope` in that folder. |
| Debian / Ubuntu | `sonicscope_x.y.z_amd64.deb` | `sudo apt install ./sonicscope_x.y.z_amd64.deb` |
| Linux, single file | `sonicscope-x.y.z-x86_64.AppImage` | `chmod +x` it, then run it. |

- **Linux** also needs `libportaudio2` (sound output) and `libwavpack1` (WavPack and DSD).
- Each release lists the **SHA-256** checksum of every file, so you can check your download.

## Settings and your data

- **Where:** with the `.zip` and `.tar.gz`, in the `configs` folder beside `SonicScope.exe` (Linux: `SonicScope`), so program and settings stay together and can be copied to another computer. With the `.deb` and AppImage, in `~/.vinyl_noise_reduction`. If SonicScope cannot write into its own folder (for example under `C:\Program Files`), it uses `C:\Users\<name>\.vinyl_noise_reduction` instead. **File Manager ▸ ★ (Ctrl+D) ▸ Places ▸ This app's settings folder** opens it.
- **What:** settings, playlists, history and bookmarks, sound profiles, your EQ presets and radio stations, and the Library database with ratings and play counts. Your audio files are never stored there.
- **Updating (.zip, .tar.gz):** unpack the new version into a new folder, close SonicScope and copy the old `configs` folder into the new one, replacing the files. Do not unpack over the old folder, or your own EQ presets will be overwritten. With the `.deb` and AppImage there is nothing to do.
- **Backup:** close SonicScope, then copy the settings folder.
- **Start over:** **Help ▸ Reset Local Data…** clears everything the app remembers (presets and language are kept, your audio files are not touched).

## Licence

SonicScope is free for personal, non-commercial use. You may pass it on free of charge, as long as the copy is complete and unchanged. The full terms are in [LICENSE](LICENSE).

The open-source components it contains are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), with their licence texts in [licenses](licenses). Every download includes both. The source code of SonicScope itself is not published.

## Problems and questions

Please open an [issue](../../issues). Say which version and system you use, and what you did before the problem appeared.

---

## Deutsch

SonicScope ist ein kostenloser Hi-Res-Audioplayer für Windows und Linux, mit Werkzeugen für die eigene Musiksammlung: Player (bis 768 kHz, natives DSD, bit-perfekt), parametrischer EQ, Internetradio, Konverter, CD-Ripper, Cue-Sheet-Editor, Bibliothek, Dateimanager und Fernbedienung per Handy. Die Oberfläche gibt es auf Deutsch (**Ansicht ▸ Sprache**).

**[⬇ Neueste Version herunterladen](../../releases/latest)**

- **Windows:** die `.zip` entpacken und `SonicScope.exe` starten. Es wird nichts installiert. Meldet Windows „Der Computer wurde durch Windows geschützt“, auf **Weitere Informationen → Trotzdem ausführen** klicken. Das Programm ist nicht signiert.
- **Linux:** `.tar.gz`, `.deb` oder AppImage, wie in der Tabelle oben. Zusätzlich werden `libportaudio2` und `libwavpack1` gebraucht.
- **Einstellungen:** im Ordner `configs` neben `SonicScope.exe`, beim `.deb` und AppImage in `~/.vinyl_noise_reduction`. Darf SonicScope nicht in seinen Ordner schreiben (etwa unter `C:\Program Files`), landen sie in `C:\Users\<Name>\.vinyl_noise_reduction`.
- **Update:** die neue Version in einen neuen Ordner entpacken, SonicScope schließen und den Ordner `configs` aus dem alten Programmordner in den neuen kopieren. Nicht über den alten Ordner entpacken, sonst werden Ihre eigenen EQ-Presets überschrieben. Beim `.deb` und AppImage ist nichts zu tun.
- **Neuanfang:** **Hilfe ▸ Lokale Daten zurücksetzen...** löscht alles, was sich das Programm merkt. Presets, Sprache und Ihre Audiodateien bleiben.

Die Nutzung ist für private, nicht-kommerzielle Zwecke kostenlos. Weitergeben dürfen Sie das Programm kostenlos, vollständig und unverändert. Die Bedingungen stehen in [LICENSE](LICENSE).

## Русский

SonicScope — бесплатный Hi-Res аудиоплеер для Windows и Linux с инструментами для музыкальной коллекции: плеер (до 768 кГц, нативный DSD, bit-perfect), параметрический эквалайзер, интернет-радио, конвертер, риппер CD, редактор cue, библиотека, файловый менеджер и пульт управления с телефона. Интерфейс есть на русском (**Вид ▸ Язык**).

**[⬇ Скачать последнюю версию](../../releases/latest)**

- **Windows:** распакуйте `.zip` и запустите `SonicScope.exe`. Установка не нужна. Если Windows пишет «Система Windows защитила ваш компьютер», нажмите **Подробнее → Выполнить в любом случае**. Программа не подписана.
- **Linux:** `.tar.gz`, `.deb` или AppImage, см. таблицу выше. Также нужны `libportaudio2` и `libwavpack1`.
- **Настройки:** в папке `configs` рядом с `SonicScope.exe`, для `.deb` и AppImage — в `~/.vinyl_noise_reduction`. Если SonicScope не может записывать в свою папку (например, `C:\Program Files`), они попадают в `C:\Users\<имя>\.vinyl_noise_reduction`.
- **Обновление:** распакуйте новую версию в новую папку, закройте SonicScope и скопируйте папку `configs` из старой папки программы в новую. Не распаковывайте поверх старой папки, иначе ваши пресеты эквалайзера будут перезаписаны. Для `.deb` и AppImage ничего делать не нужно.
- **Сброс:** **Справка ▸ Сбросить локальные данные...** удаляет всё, что программа запомнила. Пресеты, язык и ваши аудиофайлы сохраняются.

Программа бесплатна для личного некоммерческого использования. Передавать её другим можно бесплатно, только полностью и без изменений. Условия описаны в [LICENSE](LICENSE).
