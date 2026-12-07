<div align="center">

<img src="docs/brand/bridge-logo.png" width="96" alt="Bridge logo" />

# Bridge

**AI mental health support with a real person one tap away.**

A clickable prototype of a support app that is honest about being an AI,<br/>
shows what help is open right now, and only remembers what you choose.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![No build step](https://img.shields.io/badge/No_build_step-1F5C45?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/License-MIT-60A5FA?style=for-the-badge)

**[Try the live prototype](https://josephdavisc.github.io/info356-bridge/)** · **[See every screen](https://josephdavisc.github.io/info356-bridge/frames/)** · **[Meet the team](#team)**

<br/>

<img src="docs/hero.webp" alt="Three Bridge screens: the Support tab, the handoff sheet, and the next-morning memory review" />

<sub>Everything in the prototype is made up: the people, the messages, the counselor and the wait times. Nothing is sent, saved or called.</sub>

</div>

<br/>

## Why we built it

More people talk to AI chatbots when they feel stressed, lonely or low, because therapy is expensive and hard to get. Most of these apps were not built with clinical input. In one Stanford test, a user hinted at suicide and two chatbots answered by listing tall bridges.

We built Bridge for INFO 356 at the University of Washington. We started from The Path, a real AI therapy app launched in 2026, and asked what it would take to make that kind of app safer, more private and cheaper. Bridge has three features, one for each of those gaps: **Human Handoff**, **Memory You Control** and **Fair Price**.

Another group then critiqued our first design, and we rebuilt two of the features. Both redesigns are below.

> Bridge is a class prototype, not a medical product. It does not replace a therapist or a crisis line.

<br/>

## The redesigns

### 1. Human Handoff

<img src="docs/before-after-handoff.webp" alt="Before and after of the handoff sheet, plus the new screen for texting someone you trust" />

- Options are **sorted by what helps fastest right now**, with live wait times and open or closed status.
- When campus counseling is closed, you can **book a time for tomorrow** instead of hitting a dead end.
- New: **text someone you trust**. Bridge suggests a short message, and nothing is sent until you tap Send.

### 2. Memory You Control

<img src="docs/before-after-memory.webp" alt="Before and after of the memory prompt: paused during a hard night, then reviewed the next morning" />

- During a hard conversation Bridge **pauses "Save to memory?" prompts** and says so.
- The next morning it asks once, with **Save, Don't save or Remind me later**. No answer means nothing is saved.
- The Memory tab shows everything Bridge keeps, with edit, delete with undo, download and delete everything.

<br/>

## Every screen

All 23 screens, grouped by flow, rendered live from the prototype. **[Open the All screens page](https://josephdavisc.github.io/info356-bridge/frames/)** to scroll through them.

<img src="docs/all-screens.webp" alt="The All screens page showing the Human Handoff flow" />

<details>
<summary><b>More screenshots</b></summary>
<br/>
<table>
  <tr>
    <td width="33%"><img src="docs/onboarding.webp" alt="Onboarding" /></td>
    <td width="33%"><img src="docs/counselor-queue.webp" alt="Counselor line with a wait time" /></td>
    <td width="33%"><img src="docs/paused-memory.webp" alt="Save prompts paused" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Onboarding</sub></td>
    <td align="center"><sub>An honest wait time</sub></td>
    <td align="center"><sub>Save prompts paused</sub></td>
  </tr>
  <tr>
    <td><img src="docs/memory.webp" alt="What I remember" /></td>
    <td><img src="docs/support.webp" alt="Support tab" /></td>
    <td><img src="docs/plan.webp" alt="Your plan" /></td>
  </tr>
  <tr>
    <td align="center"><sub>What I remember</sub></td>
    <td align="center"><sub>Support</sub></td>
    <td align="center"><sub>Pay what you can</sub></td>
  </tr>
</table>
</details>

<br/>

## Demo

<div align="center">
<img src="docs/demo.gif" alt="Prototype tour: onboarding, a hard night with the handoff sheet, the counselor line, texting someone you trust, a counselor joining, and the next-morning memory review" />
</div>

### Things to try

The panel next to the phone has shortcuts to each scene. In the chat you can tap a suggestion or type your own message.

| Try this | What happens |
|---|---|
| **Night: hard moment**, then send the suggested message | Bridge says it is an AI and opens the handoff sheet |
| Pick **Chat with a licensed counselor**, then **Keep talking** | A banner holds your place and turns into "Join" when the counselor is ready |
| Type something about your mom or money after that | Save prompts pause, and the item waits in Memory under "To review" |
| **Next morning** | Bridge asks about last night, then offers a mood check-in |
| **Calm chat**, then a suggestion | Bridge asks "Save to memory?" right away, because nothing is wrong |
| **Plan**, then **Verify** | Student verification sets Plus to $0 |

<br/>

## Run it locally

There is nothing to install and no build step.

```bash
git clone https://github.com/JosephDavisC/info356-bridge.git
cd info356-bridge
python3 -m http.server 8000
```

Then open <http://localhost:8000> for the prototype, or <http://localhost:8000/frames/> for every screen. Opening `index.html` straight from the folder works too.

Adding `#night` or `#morning` to the URL jumps to that scene. `#rec` hides the shortcuts and shows a dot on each tap, which is how the demo was recorded.

## Deploying

The live site runs on GitHub Pages from `main` and `/ (root)`, so every push to `main` updates it. Any other static host works too. The favicon, app icons, web manifest and share image are already in `assets/`.

## Project structure

```
index.html          the whole app: markup, styles and script
frames/             every screen on one page
site.webmanifest    name, colors and icons for "Add to Home Screen"
assets/             favicon, app icons, share image, team photos
docs/               README images and the demo GIF
```

## Tech stack

Plain HTML, CSS and JavaScript in a single file. Icons are inline SVG. Screen transitions use the Web Animations API, and the motion respects "reduce motion" settings. Screenshots and the demo were captured with Playwright.

## Working on it together

1. Create a branch: `git checkout -b your-name/what-you-are-changing`
2. Edit `index.html` and check it in a browser, at desktop size and at phone width.
3. Open a pull request and ask someone on the team to look at it.

Keep the content made up. No real names, messages or health details go into the prototype.

<br/>

## Team

**INFO 356 Group 7**, University of Washington, Autumn 2026

<table>
  <tr>
    <td align="center" width="20%"><img src="assets/team/joseph.png" width="96" alt="Joseph Chamdani" /><br/><b>Joseph Chamdani</b><br/><a href="https://github.com/JosephDavisC">@JosephDavisC</a></td>
    <td align="center" width="20%"><img src="assets/team/winson.png" width="96" alt="Winson Teh" /><br/><b>Winson Teh</b><br/><a href="https://github.com/win719">@win719</a></td>
    <td align="center" width="20%"><img src="assets/team/kenneth.png" width="96" alt="Kenneth Wu" /><br/><b>Kenneth Wu</b><br/><a href="https://github.com/kennethwu30">@kennethwu30</a></td>
    <td align="center" width="20%"><img src="assets/team/jeremy.png" width="96" alt="Jeremy Tedja" /><br/><b>Jeremy Tedja</b><br/><a href="https://github.com/jeremytedja">@jeremytedja</a></td>
    <td align="center" width="20%"><img src="assets/team/hy.png" width="96" alt="Hy Ngo" /><br/><b>Hy Ngo</b></td>
  </tr>
</table>

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE)
