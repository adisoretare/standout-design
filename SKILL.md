---
name: standout-design
description: Use for anything people will look at - websites, landing pages, app screens, dashboards, portfolios, redesigns - and whenever something looks generic, AI-made or needs to look better.
---

# Standout design

Design at the level of the best sites on the web, without copying any of them.

This skill comes from opening 14 of the most awarded and admired sites in December 2026 and measuring them: type sizes, weights, spacing, color, motion. Numbers marked *measured* come from that. The table is at the end.

If the output format has its own rules (a design canvas, a slide type, a brand system, an existing codebase), those rules win on format. Use this skill for the design decisions.

## What the best sites share

1. **One idea that could only belong to this subject.** A trucking software site opens on a real truck that turns into the wireframe a machine sees. A racing driver's site hides his helmet under his face. A hardware maker opens on its product, huge, in the dark. Take the logo off and you still know whose site it is.
2. **Everything else is quiet.** One to three typefaces, never more. Around 11 text sizes on the whole page. Most use a single accent color or none.
3. **The craft is in the numbers.** Tight headlines, tinted neutrals, a single motion curve used everywhere.

They also share a weakness. A November 2026 study by DappaSol of 23 recent Awwwards winners found usability was the lowest jury score on every one, and accessibility the lowest developer score on nearly all. So the way to beat them is to match the idea and the craft, then be easier to use.

## Work in this order

### 1. Pin the brief

Write five lines for yourself. Infer what you can and state your assumptions. Ask only if you can't tell what the subject is.

- **Subject:** what it is, concretely
- **Reader:** who arrives, from where, in what mood
- **Job:** the one action or understanding the page exists for
- **Raw material:** real copy, photos, data, logo, product screens you actually have
- **Fixed:** anything the person already decided. Their words beat everything below.

### 2. Find the signature

This is the step that separates a memorable page from a tidy one, so spend real thought here before any code.

**Collect.** List 10 to 15 concrete things from the subject's world: tools, materials, documents, signage, packaging, units, gestures, places, sounds, the words insiders use. Specific nouns only. "Leash, tag, route map, muddy towel, key safe", not "trust, care, community".

**Turn five of them into page ideas.** Useful transformations:

| Move | What it means | Seen on |
|---|---|---|
| Show the thing itself | The product or place, huge, uncropped by marketing | Teenage Engineering, Apple, ERA Residence |
| Reveal what's underneath | One view becomes another as you scroll, hover or drag | Terminal Industries, Lando Norris |
| Put it to use | A piece of the product, in use, is the hero. Better still, let visitors try it | Linear |
| Borrow the subject's own document | Layout follows a ticket, score, chart, label, map, manual | The Pudding's issue-numbered shelves |
| Build a cast | A small set of characters or shapes that recur and react | MindMarket, Family |
| Make the name the image | The wordmark or one word becomes the picture | ERA Residence, Shift5 |
| Turn the logo into a system | The logo's geometry drives grid, motion and shape | Vercel |

**Kill the weak ones.** Drop an idea if:
- a competitor could use it unchanged (swap test)
- you can't describe it over the phone in one sentence
- you can't render it *well* with what you have. A brilliant idea with a clumsy drawing loses to a simple one done cleanly. If you have no photography, prefer type, data, interface, diagram or simple geometry over illustration of people, animals and hands.
- it was the first thing you thought of and the other four are safer versions of it

Pick one. Write it down as: *"The page is remembered for ___."* Everything after this serves that sentence.

**Carry it through.** The usual failure is a great first screen on top of an ordinary page. Plan at least three appearances before you build: the opening, a changed echo in the middle where it does a job (a line that becomes a timeline, a color that marks what matters), and a close that completes it. MindMarket's characters come back as you scroll. An echo is a variation, not a repeat.

### 3. Set the volume

Decide who speaks: the type or the subject. *Measured* at 1440px wide, the sites split into two camps, and mixing the two is what makes pages feel confused.

| | Type is loud | Subject is loud |
|---|---|---|
| Largest text | 7 to 14% of screen width (110 to 200px) | 2 to 6% (26 to 82px) |
| Use when | No strong image, a bold claim, a name worth shouting | You have a product, photo, tool or data worth looking at |
| Examples | MindMarket, ERA Residence, Shift5, United Carriers | Linear, Vercel, Apple, Teenage Engineering, Floema |

### 4. Lock the tokens

Write these as CSS variables before building any section, and use nothing outside them.

