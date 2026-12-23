# Christmas card from Alikor

An animated Christmas and New Year card that opens in the browser. Tap the gold **AO** seal and a royal blue envelope opens in a snowflake of light, a greeting writes itself on the card, and a golden snow globe rises with a personal message.

It works on phones and desktops. It is plain HTML, CSS and JavaScript, with no framework and no build step.

<p align="center">
  <img src="assets/envelope-blue.jpg" alt="Royal blue envelope closed with a blue wax seal marked AO in gold" height="420">
  &nbsp;&nbsp;
  <img src="assets/globe.webp" alt="Golden snow globe with a snowy, lit house inside and the name Alikor on its base" height="420">
</p>

## What happens

1. **Tap the seal.** The initials glow, the music fades in, and a gold pattern of poinsettias, holly and snowflakes ripples across the envelope.
2. **The envelope opens.** The flap slides out from under the seal while a gold snowflake opens behind it, then breaks into drifting gold snow.
3. **The greeting appears.** "Merry Christmas and Happy New Year" writes itself on the card, then moves down with it.
4. **The snow globe rises.** The full message fades in beside or below it. Tap the globe to shake up the snow.

"Open the card again" replays it from the start. The note button in the top corner turns the music on or off.

## Run it on your computer

Clone or download this repository, then open `index.html` in a browser. To view it through a local server instead, run this in the project folder (needs Python 3):

```
python -m http.server 8000
```

Then go to <http://localhost:8000>.

An internet connection is needed for the Google Fonts. Without one, the card uses similar fonts from the device.

## Put it online with GitHub Pages

1. Push `index.html` and the `assets` folder to the top level of the repository.
2. On GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then your main branch and the `/ (root)` folder, and save.

GitHub shows the card's link on that page once it is ready. Anyone with the link can open the card and read the message.

## Make it your own

Everything below is in `index.html`.

| To change | Edit |
| --- | --- |
| The greeting | The `<h1 class="greeting">` text |
| The message and signature | The paragraphs inside `<div class="note">` |
| How long the greeting stays up | `READ=5.2` (seconds) |
| Brightness of the light | `GLOW=1` (lower is softer) |
| Timing of the opening | The values in `const LIGHT` (seconds from the tap) |
| Music volume | `VOLUME=.7` (0 to 1) |
| Text and accent colours | `--cream`, `--gold` and `--ink` at the top of the styles |

The envelope's blue, the AO initials and the name on the globe are part of the images and video. Changing them means replacing those files in `assets`.

## Files

```
index.html               The whole card: page, styles and script
assets/
  unfold.mp4             Envelope unfolding
  unfold.jpg             First frame of that video
  envelope-blue.jpg      Closed envelope, shown first
  open.jpg               Open envelope, used if the video cannot play
  backdrop-blue.jpg      Paper background around the envelope
  flap.webp              Envelope flap
  inside.webp            Envelope with the flap raised
  seal.webp              AO wax seal
  ao-glow.webp           Glow on the initials
  ao-rays.webp           Rays from the initials
  flake.webp             Snowflake of light
  pattern.svg            Gold Christmas pattern
  globe.webp             Snow globe
  silent-night.mp3       Music
```

## Good to know

- **Reduced motion:** if a device is set to reduce motion, the card skips the light and envelope animation and goes straight to the greeting.
- **Slow connections:** if the video is still loading when someone taps, the seal keeps glowing for up to 7 seconds. If the video never loads, or the phone will not play it, the card opens with still images instead.
- **Privacy:** the card has no analytics and sets no cookies. It remembers only the music on/off choice, in the visitor's own browser. Fonts load from Google Fonts.

## Credits

- **Music:** "Silent Night" (Franz Xaver Gruber, 1818; public domain), in a music-box arrangement generated for this card.
- **Fonts:** [Pinyon Script](https://fonts.google.com/specimen/Pinyon+Script) and [Gilda Display](https://fonts.google.com/specimen/Gilda+Display), from Google Fonts.
- **Design and message:** Alikor Onyinx. Built with [Claude Code](https://claude.com/claude-code).
