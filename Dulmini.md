# Portfolio: project guide and handoff notes

This is the personal portfolio site of Dulmini Abeyweera, a UX/UI and product designer. Read this file first when you pick up the work, in a new Claude account, a new session or anywhere else.

## Quick facts

| | |
|---|---|
| **Repo** | GitHub `Dulmini07/my-portfolio`, default branch `main` |
| **Stack** | Plain static HTML, CSS and vanilla JS. There is no framework, no build step and no `package.json`. |
| **Hosting** | The Vercel project `my-portfolio` is linked to the repo. **Every push to `main` deploys to production automatically.** Other branches get preview deployments. |
| **Pages** | `index.html` is the main one-page portfolio. `lanka-property-case-study.html` is a case study page, linked from the Projects section. |
| **Run locally** | Open `index.html` in a browser, or serve the folder (for example `python3 -m http.server`) and visit `http://localhost:8000`. |

## File layout

```
index.html                         # the whole portfolio: one <style> block, the markup, one <script> block (~900 KB, many images inlined as base64)
lanka-property-case-study.html     # case study page (dark theme only, has its own :root tokens)
images/safewalk-cover.png          # SafeWalk project thumbnail
images/lanka-study/slice-01..14.webp   # case study images
profile-portrait.png               # hero portrait
```

**Unused files.** Nothing references these any more. `Woman_typing_on_laptop_7aeaa987_1080p.mp4`, `cafe-foreground.png` and `portfolio-laptop-screen.png` were left over from the café intro. The rest are from an older "luxury door" intro: `luxury-door-*.png`, `luxury-gloved-hand.png`, `luxury-welcome-sign.png`, `door-latch.wav`, `da-monogram-calligraphy.png`, `Woman_sitting_at_desk_in_1080p_*.mp4` and `Screenshot 2026-10-24 185537.png`. They can be deleted to shrink the repo, but check with Dulmini first.

**Working with `index.html`.** It's very large because some CSS lines hold base64 images, such as the service card art (`.svc-card.art-*`) and the Lanka thumbnail. Never print the whole file. Search with `grep -n`, read with `cut -c1-200`, and make exact, targeted edits.

## Structure of `index.html`

**CSS** (in `<style>`, numbered comment sections):
- `0. ROOT VARIABLES`: the design tokens (`--bg`, `--card`, `--text`, `--text-dim`, `--border`, `--accent-1` `#EE0661`, `--accent-2` `#C40450`, `--accent-glow`).
- Then, in order: cursor, loader, ambient background, navbar, cinematic intro, buttons, hero, section headers, about, experience timeline, skills, tools, projects, services carousel, certificates, contact, footer.
- `18. THEME TOGGLE` and `19. LIGHT THEME` are at the end of the style block.

**Markup, top to bottom:**
1. `#loader`, progress bar, custom cursor, particles.
2. `<header id="header">`: logo, `.nav-links`, and `.header-actions`, which holds the navbar theme toggle and the hamburger.
3. `#cinematic-track` / `#cinematic-stage`: the scroll-driven cinematic intro, built with no libraries or video. The track is 300vh tall, about two screens of scrolling. Scroll progress `p` drives one shot, **"through the o"**:
   - **0–0.06 title:** "Shaping ideas into *experiences*" over a canvas starfield (the faint perspective grid was removed at her request). Dulmini loves this part; keep it.
   - **0.06–0.90:**
     - The title scales up around the **o in "into"** (`#ixO`), whose counter opens as a glowing portal (`#ixPortal`).
     - Through the portal you see a live copy of the real hero (`#ixReveal`, cloned from `#home` by the script, with its typed role mirrored).
     - The other letters fade, the o's rim turns dark raspberry and then melts away, and the stars warp out of the portal.
   - **0.90–1:** the portal has filled the screen. At the end the stage is removed over the identical real hero, so the swap is invisible.
   - The portal centre comes from Outfit 800 metrics: .287em right and .7525em down from the o's box, radius .093em, in `measure()`. If the headline font changes, re-measure these numbers.
   - Sound: "Sound on" plays an ambient pad generated with Web Audio, so there is no audio file.
   - The intro always stays dark, but the portal shows the light hero in light mode.
   - Earlier versions Dulmini rejected: four chapters (Research/Structure/Craft/Experience, too much scrolling) and a floating portfolio screen with UI fragments (not different enough).