**Type**
- One family can carry a whole site (Floema does it with one weight). Add a second only for a clear job. Three is the ceiling.
- Set headlines at a line-height of about 0.85 to 1.1 (13 of 14 sites) and letter-spacing of -0.015 to -0.06em (12 of 14). The bigger and plainer the typeface, the tighter. Condensed and ornate faces need little or none.
- Go lighter than instinct. 10 of 14 set their biggest text at weight 600 or less. Size already gives the emphasis.
- Body text 16 to 20px, line-height 1.4 to 1.6, 45 to 75 characters per line. Small print no lower than 13px.
- Make jumps between levels obvious: at least 1.25x, and one jump on the page of 3x or more.
- Use `text-wrap: balance` on headlines, `pretty` on paragraphs, and tabular numerals wherever numbers line up.

Choose the typeface by the subject's voice, then check that it has the weights and characters you need. Starting points that are free and less worn out:

| Voice | Look at |
|---|---|
| Plain with character | Hanken Grotesk, Schibsted Grotesk, Familjen Grotesk, Rethink Sans |
| Loud, narrow, poster | Big Shoulders, Sofia Sans Extra Condensed, League Gothic, Antonio |
| Stretchy (use the width axis as a design tool) | Archivo, Anybody, Mona Sans, Roboto Flex |
| Reading and story | Newsreader, Literata, Source Serif 4, Libre Caslon Text |
| Dramatic contrast | Bodoni Moda, Gloock, Kalnia |
| Sturdy, workshop | Zilla Slab, Besley, Hepta Slab |
| Soft, friendly | Gabarito, Figtree, Fredoka |
| Technical | Martian Mono, Spline Sans Mono, DM Mono |

This table is a map, not a menu. If you used a face on the last project, use another. A common font is fine when the setting is deliberate: MindMarket won Site of the Month in Inter, set enormous at -0.06em on a green field.

**Color**
- Start from something real in the subject (a material, a uniform, a label, the place at a certain hour), not from "a nice palette".
- Tint the neutrals toward the brand. *Measured* near-blacks: olive `rgb(40,44,32)` for Lando Norris, teal `rgb(5,36,36)` for Terminal, navy `rgb(23,35,59)` for ERA Residence.
- Give each color a job: ground, surface, ink, quiet ink, accent, and one for state. If a color has no job, delete it.
- Decide the accent's area. Either a pinch (buttons and one detail) or a flood (a whole section). The timid middle looks unfinished.
- Body text needs 4.5:1 contrast, large text and controls 3:1. Check it with numbers.

**Space and shape**
- Use one spacing scale (4, 8, 12, 16, 24, 32, 48, 72, 112, 160). Space inside a group is always clearly smaller than space between groups.
- Pick a radius logic and hold it. Linear and Vercel use 6 to 8px for controls, about 20px for panels, full pill for buttons. Teenage Engineering uses none. Same radius on everything is the look of nobody deciding.
- Prefer one depth cue: border, shadow, or a change of ground. Not all three.

### 5. Compose the page

Sketch two or three layouts in words or ASCII before choosing. Then:

- **First screen:** the signature, what this is in plain words, and one clear action. A stranger should be able to say what it is in five seconds.
- **Order sections as an argument:** the claim, then the proof, then how it works, then what it costs or takes, then the ask. Cut any section that repeats another.
- **Change the rhythm.** No two neighboring sections share the same structure. Alternate dense and open, full-width and contained, light and dark. At least one section should break the main column.
- **Align hard.** Few vertical edges, shared by everything. Left-aligned text is the default. Center only short, ceremonial moments.
- **Make empty space a decision.** Space around one strong thing reads as confidence. A column that stops halfway while its neighbor runs on reads as unfinished. Recompose it so both sides hold weight.
- **Replace the reflex card row.** Match the layout to what the content is:

| Content | Better than three equal cards |
|---|---|
| Features of one thing | The thing itself, annotated |
| Comparable options | A real table |
| Steps in time | A timeline, route or numbered sequence |
| Mixed importance | One large, the rest small |
| Many small facts | A dense list or spec sheet with fine rules |
| Proof | One full quote with a name, set big |
| A process or system | A diagram that uses the real nouns |

### 6. Make the images

Don't ship gray boxes, stock blobs, or a caption promising a photo. If you have no real imagery, build something true in code: a working interface with believable data marked as sample, a chart from real figures, a map, a diagram, an enlarged detail, or type as image. Ask for real photos where only a photo will do (food, people, places), and design so the page still works until they arrive.

### 7. Add motion last

