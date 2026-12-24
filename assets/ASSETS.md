# Asset provenance

This project is an unaffiliated tribute to Windows XP. The Windows XP name,
artwork and trademarks are the property of Microsoft Corporation. Nothing here
is approved by or associated with Microsoft.

## High-resolution icon redraws

Every shell icon in `icons/` except those listed in the next section was rendered from two
high-resolution redraws of the Windows XP icon set:

- **Windows XP High Resolution Icon Pack** by March Mountain Productions
  (© 2019–2022, https://guiarchive.blogspot.com). The icons were redrawn at 1024 × 1024
  from the originals that shipped with Windows XP and its related editions. The pack
  gives no explicit license terms.
- **High-Res XP Icons**, a set of `.ico` files with hand-tuned 16–256 px frames. It is used
  for `my-computer-*`, `folder-16`, `monitor-16` and `network-16`. The native frame is used when it matches the target size; otherwise the 256 px
  frame is downscaled.

The artwork they reproduce is Microsoft's. Each file keeps its semantic name
(`my-computer-32.png`, and so on) and is exported at **twice the largest size it is
displayed at**, so it stays sharp on high-density screens. The `-16`/`-32` suffix names
the slot the file fills, not its pixel size. `document-32` was an `.ico` file and is now a
`.png`. `turnoff-standby`, `turnoff-off` and `turnoff-restart` are the pack's *Standby*,
*Power* and *Restart* buttons from the Turn Off Computer dialog, whose *Power* button also
marks Turn Off in the Start menu. The tray's `monitor-16`, `network-16` and `volume-16` are
exported at 48 px, twice the 24 px they are shown at on touch.

## Reused from the reference project

`minesweeper/*.png`

Copied from **winXP** by Shizuku Yang (ShizukuIchi) — https://github.com/ShizukuIchi/winXP —
whose source is MIT licensed. The icon bitmaps themselves are Microsoft's original
Windows XP shell artwork, extracted from `shell32.dll` and similar resources; that
project's README states the same non-affiliation disclaimer reproduced above.
Files were renamed from their resource indices to semantic names.
The high-resolution packs have no equivalent for these.

## Certificates as issued

`certs/ejpt.png`, `certs/icca.png` (600 × 464)

Juan's own eJPT and ICCA certificates, retrieved unmodified from the issuer's public
credential records (Accredible, linked from `certs.ine.com`), whose image endpoint is
`api.accredible.com/v1/frontend/credential_website_embed_image/certificate/<id>`. The
certificate design and the INE logo on it are INE's; the award dates and certification IDs
the portfolio shows are read from the same records.

## Google logos (2004)

`site/google-2004.gif` (276 × 110, home page), `site/google-2004-sm.gif` (150 × 55, results page)

Google's own logo files as served in 2004, retrieved unmodified from the Internet Archive:
`web.archive.org/web/20040926084304id_/http://www.google.com/images/logo.gif` and
`web.archive.org/web/20040718163729id_/http://www.google.com/images/logo_sm.gif`.
Google and its logo are trademarks of Google. The period search page inside Internet
Explorer reproduces them as a tribute, alongside the Windows XP artwork. It is not
affiliated with, approved by or endorsed by Google, and the notice in System Properties
and `leeme.txt` says so.

## Technology logos

`tech/*.svg`, `tech/*.png`

- **Devicon** 2.17.0 (https://devicon.dev, https://github.com/devicons/devicon), MIT
  licensed. Unmodified `-original` SVGs for every logo except the two below.
  `linux` and `groovy` were rasterised to 192 px PNGs, because their SVGs weigh 194 KB
  and 49 KB for an icon shown at 16 px.
  `aws.svg` (the *amazonwebservices* wordmark), `dynamodb.svg`, `jest.svg` and `pytest.svg`
  come from the same release.
- **Simple Icons** 16.32.0 (https://simpleicons.org), CC0. Used for `flyway.svg` and `jwt.svg`,
  which Devicon lacks, filled with each brand's colour from the Simple Icons
  data. So is the logo beside Claude Code (`tech/claude.svg`), with its `<title>` element removed.

Each logo is its owner's trademark. They appear only beside the name of a technology the
CV lists. Concepts and methods (DDD, Scrum, REST…) have no logo and use an XP icon instead.
AWS services that have no logo of their own in either source (Lambda, API Gateway, Cognito,
CDK, Bedrock, AgentCore) show AWS's, as Spring's modules show Spring's. Strands Agents and
Vega OS have none and use an XP icon.

## Outlook Express and Address Book icons

`icons/oe-*.png`, `icons/address-book-16.png`, `icons/contact-16.png`, `icons/contact-32.png`,
`icons/phone-16.png`

Rendered from the March Mountain pack's *OE* redraws (Create Mail, Reply, Reply All, Forward,
Send, Send and Receive, Inbox, Outbox, Sent Items, Attach), *Outlook Express*, *Address Book*,
*Printer*, *Delete*, *Search for people*, *Recycle Bin (empty)* and *Phone*, like the icons
above. `contact-*` is the person from *OE Reply* with the arrow removed. Outlook Express and the
Windows Address Book are Microsoft's.

`icons/mail-unread-16.svg`, `icons/mail-read-16.svg` are original vectors authored for this
project in the manner of OE's closed and opened message envelopes.

## User Accounts icons

`icons/user-accounts-16.png`, `icons/user-accounts-32.png`, `icons/user-accounts-48.png`

Rendered from the March Mountain pack's *User Accounts* redraw, like the icons above.
User Accounts is Microsoft's.

## Explorer folder icons

`icons/my-projects-*.png`, `icons/folder-48.png`, `icons/publish-web-16.png`, `icons/email-16.png`,
`icons/text-doc-32.png`, `icons/url-32.png`, `icons/image-32.png`, `icons/video-32.png`,
`icons/mediaplayer-16.png`, `icons/mediaplayer-32.png`

Rendered from the March Mountain pack's *My Documents*, *Folder Closed*, *Publish to web*, *Email*,
*Generic Text Document*, *Internet Shortcut* (with the pack's *Shortcut overlay* arrow composited on,
as XP drew a `.url` file), *JPG*, *Generic Video* and *Windows Media Player 9* redraws, like the
icons above.

## MSN Messenger icons

`icons/msn-16.png`, `icons/msn-32.png`, `icons/presence-on.png`, `icons/presence-off.png`

Rendered from the March Mountain pack's *MSN Messenger* and *Windows Messenger* redraws,
like the icons above. `presence-off` is the same buddy desaturated, which is how Messenger
drew an offline contact. MSN Messenger is Microsoft's.

## Adobe Reader icons

`icons/pdf-16.svg`, `icons/pdf-32.svg`

Original vectors authored for this project: an XP-style document with a red PDF band, in the
manner of the era's PDF file icons. No Adobe artwork or logo is used. Adobe Reader is Adobe's.

## Original work, authored for this project

| File | Notes |
|---|---|
| `wallpapers/hills.svg` | Rolling-hills desktop background. Original vector artwork — a homage to Bliss, not a copy of it. The reference project hot-links a photograph rather than bundling one. |
| `wallpapers/dusk.svg` | The same hills at dusk. |
| The landing's Nº 00 | `XP_MINIATURE` in `src/landing/art.ts`, inline: a period CRT monitor drawn flat, its screen showing the hills and clouds of the hills wallpaper (a reinterpretation of Bliss's profile, not a trace of the photograph) under a blue taskbar with a green start button. No logo. It opens the desktop. |
| `landing/jlb-32.png`, `landing/jlb-180.png`, `landing/jlb-192.png` | The JLB monogram, the landing's favicon and touch icon: the three letters set in Schibsted Grotesk 700 on the landing's ink, rendered at 512 px by headless Chrome and scaled with ffmpeg's Lanczos by `npm run icons` (`scripts/brand-icons.ts`). |
| `wallpapers/luna.svg`, `wallpapers/azul.svg` | Plain Luna gradient and the XP desktop blue. |
| `og.png`, `og-en.png`, `og-fr.png` | Open Graph link-preview cards, one per language: the landing's title wall, rendered by `npm run og`. |
| All window chrome, controls and scrollbars | Pure CSS in `src/styles/`, not images. |

## Reused from win32.run

`wallpapers/*.webp`, `wallpapers/thumbs/*.webp`, `sounds/*.mp3`, `icons/start-flag.png`,
`icons/xp-flag.png`

Taken from **win32.run** by Bao Nguyen — https://github.com/ducbao414/win32.run — whose
source is released under the MIT License:

> Copyright (c) 2023 Bao Nguyen
>
> Permission is hereby granted, free of charge, to any person obtaining a copy of this
> software and associated documentation files (the "Software"), to deal in the Software
> without restriction, including without limitation the rights to use, copy, modify,
> merge, publish, distribute, sublicense, and/or sell copies of the Software, and to
> permit persons to whom the Software is furnished to do so, subject to the following
> conditions:
>
> The above copyright notice and this permission notice shall be included in all copies
> or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED,
> INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A
> PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT
> HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF
> CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE
> OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

As with the winXP set, the artwork itself is Microsoft's: the wallpapers are the
backgrounds that shipped with Windows XP (Bliss is Charles O'Rear's photograph, licensed
to Microsoft), and the sounds are the Windows XP system sounds. That project states the
same non-affiliation as this one. Changes made here: wallpapers resized to 1920 px wide
and re-encoded as WebP, with 96 px thumbnails for the Display Properties list; sounds
renamed. The sounds are only downloaded once a visitor turns sound on. `icons/start-flag.png` is
the Windows flag cropped from that project's `xp_logo.png` and exported at 64 px with its
transparency, for the Start button; `icons/xp-flag.png` is the same crop at 256 px for the boot
and logon lockups and About Juanlo XP's banner.

## Fonts

`fonts/tahoma.woff2`, `fonts/tahoma-bold.woff2`

**Wine Tahoma**, from the Wine project (https://gitlab.winehq.org/wine/wine),
licensed **LGPL-2.1-or-later**. Metric-compatible with Microsoft's Tahoma, which is
proprietary and absent from Linux and most macOS installs. Converted from TTF to
WOFF2 with fonttools. The CSS stack prefers a real installed Tahoma and falls back
to this, then to Verdana and DejaVu Sans.

`fonts/schibsted-grotesk-{400,500,600,700}.woff2`, `fonts/schibsted-grotesk-{400,500,600,700}-ext.woff2`

**Schibsted Grotesk** (below), cut into static instances for the CV page, its only face, and for
the landing on paper: weight 400, 500, 600 and 700 from each of the two variable files below, with
fonttools' instancer (`instantiateVariableFont`, names updated from STAT) and no other change,
because Chrome embeds a variable font in a PDF as Type 3. 700 was cut for the printed landing.
The licence declares no Reserved Font Name, so the instances keep the family's name.

`fonts/schibsted-grotesk-latin.woff2`, `fonts/schibsted-grotesk-latin-ext.woff2`

**Schibsted Grotesk** by the Schibsted Grotesk Project Authors
(https://github.com/schibsted/schibsted-grotesk), licensed **SIL Open Font License 1.1**. The
landing's only face, wall vinyl and labels alike. The variable font's upright Latin and Latin
Extended subsets (weight 400–900), as published in `@fontsource-variable/schibsted-grotesk` 5.3.0,
copied unchanged. The landing reads it on screen; printed, it switches to the static instances above.

## The user tile

`icons/user-tile.webp`

Juan's own photograph, from a STEL Order staff shoot, cropped to head-and-shoulders
and resized. The crop deliberately excludes the employer logo on the shirt: the
portfolio names his employer in words and carries no company branding as artwork.
It appears in User Accounts' Change my picture; the CV page carries no photo.

`icons/user-tile-pixel.png`

The same photograph as 48×48 pixel art, on XP's user-tile grid: the figure cut from
the background, the background flattened to its orange and wall tones, the figure
reduced to a 12-colour palette with lone pixels cleaned up, and a darker outline
where it meets the background. It is the default account picture, drawn
at 1× or 2× with `image-rendering: pixelated`.

`landing/juan-384.webp`, `landing/juan-480.webp`, `landing/juan-600.webp`, `landing/juan-768.webp`

The same photograph for the landing's portrait, the first work on its title wall: cropped
from the original (5184 × 3803) to a 4:5 head-and-shoulders frame, 1088 × 1360 from
(2041, 390), whose foot stops above the shirt's employer logo. Exported at 384, 480, 600 and 768 px
wide (up to 2.5× the 300 px it hangs at) as WebP at quality 82, the three larger with ffmpeg's
Lanczos from the same crop. The 384 px file is also the structured data's image. Only the
landing uses it; the CV page still carries no photo.

`icons/user-tile-gameboy.png`, `icons/user-tile-cga.png`

The pixel-art tile remapped by brightness into four levels: a green-monochrome
handheld palette, and CGA's black, magenta, cyan and white. Offered with the pixel
art and the photo in User Accounts' Change my picture.

## Screenshots

`shots/site.webp` (1600 × 1000), `shots/site-800.webp` (800 × 500)

Captured from this portfolio itself, running. Real evidence, not a mock-up. `npm run shot`
(`scripts/site-shot.ts`) builds the site, serves it and drives headless Chrome into one fixed
state: Spanish, Azul, CRT off, reduced motion, with About me, My Projects and cmd.exe after
`whoami` open. It opens nothing that names the employer (Movie Maker, `experiencia`, CV.pdf).
Chrome encodes the WebP itself at quality 82. Rerun it after any visible change to the desktop. The
thesis project has no public address, so it ships no screenshot rather than a
fabricated one.

`shots/firedrift.webp` (1280 × 720) is FireDrift's feed as its own team captured it; see below.

## FireDrift

`video/firedrift-demo.mp4` (1280 × 720, 2:29), `video/firedrift-demo.webp`,
`video/firedrift-demo.es.vtt`, `video/firedrift-demo.fr.vtt`,
`photos/firedrift-{feed,watch,butler,aws}-{640,1280}.webp`, `shots/firedrift.webp`

The team's own work, from the project's MIT repository (github.com/juanlo7/FireDrift-AmazonDeveloper):
the demo video the team edited and narrated, recorded on the Vega Virtual Device, re-encoded at 720p
(H.264, CRF 26, AAC 96 kb/s); its poster, a frame of that video at 1:13 (the butler suggesting a title, before any caption), exported as WebP at quality 80; the stills of the feed, Watch now
and the butler, and the AWS diagram taken from the video at 2:03.9, scaled to 1280 and 640 px wide. The
butler is the team's own Blender character. The video carries its English captions in the picture; the
Spanish and French tracks translate the narration line by line, timed from the composition's own voice
timings. Posters, synopses and streaming data on screen come from TMDB (JustWatch data): this product
uses the TMDB API but is not endorsed or certified by TMDB.

## Junction 2026 and Grabbit

`photos/junction-{team,table,airport,helsinki-street,helsinki-park}-{640,1280}.webp`

Juan's own photographs from the trip to Junction 2026 (Espoo and Helsinki, November 2026): the team
with the flag in front of the event's "European Tech Renaissance" backdrop, the team's table at the
venue, three of the team at the airport, and two streets in Helsinki. Juan approved each one for the
site, and everyone pictured agreed to appear. Scaled to 1280 and 640 px wide with ffmpeg's Lanczos
(the airport photo, 1200 px wide, is scaled up to 1280 to keep the pair's widths), exported as WebP
at quality 80 (70 for the two street photos), with all metadata removed, location included.

`shots/grabbit.webp`

Grabbit's start screen at https://www.grabbit.cloud, the team's own deployment of its MIT-licensed
project (github.com/JJavierBS/Grabbit), captured at 1280 × 720 with headless Chrome on a fresh
profile, so the guided demo's first card shows. WebP at quality 80.

`video/grabbit-pitch.mp4` (1280 × 720, 1:23), `video/grabbit-pitch.webp`,
`video/grabbit-pitch.en.vtt`, `video/grabbit-pitch.es.vtt`, `video/grabbit-pitch.fr.vtt`

The team's pitch video, published on its own YouTube channel ("Grabbit Cloud", youtu.be/63DRjFkbU_A),
downloaded at 1080p and re-encoded at 720p (H.264, CRF 26, AAC 96 kb/s, metadata removed). Its poster
is the frame at 0:24.5 ("Meet Grabbit"), WebP at quality 80. The narration is not captioned in the
picture, so all three languages have a track: the English transcribed with WhisperX (large-v3) and
checked against the video, timed from its word timestamps; Spanish and French translate it line by
line. Cala's entity graph and the Slush 2026 data on screen are Cala's.

## The CV

`juan-lopez-bravo-cv.pdf`, `juan-lopez-bravo-cv-en.pdf`, `juan-lopez-bravo-cv-fr.pdf` — Juan López Bravo's CV. Generated from `src/content/cv.ts`
by `npm run cv` (`scripts/cv-pdf.ts`, printed with headless Chrome), so the download
and the portfolio state the same facts. Regenerate it after any change to `cv.ts`.

`og.png`, `og-en.png` and `og-fr.png` — the link-preview cards, one per language, rendered from `cv.ts` by `npm run og` (`scripts/og-card.ts`,
headless Chrome): the landing's title wall, set with `src/landing/landing.css`, the Schibsted
Grotesk files above and `landing/juan-600.webp`. Nothing in it is drawn by hand.