4. `#home` (hero): the theme switch, "Hi, I'm Dulmini Abeyweera", the typing role line, CTAs and the portrait.
5. `#about`, `#experience`, `#skills`, `#tools`, `#projects`, `#services` (carousel), `#certificates`, `#contact`, then the footer and `#backToTop`.

**JS** (one `<script>` at the end of `<body>`, plus a tiny theme bootstrap script in `<head>`):
- The theme toggle logic comes first, followed by the loader, cursor, nav/scroll, typing effect (`const roles = [...]`), reveal-on-scroll, carousel, sound toggle and the cinematic intro controller.

## Theme system (dark and light)

- Dark is the default. Light mode is `html[data-theme="light"]`, defined in section 19. It was redesigned to look calmer and more professional:
  - A warm paper background `#F7F5F2`, white cards with hairline borders and soft neutral shadows (`--shadow-sm` / `--shadow-md`), and ink text `#15131A`.
  - Pink is a refined raspberry accent (`--accent-1` `#D4145A`, `--accent-2` `#A50E47`).
  - No pink glows, particles or noise.
  - Buttons: the primary button is ink (`--ink`) and turns raspberry on hover. The outline button is white with an ink border.
  - The portrait sits in a soft blush-neutral circle.
- **In light mode, the Services section uses the light page background, like every other section.** The service artwork has dark backgrounds baked in, so the cards stay dark tiles with soft neutral shadows. Side cards are dimmed with `filter`, not faded with `opacity`, because a faded dark tile looks grey on a light page. The cinematic café intro stays dark in both themes.
- The choice is saved in `localStorage` under the key `portfolio-theme`. A small script in `<head>` applies it before first paint, so the page never flashes the wrong theme.
- **There is one toggle:** `#navThemeToggle`, the round icon button in the navbar (a sun in dark mode, a moon in light mode). It has the class `.js-theme-toggle`, and the script drives every element with that class. The hero used to have a second pill switch; Dulmini had it removed. Switching cross-fades with the View Transitions API where the browser supports it.
- **To theme a new component:** use the CSS variables. If you have to hard-code a dark colour, add a matching `html[data-theme="light"] …` override in section 19.

## Design conventions

- Fonts: Outfit for display text and headings, Plus Jakarta Sans for body text (Google Fonts).
- The accent is a pink-magenta gradient (`--accent-1` to `--accent-2`). In light mode, `--accent-glow` becomes `#C40450` so small text stays readable.
- Content fades in on scroll with `.reveal` (and `.reveal.left` / `.reveal.right`), which become visible when they get `.visible`.
- The page uses a custom cursor (`cursor:none` on the body), except on touch and mobile widths.
- It respects `prefers-reduced-motion`: the cinematic intro is hidden, and so are the transitions.

## Change history so far

1. **Light theme and hero toggle.** Merged into `main` through `Dulmini07/my-portfolio#1` and deployed to Vercel. This also fixed a bug where the hero was pushed off-screen under `prefers-reduced-motion`.
2. **Navbar toggle, and new role text.** Branch `claude/tender-galileo-nfbkni`, commit `63dec82` "feat(theme): add navbar theme toggle; refresh hero role text".
   - Adds the navbar icon toggle that stays in sync with the hero switch.
   - The hero typing line now cycles **UX Designer → Product Designer → UX Researcher**.
   - **Status: pushed to that branch, NOT yet merged into `main`, so it isn't live yet.** To ship it, open a PR from that branch into `main` and merge it, and Vercel deploys automatically.

3. **Contact form fields.** Same branch.
   - "Your Name", "Your Email" and "Your Message" are now outlined, filled fields with rounded corners, a hover state and a pink focus ring. The label floats inside the box.
   - Field colours come from the tokens `--field-bg`, `--field-bg-focus`, `--field-border` and `--field-border-hover`, which have light-theme values in section 19.
   - Labels are linked to their inputs with `for`/`id`. The floating label uses `placeholder=" "` with `:not(:placeholder-shown)`, so it no longer drops back over the text while an email is half typed.