- One orchestrated moment, usually the signature. The rest is feedback.
- *Measured* speeds: 100 to 200ms on product sites such as Linear, Vercel and Family; 400 to 800ms on most award sites. Keep everyday interface motion under 300ms and save the slow speeds for the one big moment.
- Use one strong curve everywhere, such as `cubic-bezier(0.22, 1, 0.36, 1)`: quick start, long soft landing. Six of the 14 sites run on a custom curve with that same soft landing.
- Animate only `transform`, `opacity` and `clip-path`. Never `transition: all`.
- Content must be visible without the animation. Don't hide text and wait for a scroll trigger to reveal it.
- Respect `prefers-reduced-motion`: keep fades, drop movement.
- No loading screen. If something is heavy, show the page and let it arrive.
- Skip the fade-up on every section. It's the most common sign of a page nobody art-directed.

### 8. Write like a person who knows the subject

- The headline says what it is or what changes for the reader. If it could sit on a competitor's site, rewrite it.
- Buttons name the result: "Book a walk", not "Get started".
- Use real nouns and numbers. Never invent customers, quotes, statistics, ratings or logos. If proof is missing, leave a clearly marked slot and tell the person.
- Sentence case. Short. Cut any label that only repeats the heading below it.
- Design the empty, error, loading and success states with the same care as the hero.

### 9. Phone is a separate composition

*Measured* at 390px on four of the sites: main headline 38 to 44px on three of them, body 15 to 19px, side margins 20 to 32px.

- Recompose the signature for a tall screen. Shrinking a wide idea leaves a small strip in a big void. Break the word over two or three lines that each fill the width, turn the image to portrait, crop in on one detail, or run the diagram downward. It should fill as much of the phone as it did of the desktop.
- Keep the main action reachable without opening a menu.
- Touch targets at least 44px. Nothing depends on hover. No sideways scrolling.

## Choices, not reflexes

People now recognize machine-made pages on sight. These looks aren't wrong, they're what appears when nobody chose. Use one only when the brief asks for it or the subject truly calls for it.

- **First wave:** purple-to-blue gradient, gradient text, centered hero with a pill badge and two buttons, three icon cards, glass panels, glow, emoji as icons, one radius and one soft shadow on everything.
- **Second wave, what you get after banning the first:** cream paper with a high-contrast serif and terracotta; near-black with one acid accent; newspaper rules on something that isn't a newspaper; tiny monospace all-caps labels above every heading; 01 / 02 / 03 on things that aren't a sequence; one italic or colored word in the headline; an arrow on every link.

Before building, ask: *would I have made this same page for a different client?* Change whatever makes the answer yes.

## Interfaces and dashboards

For screens people use every day, the signature moves from spectacle to fit.

- The first screen answers the user's most frequent question without a click. Let the heading be the answer: "2 clients are late with £3,260" beats "Invoices".
- Give that question a shape. One shared visual device should make the answer visible before anyone reads, such as a "today" line that every invoice bar runs into, red where it's overdue. This is the signature here, and it replaces the reflex row of stat cards.
- Density is a feature. Use 13 to 15px text, tight rows, strong alignment, and tabular numbers.
- Color means state. Keep brand color out of the data unless it carries meaning.
- One primary action per view. Destructive actions look different and can be undone.
- Put personality into one small, frequent thing: how a row completes, how a number changes, what an empty list says.
- Things done a hundred times a day don't animate.

## Review before you show it

Look at real screenshots at 1440px and 390px, top to bottom. Reading code isn't looking. Then go through these and fix what fails:

1. **Five seconds:** what is it, who is it for, what do I do?
2. **Squint:** blur your view. Is there one clear focal point per screen?
3. **Swap:** put a competitor's name on it. Does it still fit? Then the signature is too weak.
4. **Neighbors:** do any two sections in a row share a layout?
5. **Close-up:** zoom into the signature. Any wobbly shape, bad crop, collision or odd overlap? Fix or simplify it.
6. **Bottom half:** cover the first screen. Is the rest still recognizably this site?
7. **Read it as rendered:** read every word in the screenshot, including buttons. Look for missing spaces, clipped letters, stranded single words and placeholder text.
8. **Stretch it:** try the shortest and longest real content (a 3-letter name and a 12-letter one, zero rows and fifty). The signature has to survive both.
9. **Remove one:** take away the least useful decoration. If nothing is lost, leave it out.
10. **Keyboard:** can you tab through it with a visible focus?

Run this in the page, at both widths, to catch what eyes miss:

```js
(() => {
  const out = [], root = document.documentElement;
  const cv = document.createElement('canvas'); cv.width = cv.height = 1;
  const cx = cv.getContext('2d', { willReadFrequently: true });
  const rgba = c => { cx.clearRect(0,0,1,1); cx.fillStyle = c; cx.fillRect(0,0,1,1); return [...cx.getImageData(0,0,1,1).data]; };
  const lum = c => { const [r,g,b] = c.map(v => (v/=255) <= .03928 ? v/12.92 : ((v+.055)/1.055)**2.4); return .2126*r+.7152*g+.0722*b; };
  const ground = e => { for (; e; e = e.parentElement) { const s = getComputedStyle(e); if (s.backgroundImage !== 'none') return null; const c = rgba(s.backgroundColor); if (c[3] > 250) return c; } return [255,255,255,255]; };
  if (root.scrollWidth > innerWidth) out.push(`sideways scroll: ${root.scrollWidth}px in ${innerWidth}px`);
  const sizes = new Set(), fams = new Set();
  const w = document.createTreeWalker(document.body, NodeFilter.SHOW_TEXT);
  for (let n; n = w.nextNode();) {
    const t = n.textContent.trim(), e = n.parentElement;
    if (!t || !e.checkVisibility() || /^(SCRIPT|STYLE)$/.test(e.tagName)) continue;
    const s = getComputedStyle(e), z = parseFloat(s.fontSize), bg = ground(e), fg = rgba(s.color);
    sizes.add(Math.round(z)); fams.add(s.fontFamily.split(',')[0]);
    if (z < 13) out.push(`tiny ${z}px: ${t.slice(0,30)}`);
    if (bg && fg[3] > 250) { const [a,b] = [lum(fg.slice(0,3)), lum(bg.slice(0,3))].sort((x,y)=>y-x), k = (a+.05)/(b+.05); if (k < (z >= 24 ? 3 : 4.5)) out.push(`contrast ${k.toFixed(1)}: ${t.slice(0,30)}`); }
  }
  document.querySelectorAll('button, input, select, nav a, a[class]').forEach(e => { const r = e.getBoundingClientRect(); if (r.width && innerWidth < 600 && r.height < 44) out.push(`small target ${Math.round(r.height)}px: ${(e.innerText || e.name || e.tagName).slice(0,30)}`); });
  document.querySelectorAll('img:not([alt])').forEach(i => out.push(`no alt text: ${i.src.slice(-40)}`));
  const unloaded = [...document.fonts].filter(f => f.status === 'error').map(f => f.family);
  return { sizes: [...sizes].sort((a,b)=>a-b), families: [...fams], unloaded, issues: [...new Set(out)] };
})()
```

It skips text that sits on images and gradients, so check that contrast by eye. More than about 14 sizes or three families means the system is leaking. Check that the fonts really loaded, because a silent fallback undoes the type work. If Google Fonts is blocked where the page will live, load the same families from Fontsource on jsDelivr or embed them.

When you hand it over, say in one or two sentences what the page is remembered for and why it fits. List anything invented or missing. Skip the tour.

## The sites, measured

Homepages (for Apple, the iPhone page) at 1440 x 900, December 2026. Typical motion is the most common CSS transition; scripted animation isn't counted. Learn the decisions. Never reproduce a site's layout, artwork or wording.

| Site | Largest text | Weight, line-height, spacing | Typical motion | Remembered for |
|---|---|---|---|---|
| Lando Norris (Site of the Year 2025) | 110px | 700, 0.83, -0.023em | 750ms | Helmet revealed under the face |
| MindMarket | 144px | 400, 0.95, -0.06em | 400ms | A chain of people striding across a green field |
| ERA Residence | 173px | 400, 0.87, -0.024em | 800ms | Tall serif crossed by script, over the place itself |
| Shift5 | 200px | 400, 0.96, -0.02em | 200ms | One giant word beside a status panel |
| United Carriers | 133px | 700, 1.05, 0 | 400ms | A dotted map that becomes a globe |
| Terminal Industries | 82px | 400, 0.95, -0.018em | 400ms | Truck at dusk, then as a machine sees it |
| Floema | 57px | 400, 1.05, -0.04em | 500ms | Products scattered in open space |
| Dropbox Brand | 36px | 700, 1.20, -0.02em | 350ms | A grid of flat color blocks in place of a homepage |
| Linear | 72px | 510, 1.0, -0.02em | 150ms | The real product, in use |
| Vercel | 64px | 400, 1.0, -0.06em | 100ms | The logo as an eclipse |
| Family | 68px | 500, 1.10, -0.02em | 200ms | Coins and shapes with faces |
| Apple iPhone | 80px | 600, 1.05, -0.015em | 320ms | The object, and nothing else |
| Teenage Engineering | 26px | 300, 1.11, 0 | 200ms | Hardware in the dark, menu as line drawings |
| The Pudding | 32px | 700, 1.0, -0.025em | 250ms | Issue-numbered covers on solid color |

What not to take from them: main text at 12px (ERA Residence, Shift5), labels at 8px (Lando Norris), long loaders, and headlines that never say what the company does.
