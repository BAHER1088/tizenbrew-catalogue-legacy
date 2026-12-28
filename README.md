# App Catalogue Legacy 1.2.0

Discover Samsung TV apps with a remote. Designed for Tizen 3.0 (2017, Chromium 47) and TizenBrew 2.0.5. This edition adapts [OpusLearning’s App Catalogue](https://github.com/OpusLearning/tizenbrew-catalogue/tree/v1.0.0) under the included MIT licence.

## Open on the TV

In TizenBrew, open **Module Manager → Add GitHub Module**. Enter `BAHER1088/tizenbrew-catalogue-legacy@main` and select **App Catalogue Legacy** from Home. If you already use this module, fully close TizenBrew and reopen it. Look for **v1.2.0** in the header. The original and legacy catalogues use the same helper port, so close one before using the other.

Use the arrows and OK. Back returns to your previous card, then the filters. Select **العربية** for Arabic navigation and summaries. Detailed project notes remain in English.

اختر العربية لتصفح الفئات وقراءة ملخصات التطبيقات. استخدم الأسهم للتنقل وزر الموافقة لعرض التفاصيل. تحتاج التطبيقات الموجودة في قسم التثبيت الخارجي إلى إعداد منفصل.

## Add a web edition with the remote

From the first row of cards, press **Up → Right → OK** to select **Remote**. Press **Down**, choose a card, press **OK** and choose **Add to TizenBrew**. Select **Open now** after the module is added. You can also open a linked guide under **PC setup**, use **View** to review the corresponding module and press **Back** to return to the guide.

The eight shortcuts below use the existing TizenBrew module manager. They cover 11 of the 41 standalone guides. They run inside TizenBrew and leave Samsung Home unchanged. Adding them requires only the remote and an internet connection. Some apps require an account or depend on third-party services for playback. The other 30 guides have no linked module.

من الصف الأول اضغط أعلى ثم يمين ثم موافق لاختيار **بالريموت**. اضغط لأسفل واختر التطبيق ثم **إضافة إلى تايزن برو**. تظهر هذه التطبيقات داخل تايزن برو فقط. قد تحتاج بعض التطبيقات إلى حساب أو خدمة خارجية للتشغيل.

| Standalone guide | Open in TizenBrew | What changes |
|---|---|---|
| Free My TV | [Free My TV (Web)](https://github.com/droppedthemike/free-my-tv-tizenbrew) | Web edition. TV controls are experimental. |
| Nuvio Lite | [Nuvio TV Lite](https://github.com/gbman54/nuvio-lite) | Experimental web edition. Newer helper scripts can prevent plugins and playback from working on older TVs. |
| Stremio Lite | [Stremio Lite Auto](https://github.com/Ws3r211/stremio-lite-tizenbrew/tree/v3.1.8) | Earlier 3.1.8 launcher with runtime updates. Browser audio support is limited. |
| Kick TV Lite | [Kick TV](https://github.com/matiasfmart/kick-tv) | Independent live client in Spanish. No chat or login. |
| Nuvio TV | Nuvio TV Lite | Unofficial alternative with the limitations above. |
| SmartTV Twitch 3 | [Twizen](https://www.npmjs.com/package/@jjg0/twizen) | Alternative Twitch client. |
| Stremio Origin 3 | [Stremio Kai](https://github.com/ITzAkai/kai) | Alternative client with Arabic and English navigation. |
| TizenTube Old | [Smartube](https://github.com/ripobh/smartube-tizen) | Alternative YouTube module in Portuguese. |
| AniUltimatium and AniCouch | [My Anime](https://github.com/AllanCFE/my-anime-tizenbrew) | Alternative anime browser with different sources and features. |
| Clean Launcher 3 | Free My TV (Web) | Alternative dashboard with shortcuts. |

If an older version is pinned to a commit, replace just the catalogue module with the `@main` identifier above. Check the version in the header after restarting TizenBrew. A cached copy can take time to update.

## What the filters mean

- **Modules (29)** lists projects designed for older Samsung TVs. Open a card to add that module with TizenBrew. Some need an account, a media server or another device.
- **Remote (8)** is a shortcut to web editions and alternatives already counted in Modules and Try.
- **PC setup (41)** contains separate apps with installation instructions. The catalogue can open recognised packages after installation. Some projects also support setup by phone.
- **Try (13)** contains experimental modules. Their web entry scripts passed an ES5 syntax check. Testing on a real TV is still needed. Server code, hosted sites, APIs and video codecs can still be incompatible.
- **Other (8)** keeps earlier listings for reference. They are unconfirmed on Tizen 3.0 or require different hardware. Search includes all groups. Topic filters include Modules and PC setup.
- **Author tested** means the project reports a test on a 2017 set or Tizen 3.0. **Tizen 3 target** means the documentation or manifest targets the platform. Neither guarantees compatibility with a particular TV or a later build.

Review a project's source and permissions before adding it. Services may be reachable on your network. Use trusted private networks and only media you are authorised to access. This catalogue does not add apps automatically, provide subscriptions or supply streams.

## Offline browsing

Download `index.html` and open it in a browser. The directory is embedded and needs no network connection. The offline view shows the exact module name to enter on the TV. The optional on-TV helper is restricted to loopback and named application IDs.

## Directory

Snapshot checked 2026-12-27. The project links below provide the installation notes and compatibility evidence. For standalone builds the manifest link, when available, shows the declared minimum TV version. Builds and availability can change.

### Modules

| App and project | Use | Package or requirement |
|---|---|---|
| [Kick TV](https://github.com/matiasfmart/kick-tv) | Browse live Kick channels in Spanish without signing in. | GitHub `matiasfmart/kick-tv@main` |
| [Stremio Lite Auto](https://github.com/Ws3r211/stremio-lite-tizenbrew/tree/v3.1.8) | Use the earlier web edition with browser video playback. | GitHub `Ws3r211/stremio-lite-tizenbrew@v3.1.8` |
| [Stremio Kai](https://github.com/ITzAkai/kai) | Arabic and English Stremio client with a release calendar. | GitHub `ITzAkai/kai` |
| [Twizen](https://www.npmjs.com/package/@jjg0/twizen) | Browse Twitch streams, channels and replays. | npm `@jjg0/twizen` |
| [Sofa Browser](https://github.com/BenjaminBerman99/tizen3-sofa-browser) | Browse with bookmarks, a keyboard and video controls. | GitHub `BenjaminBerman99/tizen3-sofa-browser@v0.8.0` |
| [Sacred Home](https://github.com/StrangeBoltz/sacred-home-tizen) | Switch inputs or turn the screen into geometric artwork. | GitHub `StrangeBoltz/sacred-home-tizen@main` |
| [StremioK](https://github.com/Kepler75/StremioK) | Play personal libraries and Stremio sources. | npm `stremiok` |
| [ClearFeed TV](https://github.com/Qbxah88/Clearfeed) | Hide YouTube recommendations using word filters. | GitHub `Qbxah88/Clearfeed` |
| [TizenCast](https://github.com/BlindeCode/TizenCast) | Receive videos from an FCast sender on a trusted network. | GitHub `BlindeCode/TizenCast` |
| [BrewDocs C47](https://github.com/misbeliever/brewdocs-chromium47) | Read TizenBrew guides and installation tips on your TV. | GitHub `misbeliever/brewdocs-chromium47@1.0.0-c47.1` |
| [Twizen CC](https://www.npmjs.com/package/twizen-cc) | Twitch with closed captions when the channel supplies them. | npm `twizen-cc` |
| [Smartube](https://github.com/ripobh/smartube-tizen) | YouTube playback speed, Shorts controls and SponsorBlock. | GitHub `ripobh/smartube-tizen` |
| [PC Mirror](https://github.com/muhammedmustafakurt/tizen-pc-mirror) | See your computer screen on the TV, without audio. | GitHub `muhammedmustafakurt/tizen-pc-mirror` |
| [My TV](https://github.com/bennhinn/my-tv-app) | Kenyan radio, a clock, photo frame and remote tester. | GitHub `bennhinn/my-tv-app@main` |
| [TVB Browser](https://github.com/tvbrew-mods/tvb) | Browse sites with a remote or send links from your phone. | GitHub `tvbrew-mods/tvb@v0.1.3` |
| [TizenShield](https://github.com/jiljam/TizenShield) | Web browser with a remote cursor and full-screen playback. | GitHub `jiljam/TizenShield` |
| [Brewser](https://github.com/node997/brewser) | A browser for simple sites on older Samsung TVs. | GitHub `node997/brewser` |
| [TikTokTV](https://github.com/Bub1102/TikTokTV) | Try public TikTok links in a German-language viewer. | GitHub `Bub1102/TikTokTV` |
| [TizenSama](https://github.com/OxiWanV2/TizenSama) | Browse a French-language anime catalogue with the remote. | GitHub `OxiWanV2/TizenSama@v1.4.6` |
| [My Anime](https://github.com/AllanCFE/my-anime-tizenbrew) | Search an anime catalogue and browse episode lists. | GitHub `AllanCFE/my-anime-tizenbrew` |
| [Titra Shqip](https://github.com/berishaq/titra-shqip) | Add an Albanian subtitle option to captioned YouTube videos. | GitHub `berishaq/titra-shqip` |
| [Twizen Low Latency](https://github.com/dicsio100-dev/twizen-lowlatency) | A Twitch player tuned for less delay in live streams. | GitHub `dicsio100-dev/twizen-lowlatency@v1` |
| [Twizen DE](https://github.com/Dicti93/twizen-fix) | German Twitch interface with fixes for newer stream formats. | GitHub `Dicti93/twizen-fix@0` |
| [TVDeck](https://github.com/AtfastrSlushyMaker/tvdeck) | Organise TV shortcuts and edit the layout from a phone. | GitHub `AtfastrSlushyMaker/tvdeck` |
| [Inicio](https://github.com/sergiolanas-commits/inicio-tv) | A Spanish home screen with shortcuts to apps and inputs. | GitHub `sergiolanas-commits/inicio-tv` |
| [Glass TV](https://github.com/tordensand/glass-tv) | Norwegian launcher with translucent panels and app tiles. | GitHub `tordensand/glass-tv` |
| [Jarvis TV](https://github.com/mwb05/jarvis-tv) | A custom home screen with a background helper. | GitHub `mwb05/jarvis-tv` |
| [TV Home](https://github.com/Tw1tchy0/tv-home) | A dark launcher for four TV apps with optional Home Assistant controls. | GitHub `Tw1tchy0/tv-home@main` |
| [SmartThings Dashboard](https://github.com/havocpsi-cpu/havocSmartBrew) | Check the state of connected SmartThings devices. | GitHub `havocpsi-cpu/havocSmartBrew` |

### PC setup

| App and project | Use | Package or requirement |
|---|---|---|
| [JellyLean](https://github.com/MaCHeaMaRoBi/JellyLean) | Lightweight Jellyfin client for an older TV. | [Manifest](https://raw.githubusercontent.com/MaCHeaMaRoBi/JellyLean/main/config.xml) · Choose the JellyLean TV release and follow its signing instructions. |
| [DefinitiveTV](https://github.com/Lucjedi/DefinitiveTV) | Live TV, guide, movies and subtitles from M3U or Xtream. | [Manifest](https://raw.githubusercontent.com/Lucjedi/DefinitiveTV/main/config.xml) · Find DefinitiveTV in Apps2Samsung or use the Tizen package in the project releases. |
| [Letter Fishing TV](https://github.com/Abdallah-Tah/letter_fish) | Catch letters using the remote in Arabic, English or French. | [Manifest](https://raw.githubusercontent.com/Abdallah-Tah/letter_fish/main/config.xml) · Build and sign the Tizen project on a computer, following the repository instructions. |
| [Moonlight NaCl](https://github.com/brornski/moonlight-samsung-tv) | Stream games from a PC with a compatible game server. | [Manifest](https://raw.githubusercontent.com/brornski/moonlight-samsung-tv/main/config.xml) · Use the NaCl edition from this project. The separate WebAssembly edition requires newer TVs. |
| [Chiaki TV](https://github.com/MuratDugan/chiaki-tv) | An experimental PS5 Remote Play client for older Samsungs. | Use the project's computer installer and phone pairing guide. This is an independent prototype. |
| [Sendspin Cinema](https://github.com/zonya/sendspin-cinema-tizen) | Music Assistant playback with album artwork on the TV. | [Manifest](https://raw.githubusercontent.com/zonya/sendspin-cinema-tizen/main/config.xml) · Build and sign the widget from the project with Tizen Studio or the Tizen CLI. |
| [SmartTV Twitch 3](https://github.com/psulek/smarttv-twitch-tizen3) | A dedicated Twitch client adapted for 2017 TVs. | [Manifest](https://raw.githubusercontent.com/psulek/smarttv-twitch-tizen3/master/app/config.xml) · Follow the Tizen 3 fork's build and installation guide. |
| [Kick TV Lite](https://github.com/corekill/kick-tv-tizen) | Watch Kick channels with a choice of video quality. | Get the Lite TV package from the project and follow its signing instructions. |
| [Stremio Lite](https://github.com/Ws3r211/stremio-lite-tizenbrew) | Standalone Stremio client for older Samsung sets. | Use its current WGT release and PC installer. The project has moved away from its original module. |
| [Nuvio TV](https://github.com/NuvioMedia/NuvioTVSmart) | Browse your Nuvio library on a 2017 TV. | Follow the Samsung TV installation section. Choose the Tizen build. |
| [Nuvio Lite](https://github.com/gbman54/nuvio-tizen3) | An unofficial Nuvio client tailored to Chromium 47. | [Manifest](https://raw.githubusercontent.com/gbman54/nuvio-tizen3/main/config.xml) · Install the project's Nuvio Lite Tizen widget using its computer setup guide. |
| [Stremio Origin 3](https://github.com/jojoQI/stremio-origin-tizen3) | An experimental Stremio Origin port for 2017 Samsung TVs. | [Manifest](https://raw.githubusercontent.com/jojoQI/stremio-origin-tizen3/main/app/config.xml) · Follow the Tizen 3 port's instructions to build or install the signed widget. |
| [TizenTube Old](https://github.com/whoisjayd/TizenTube) | A separate YouTube TV package for 2017 to 2020 sets. | Select TizenTubeOld.wgt in Releases. Check the model and signing directions before installing. |
| [Bilibili TV](https://github.com/titlog/bilibili-tizen) | Browse Bilibili videos and live broadcasts. | [Manifest](https://raw.githubusercontent.com/titlog/bilibili-tizen/master/app/config.xml) · Choose the Tizen widget in the project releases and follow the installation guide. |
| [AquaPlay IPTV](https://github.com/AquaPlayIPTV/aquaplay-samsung) | Play an IPTV subscription on a Samsung TV. | Use the Samsung WGT from Releases and follow the project's PC instructions. |
| [Light TV](https://github.com/yusufbeyazit/light-tv-tizen) | A lightweight live TV player with Nuvio QR sign-in. | [Manifest](https://raw.githubusercontent.com/yusufbeyazit/light-tv-tizen/main/config.xml) · Use the project's Tizen widget, signed for the TV. |
| [TermTV](https://github.com/b0tmtl/TermTV) | An open-source IPTV player for your own channels. | [Manifest](https://raw.githubusercontent.com/b0tmtl/TermTV/main/tizen/config.xml) · Open the TermTV instructions for Samsung TV and sign the WGT using your PC. |
| [FrameCast IPTV](https://github.com/jzkdroid/framecast-tizen) | Xtream Codes player with favourites, search and guide. | [Manifest](https://raw.githubusercontent.com/jzkdroid/framecast-tizen/main/app/config.xml) · Follow the Tizen project build and signing steps on a PC. |
| [Couchbox](https://github.com/ShockRaver/couchbox) | View your M3U playlists or Xtream channels. | [Manifest](https://raw.githubusercontent.com/ShockRaver/couchbox/main/config.xml) · Sign the web app for the TV according to the project's Samsung instructions. |
| [Retflix](https://github.com/simoncena/retlix) | A self-hosted streaming interface for IPTV playlists. | Set up the server first, then install the Tizen widget with Tizen Studio. |
| [NexPlay](https://github.com/BoaduJnr/NexPlay) | A TV interface for films, series and live IPTV. | [Manifest](https://raw.githubusercontent.com/BoaduJnr/NexPlay/main/config.xml) · Follow the repository's Samsung deployment steps for the Tizen package. |
| [AniUltimatium](https://github.com/AdvaithAvinash/AniUltimatium) | An anime and movie browser with IPTV support. | [Manifest](https://raw.githubusercontent.com/AdvaithAvinash/AniUltimatium/main/public/config.xml) · Select the Samsung TV package in Releases. |
| [AniCouch](https://github.com/Biskkit/anicouch) | Anime browser with an optional captioning server. | [Manifest](https://raw.githubusercontent.com/Biskkit/anicouch/main/app/config.xml) · Set up the companion services and package the TV app following the project guide. |
| [YomiHub](https://github.com/YomiHub-Project/YomiHub-Project) | A Vietnamese preview app for video and reading lists. | [Manifest](https://raw.githubusercontent.com/YomiHub-Project/YomiHub-Project/main/tizen/config.xml) · Find the Samsung TV WGT in Releases and follow the preview instructions. |
| [Quefy Legacy](https://github.com/Snoozyman/quefy) | Join a shared music queue from your TV. | Follow the project's legacy Tizen build and signing directions. |
| [Macha TV](https://github.com/tomdionysus/macha-client-tizen-tv) | Play a personal media library from a Macha server. | Use the Samsung client build and signing workflow in the project. |
| [go2rtc Viewer](https://github.com/Edsol/go2rtc-tizen) | Display streams from your own go2rtc server. | Download go2rtc-tizen.wgt from Releases and follow the signing guide. |
| [Frigate TV](https://github.com/geffersonFerraz/frigate-tv-tizen) | View your Frigate security cameras from the sofa. | [Manifest](https://raw.githubusercontent.com/geffersonFerraz/frigate-tv-tizen/main/app/config.xml) · Configure the project for your own server and sign its Tizen widget. |
| [Apps2Samsung TV-Store](https://github.com/Apps2Samsung/TV-Store) | Find additional community TV packages with your remote. | Follow the project's one-time PC or phone setup. Review permissions before enabling app installation. |
| [TizenShelf](https://github.com/tizenshelf/tizenshelf) | Browse and update community apps on the TV. | Use the project's TizenShelf Installer on a phone or computer and follow the pairing instructions. |
| [Samsung Kiosk](https://github.com/alozdev/samsung-kiosk) | Display a chosen web page in full screen. | [Manifest](https://raw.githubusercontent.com/alozdev/samsung-kiosk/main/src/config.xml) · Configure the web address and build and sign the widget on a computer. |
| [Just Rain](https://github.com/meshchaninov/just-rain) | Relax with rain scenes and storm sounds. | [Manifest](https://raw.githubusercontent.com/meshchaninov/just-rain/master/tizen/config.xml) · Try the web version or build and sign the JustRainTV widget with Tizen Studio. |
| [Ambiframe](https://github.com/guconstantino/ambiframe) | A gallery of photographs with local weather. | [Manifest](https://raw.githubusercontent.com/guconstantino/ambiframe/main/config.xml) · Configure photo sources and build the Tizen widget on your PC. |
| [Free My TV](https://github.com/simbasjungles/free-my-tv) | Customise a home screen with shortcuts and widgets. | [Manifest](https://raw.githubusercontent.com/simbasjungles/free-my-tv/main/tizen/config.xml) · Use the Samsung Tizen installation option in the project guide. |
| [Rewind](https://github.com/sergiosmartdesign/Rewind) | A retro home screen with video cassette shortcuts. | Review the project notes about the signing profile on 2017 sets. |
| [Clean Launcher 3](https://github.com/drak905/Tizen3-Clean-Launcher) | A minimal launcher built for 2017 Samsung TVs. | Build the signed Tizen 3.0 widget on your computer. |
| [YingTV](https://github.com/coloavs90/YingTV) | Mountain backdrop with a clock and weather for three cities. | [Manifest](https://raw.githubusercontent.com/coloavs90/YingTV/main/app/config.xml) · Follow the Samsung installation section to sign and install the widget. |
| [Family Dashboard](https://github.com/yaroslavrudenko/home-dashboard-tv) | Display family information and multiple time zones. | [Manifest](https://raw.githubusercontent.com/yaroslavrudenko/home-dashboard-tv/main/config.xml) · Configure the project and use its Samsung TV build instructions. |
| [TV Dashboard 2017](https://github.com/IbrahimAwad98/tv-dashboard) | Weather, calendar, Stockholm departures and TV shortcuts. | [Manifest](https://raw.githubusercontent.com/IbrahimAwad98/tv-dashboard/main/app/config.xml) · Follow the Tizen signing and installation steps in the project. |
| [Tessel](https://github.com/PatrickSt1991/tessel-tizen-tv) | Play files from network shares and USB drives. | Re-sign tessel.wgt with your own Samsung certificate on a PC, then install it with Apps2Samsung or TizenBrew Installer. |
| [Moonfin (standalone)](https://github.com/Moonfin-Client/Smart-TV) | Official Moonfin app for Samsung TVs. | Sign Moonfin_Tizen_Regular_v2.10.0.wgt with your own Samsung certificate on a PC, then install it with Apps2Samsung or TizenBrew Installer. |

### Experimental modules

| App and project | Use | Package or requirement |
|---|---|---|
| [Free My TV (Web)](https://github.com/droppedthemike/free-my-tv-tizenbrew) | Arrange shortcuts and widgets inside TizenBrew. | GitHub `droppedthemike/free-my-tv-tizenbrew` |
| [Nuvio TV Lite](https://github.com/gbman54/nuvio-lite) | Browse a lightweight Nuvio library with the TV remote. | GitHub `gbman54/nuvio-lite@main` |
| [TizenTubeKids](https://www.npmjs.com/package/@protguru/tizentubekids) | Set a daily viewing limit for YouTube. | npm `@protguru/tizentubekids` |
| [Karaoke Music](https://github.com/UFO-CECH/tizen-karaoke) | Follow synced lyrics while watching music videos. | GitHub `UFO-CECH/tizen-karaoke` |
| [Marten TV](https://www.npmjs.com/package/marten-tizenbrew) | Stream from your own Marten media server. | npm `marten-tizenbrew` |
| [TV Browser](https://github.com/christianheidorn/tv-app) | Remote cursor, video finder and full-screen web playback. | GitHub `christianheidorn/tv-app` |
| [Tamil News](https://github.com/5hanth/tamil-news-tv) | Read daily Tamil headlines with your remote. | GitHub `5hanth/tamil-news-tv@main` |
| [Twitch Tizen](https://github.com/jodarell/twitch-tizen) | A separate Twitch player with live channel browsing. | GitHub `jodarell/twitch-tizen@1` |
| [TizenRuTube](https://github.com/twoodsone-ship-it/tizen-rutube) | Browse Russian-language RuTube videos. | GitHub `twoodsone-ship-it/tizen-rutube` |
| [Frigate Events](https://www.npmjs.com/package/tizenbrew-frigate-events) | Browse camera events from Home Assistant and Frigate. | npm `tizenbrew-frigate-events` |
| [TizenBrew Home](https://github.com/FlorianKrull/tizenbrew-home) | A simple German launcher for installed apps. | GitHub `FlorianKrull/tizenbrew-home` |
| [Clean Home](https://github.com/elr484/clean-home) | A minimalist alternative home screen. | GitHub `elr484/clean-home` |
| [TV Dashboard](https://github.com/brannon-pa/tv-dashboard) | See the clock, weather, a photo backdrop and calendars. | GitHub `brannon-pa/tv-dashboard` |

### Other listings

| App and project | Use | Package or requirement |
|---|---|---|
| [TizenTube](https://github.com/reisxd/TizenTube) | YouTube without ads or sponsor segments. | The upstream project has a separate legacy TV build. Module compatibility can vary with YouTube updates. |
| [Jellyfin](https://github.com/GlenLowland/jellyfin-tizen-npm-publish) | Jellyfin client: your own films, TV and music. | This launcher relies on Jellyfin web code. For a dedicated 2017 client, see JellyLean under PC setup. |
| [Jellyfin (maintained build)](https://github.com/Pindagus/jellyfin-tizenbrew) | Another Jellyfin client for TizenBrew. | This launcher relies on Jellyfin web code. For a dedicated 2017 client, see JellyLean under PC setup. |
| [Moonfin (TizenBrew)](https://github.com/tenda96/moonfin-tizenbrew) | Moonfin, a modern Jellyfin and Emby client, as a module. | Modern script and layout features may prevent startup. Try the standalone edition instead. |
| [Moonlight WebAssembly](https://github.com/brightcraft/moonlight-tizen) | For Tizen 5.5+. See Moonlight NaCl for older TVs. | Upstream: Tizen 5.5 or newer (2020 models onwards). Do not use Moonlight-ForceGM.wgt, which is for Tizen 9. |
| [FCast Receiver](https://github.com/futo-org/fcast) | Receive videos cast from Grayjay and other FCast apps. | Upstream: Tizen 5.0 (2019) and up. Deprecated by upstream. |
| [Overscan](https://github.com/Apps2Samsung/Overscan) | A desktop-style web browser for the TV. | Upstream lists Tizen 6.0 to 7.0; reports of it working on some 6.0 models and refused on others. Untested on Tizen 6.5. |
| [Chiaki-ng](https://github.com/streetpea/chiaki-ng) | Original desktop project. See Chiaki TV for a Tizen port. | This listing is for the original project. The separate TV port is in Games. |
