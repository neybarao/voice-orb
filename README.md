# Voice Orb

An animated WebGL2 orb that reacts to voice: the user's (microphone) and the AI's as it answers. Built for voice interfaces, with four states, four visual styles and light and dark themes. The page is for exploring the look, exporting videos for mockups and exporting ready-to-use code for the app.

**Site:** https://www.neybarao.com/voice-orb/

## States

| State | Shape | Reacts to |
|---|---|---|
| `idle` | sphere | the user's microphone (calm breathing when the mic is off) |
| `speaking` | sphere | the AI voice (a demo voice when no AI audio is playing) |
| `thinking` | ring | nothing, it moves on its own |
| `error` | ring in black and white | nothing |

- Any state eases into any other in 1.4 s, from wherever the orb is, even mid-transition.
- Colour shows who is talking: the AI speaking makes the orb bluer, the user talking makes it redder.
- When it appears, the orb plays an opening: it starts small and spins up to full size (about 1.4 s). With "reduce motion" turned on in the system, the opening is skipped.

## Styles

| Style | Look |
|---|---|
| `dots` | a sphere of lines made of small dots |
| `glass` | glass with ribbons of light inside. In dark, an intense glow with bloom; in light, a clear bubble with a thin coloured rim and a glow that takes the colour of each part of the rim |
| `pearl` | a frosted, milky sphere with a twisted sheet of ink turning inside |
| `silk` | a full-screen variation in the same family as Pearl |

## Themes

- `auto` follows the system (or the `data-theme` of the page hosting the orb), `light` forces light and `dark` forces dark.
- On the page, the light background is white and the dark background is a very dark blue, almost black.

## Using the page

Controls in the bottom bar:

- **Use microphone** turns on your microphone (Idle reacts to your voice).
- **AI voice** loads an audio file that plays the part of the AI voice (Speaking reacts to it).
- **Sensitivity** (0.3 to 6), **Size** (0.4 to 1.6) and **Speed** (0 to 3).
- **Copy link** copies the address with the current settings. **Play intro** replays the opening.
- Style, state and theme in the buttons below.

Settings are saved in the browser and also written to the address. URL parameters:

| Parameter | Values |
|---|---|
| `orb` | `dots`, `glass`, `pearl`, `silk` |
| `state` | `idle`, `speaking`, `thinking`, `error` |
| `theme` | `auto`, `light`, `dark` |
| `sens`, `size`, `speed` | numbers in the ranges above |
| `edges` | `solid` turns off the broken edges of the Glass ribbons |
| `sat` | Glass saturation in dark (default 1.45, max 3) |

Example: `https://www.neybarao.com/voice-orb/?orb=glass&theme=light&state=thinking`

The page can also be controlled from the browser console:

```js
voiceOrb.setState('speaking');      // 'idle' | 'speaking' | 'thinking' | 'error'
voiceOrb.state;                     // current state
await voiceOrb.useMicrophone();     // user's voice -> Idle
voiceOrb.stopMicrophone();
voiceOrb.attachAIVoice(audioEl);    // <audio>/<video> or a MediaStream (e.g. WebRTC) -> Speaking
voiceOrb.playIntro();
```

## Export video (for mockups)

The **Export video** button renders a square, seamlessly looping video of the current style.

| Option | Values |
|---|---|
| Clip | one state (Idle, Speaking, Thinking, Error), Transition (from one state to another), All 4 states (one file per state), Full loop, Intro |
| Idle voice | Nobody talking (calm breathing) or User talking (reacts as if the user were speaking) |
| Background | Black (dark look) or White (light look, #FFFFFF background) |
| Video size | 720, 1080 or 1440 px |
| Frame rate | 30 or 60 |
| Loop length | 6, 8 or 10 s |
| Dot size | 1×, 2× or 3× (Dots only; 2× reads well when the video is shown small in Figma) |

Output is MP4 (H.264) when the browser supports it, otherwise WebM (VP9).

## Export code (app integration)

The **Export code** button downloads `voice-orb.js`: a `<voice-orb>` web component, one file with no dependencies, with the page's current settings built in (style, theme, starting state, sensitivity, size, speed and, optionally, a background colour). It works in plain HTML, in Ionic (Angular, React or Vue) and in native apps through Capacitor, since it only needs a WebView with WebGL2.

```js
import './assets/voice-orb.js';     // once, e.g. main.ts
```

```html
<voice-orb></voice-orb>                                  <!-- uses the exported look -->
<voice-orb orb="glass" theme="light" state="idle"></voice-orb>
```

```js
const orb = document.querySelector('voice-orb');
orb.state = 'thinking';             // or orb.setState('thinking'); eases over 1.4 s
await orb.useMicrophone();          // user's voice -> Idle (on iOS, call it from a tap)
orb.stopMicrophone();
orb.attachAIVoice(audioEl);         // <audio>/<video> or a MediaStream -> Speaking
orb.detachAIVoice(audioEl);
orb.playIntro();                    // replays the opening
orb.destroy();                      // frees WebGL when the orb is gone for good
```

### Attributes

All optional; they override what came from the page.

| Attribute | Values |
|---|---|
| `state` | `idle`, `speaking`, `thinking`, `error` |
| `orb` | `dots`, `glass`, `pearl`, `silk` |
| `theme` | `auto`, `light`, `dark` |
| `sens` | 0.3 to 6 |
| `size` | 0.4 to 1.6 (1 = same framing as the page) |
| `speed` | 0 to 3 |
| `background` | hex colour, e.g. `#0b0f1a` |
| `intro` | `off` skips the opening when the element appears |

### Background

- **Light with no `background`:** transparent. The bubble and its glow sit on top of whatever is behind (colour, gradient or image). Applies to Glass and Dots; Pearl and Silk still paint their background.
- **With `background`:** paints that colour. Use it to match the app screen.
- **Dark:** always paints its background (the theme colour or `background`).

### Size

The orb fills the element. By default the element is 100% wide and square; set `width` and `height` in CSS to change it. `size` scales the orb inside that box.

### Ionic and Capacitor

- **Ionic Angular:** add `CUSTOM_ELEMENTS_SCHEMA` to the component or module that uses `<voice-orb>`.
- **Capacitor:** the microphone needs the native permission: `NSMicrophoneUsageDescription` in the iOS `Info.plist` and `RECORD_AUDIO` in the Android manifest.

## Running locally

Both exports need the page served over http (the site or the local server), not opened directly as a file.

- Double-click `serve.command` (the first time: right-click > Open, because of the macOS warning).
- Or in Terminal, inside the folder: `node serve.mjs`
- Opens at http://localhost:8765. To stop, close the Terminal window or press Ctrl+C.

## Publishing

Every push to `main` publishes the site through GitHub Actions (the "Deploy to GitHub Pages" workflow).

## Files

| File | Contents |
|---|---|
| `index.html` | the whole page: HTML, CSS, WebGL2 shaders and JS |
| `orb-component.template.js` | the web component logic used by Export code |
| `vendor/mediabunny.min.mjs` | video export encoder |
| `serve.mjs`, `serve.command` | local server |

## Working on the code

- Shaders are copied from the page at Export code time, so the component draws exactly like the page. If you change `advanceMorph`, `liveSpeak` or the rendering on the page, mirror it in `orb-component.template.js`.
- Glass light and dark have separate render paths (`renderGlassLight` and `renderGlass`). When changing one, compare the other before and after.