4. **Contact form sends real email.** The form `#contactForm` posts with AJAX to FormSubmit (`https://formsubmit.co/ajax/dulminiabeyweera688@gmail.com`), a free service for static sites that needs no backend and no API key.
   - Hidden inputs set the email subject (`_subject`), the table layout (`_template`) and turn off FormSubmit's captcha page (`_captcha=false`). `_replyto` is set to the visitor's email so that replying from Gmail answers them directly.
   - A hidden `_honey` field catches spam bots.
   - The page validates fields itself, with inline errors, and shows "Sending…", a success message (and clears the form) or a failure message (and keeps the text).
   - **One-time activation:** the first message sent from the live site makes FormSubmit email the inbox an "Activate Form" link. Nothing is delivered until that link is clicked. Messages from before activation are not delivered, so send a test message once activation is done.
   - **Optional:** after activation, FormSubmit's email offers a random alias string. Replacing the email in the form's `action` with that alias keeps the address out of the HTML for spam bots.
   - The JS is in the "CONTACT FORM" block at the end of the main `<script>`.

5. **Footer social links.** LinkedIn, Behance and Dribbble now link to the real profiles and open in a new tab. They're white outlined circles that fill with the site accent on hover. Dulmini chose this over brand-coloured tiles.
6. **Services carousel loops endlessly.** The JS clones the full card set on both sides of `#svcTrack`. After sliding onto a clone, it jumps without animation to the matching original, using the `.no-anim` class on the track.
   - Autoplay: `DWELL = 2800` ms per card (about 0.8s of slide plus 2s on screen). The active dot fills as a progress bar, using the `--p` CSS variable.
   - Pauses on hover, on keyboard focus, when less than 35% of the carousel is on screen, and when the tab is hidden. There's no autoplay under `prefers-reduced-motion`.
   - Hover: pointing at the centre card pauses autoplay (`:hover` checked every frame). Pointing at the right or left card brings it to the centre at once, where it waits the normal dwell time. That's one step per hover (`hoverLock`): the pointer has to come back over the centre card, or leave the carousel, before it moves again. The zones are worked out from the pointer's x position.
   - Navigation: click either side card, the ← → buttons (`#svcPrev` / `#svcNext`), the dots, swipe or drag, or the arrow keys.

7. **Light theme redesign, and the hero switch removed.** See the "Theme system" section above.

8. **Light Services card trial (decided: keep dark cards).** A white UX Research card with inverted artwork was tried and then removed at Dulmini's request. All service cards stay dark tiles in both themes. The fix from that change stays: the carousel re-centres when its own width changes (`ResizeObserver`), so cards don't end up off-centre after switching theme.

9. **Alternating section tones (tried, then removed).** Two light-mode background tones per section were tried. Dulmini preferred the single paper background (`--bg` `#F7F5F2`) for every section, so keep it that way.

10. **New cinematic intro, "through the o".** It replaced the café video intro, after two earlier versions. See item 3 under "Page structure".

## Open ideas and to-dos

- [ ] Merge the navbar toggle branch into `main` (see item 2 above).
- [ ] The "Download CV" button in the hero points to `href="#"`. Add the CV PDF and link it.
- [ ] `lanka-property-case-study.html` has no light theme or toggle yet. Reuse the same approach: the `data-theme` attribute, the `localStorage` key `portfolio-theme` and the bootstrap script in `<head>`.
- [ ] Remove the unused assets listed above, after checking with Dulmini.
- [ ] Projects card 03 (Land and Asset Valuation System) has no thumbnail image yet; it only shows a placeholder.

## Working agreements

- **Merging:** Dulmini wants finished changes merged into `main` without being asked each time. Open a PR from the working branch and merge it, and Vercel deploys automatically.

- Check visual changes in a browser at desktop width (about 1440px) and mobile width (about 390px), in **both** themes.
- Keep everything in plain HTML, CSS and JS. Don't add a framework or a build step unless Dulmini asks for one.
- Use descriptive commit messages in the existing style (`feat(scope): …`, `fix(scope): …`).
