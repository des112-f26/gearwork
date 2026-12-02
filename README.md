# Gearwork

**A mobile clock where every hour is an era of Korean history, told by a brass movement you can watch turn.**

Gearwork rings its dial with the native Korean hour words, 한 시 to 열두 시, and gives each hour one period of Korean history, from Gojoseon at one o'clock to modern Korea at twelve. The clock sits inside a traditional Korean wall clock case with a hanok roof, dancheong colors, black lacquer and a swinging brass pendulum, and a working gear train turns behind the hands. Tap any era to read a short history, step Earlier and Later through time, and switch between Flat and Dimensional finishes.

Final project for DES 112, UC Davis, Fall 2026, by John Sung.

## Live links

- **Live demo:** https://des112-f26.github.io/gearwork/app/
- **Documentation website:** https://des112-f26.github.io/gearwork/
- **Repository:** https://github.com/des112-f26/gearwork

Built for an iPhone-sized screen (390 × 844). On an iPhone, open the demo in Safari, tap Share, then Add to Home Screen.

## Folder layout

```
README.md        this file
src/             the app's source code (a single HTML file with inline CSS, SVG and JavaScript)
docs/            everything GitHub Pages serves
  index.html     the documentation website
  assets/        images, icons, wordmark, QR code and the app screen recording
  app/           the working demo
```

GitHub Pages is set to deploy from the `main` branch, `/docs` folder.

## Tools

- HTML, CSS, SVG and vanilla JavaScript, with no build step and no libraries
- Claude, for writing the code through iterative prompting
- Are.na, for the research board
- GitHub and GitHub Pages, for hosting
- Fonts from Google Fonts: Cormorant Garamond, Noto Serif KR, Space Grotesk, JetBrains Mono

## Research behind it

The app came from five user interviews, five examples of cultural time (Prague's astronomical clock, Dalí's melting clocks, the pendulum clock, Korea's 자격루 water clock, and Korean hour counting), and five Are.na sketches. The documentation website shows how each key choice traces back to that research.

## How I used AI

I designed by writing. I described the app to Claude in prompts, looked at what came back, and rewrote the prompt each round, for about five versions until I ran out of credits. Claude wrote the HTML, CSS, SVG and JavaScript for the app and the documentation site, and helped draft the history text and the site's wording. The concept, the Korean history lens, the research, the sketches and the design decisions are mine, and I checked the history and the Korean myself.

## Credits

- Design, research and direction: John Sung
- Code: written with Claude (Anthropic)
- Fonts: Google Fonts, under the SIL Open Font License
- Are.na board images belong to their original photographers and artists, including Salvador Dalí's *The Persistence of Memory* (1931)
