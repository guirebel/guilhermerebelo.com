---
name: Guilherme Rebelo
description: Architecture photography, made with natural light.
colors:
  lisbon-sky: "#8fbfe3"
  paper: "#f4f3ef"
  ink: "#161615"
  mute: "#77756f"
  hair: "#d8d6cf"
  placeholder: "#e6e4dd"
typography:
  display:
    fontFamily: "Newsreader, Georgia, serif"
    fontSize: "clamp(32px, 3.8vw, 56px)"
    fontWeight: 300
    lineHeight: 1.08
    letterSpacing: "-0.015em"
  headline:
    fontFamily: "Newsreader, Georgia, serif"
    fontSize: "clamp(28px, 2.9vw, 42px)"
    fontWeight: 300
    lineHeight: 1.1
  lead:
    fontFamily: "Newsreader, Georgia, serif"
    fontSize: "clamp(20px, 1.7vw, 26px)"
    fontWeight: 300
    lineHeight: 1.4
  wordmark:
    fontFamily: "Hanken Grotesk, Helvetica, Arial, sans-serif"
    fontSize: "22px"
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: "-0.01em"
  nav:
    fontFamily: "Hanken Grotesk, Helvetica, Arial, sans-serif"
    fontSize: "18px"
    fontWeight: 400
  body:
    fontFamily: "Hanken Grotesk, Helvetica, Arial, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: "IBM Plex Mono, Menlo, monospace"
    fontSize: "12px"
    fontWeight: 400
    letterSpacing: "0.05em"
  caption:
    fontFamily: "IBM Plex Mono, Menlo, monospace"
    fontSize: "12.5px"
    fontWeight: 400
rounded:
  none: "0px"
spacing:
  side: "32px"
  side-mobile: "16px"
  gutter: "20px"
  photo-gap: "12px"
  nav-gap: "28px"
components:
  nav-link:
    textColor: "{colors.mute}"
    typography: "{typography.nav}"
  nav-link-hover:
    textColor: "{colors.ink}"
  project-label:
    textColor: "{colors.mute}"
    typography: "{typography.label}"
  photo-row-image:
    backgroundColor: "{colors.placeholder}"
    rounded: "{rounded.none}"
    height: "58vh"
  footer-link:
    textColor: "{colors.ink}"
    typography: "{typography.headline}"
---

# Design System: Guilherme Rebelo

## Overview

**Creative North Star: "Natural Light"**

The site is tuned like daylight falling on paper: soft, warm and unforced. A warm off-white ground, near-black ink and one grey carry the whole interface, so the photographs are the only real colour on the page. The single exception is a small dot of Lisbon Sky over the dotless ı of the wordmark, the way a clear sky sits over a building.

The interface is flat and quiet. There are no shadows, no rounded corners, no buttons and no card containers. Structure comes from a 12-column grid, generous vertical air (measured in viewport heights) and 1px hairlines between projects. Type does the rest: a light Newsreader serif speaks (headings, statements, the about text), Hanken Grotesk handles the wordmark and navigation, and IBM Plex Mono sets the factual labels and captions, like credits on a drawing.

The rhythm is slow and deliberate. Each project is a title block followed by one horizontal row of photographs that scrolls sideways, then a long pause before the next. Motion is limited to gentle transitions that follow the eye: a photograph grows from where it sits to fill the screen, and the press names drift slowly past.

**Key Characteristics:**
- Warm paper ground, near-black ink, one grey, one hairline: the photographs supply the colour.
- One accent, used once: the Lisbon Sky dot on the ı.
- Light (300) serif for every statement; mono uppercase for labels.
- Flat, square-cornered, shadowless.
- Large vertical air between projects (14vh above a title, 18vh below a row).
- Photographs shown whole at a shared height, never cropped into tiles.

## Colors

A warm, near-monochrome paper-and-ink palette with a single sky-blue point.

### Primary
- **Lisbon Sky** (#8fbfe3): Only on the 4px dot above the dotless ı in "guılherme". It is the brand's signature, not a UI colour: never for links, buttons, fills or states.

### Neutral
- **Paper** (#f4f3ef): Page background, sticky header background, and the backdrop of the zoomed photograph.
- **Ink** (#161615): All primary text, link hover state, the footer's top rule, and footer contact links.
- **Mute** (#77756f): Secondary text: the "rebelo" line of the wordmark, nav links at rest, the italic half of the cover statement, mono labels, captions, press names at rest, and footer details.
- **Hair** (#d8d6cf): 1px rules between projects and above the press block, link underlines in the footer, and dividers between press names.
- **Placeholder** (#e6e4dd): Background behind photographs while they load.

### Named Rules
**The One Dot Rule.** Lisbon Sky appears once per page, on the dot of the ı. If it shows up anywhere else, it is a mistake.

**The Photographs Are the Colour Rule.** The interface stays within paper, ink, mute and hair. No tinted sections, no coloured buttons, no gradients.

## Typography

**Display Font:** Newsreader (with Georgia, serif), light 300 roman and italic
**Body Font:** Hanken Grotesk (with Helvetica, Arial, sans-serif), 400 and 500
**Label/Mono Font:** IBM Plex Mono (with Menlo, monospace), 400

**Character:** A light, bookish serif for anything said in Guilherme's voice, a plain grotesk for wayfinding, and a typewriter mono for facts. The pairing reads like an architecture monograph.

### Hierarchy
- **Display** (Newsreader 300, clamp(32px, 3.8vw, 56px), 1.08, -0.015em): The cover statement only. The second clause is set in italic and Mute.
- **Headline** (Newsreader 300, clamp(28px, 2.9vw, 42px), 1.1): Project names and page titles ("Sobre"). The footer invitation uses a close variant (clamp(26px, 2.6vw, 38px), 1.15).
- **Lead** (Newsreader 300, clamp(20px, 1.7vw, 26px), 1.4): Running prose on the about page.
- **Wordmark** (Hanken Grotesk 500 over 400, 22px, 1.05, -0.01em): Lowercase "guılherme" over "rebelo" in Mute. 19px on mobile.
- **Nav** (Hanken Grotesk 400, 18px): Header links. 16px on mobile.
- **Body** (Hanken Grotesk 400, 15px, 1.5): Credit values, footer details.
- **Label** (IBM Plex Mono 400, 12px, 0.05em, uppercase): "ARQUITETOS", "LOCAL" and section labels such as "PUBLICADO EM" (12.5px).
- **Caption** (IBM Plex Mono 400, 12.5px): The cover caption "architects / project / location".

### Named Rules
**The Light Voice Rule.** Serif text is always weight 300. Emphasis comes from italic and Mute, never from bold.

**The Lowercase Wordmark Rule.** The name is set lowercase, in two lines, with a dotless ı carrying the sky dot. No logo graphic.

## Layout

- **Side margin:** 32px (16px under 800px), applied as `--side` to the header, cover, projects, about and footer.
- **Grid:** 12 columns with a 20px gutter for project titles and the about page. Titles span columns 1–8; on the about page the heading and portrait take columns 1–4 and the text takes 6–11.
- **Cover:** two equal columns filling the first screen under the 82px header. The statement on the left is aligned to the bottom edge of the photograph on the right; the caption hangs just below the image without adding height.
- **Project rhythm:** a 1px Hair rule, 14vh of air, the title, 5vh, then a row of photographs at 58vh tall (52vh on mobile) with 12px gaps that scrolls sideways and snaps to each image, then 18vh (10vh on mobile) before the next rule.
- **Footer:** 2:1 columns, 16vh of air above, opened by a 1px Ink rule.
- **Mobile (≤800px):** everything collapses to one column; the cover loses its full-height behaviour.

**The Breathing Room Rule.** Vertical space is measured in viewport heights and is generous on purpose. Don't tighten it to fit more on screen.

## Elevation & Depth

The system is completely flat. There are no shadows anywhere. Depth comes from layering on the same Paper colour: the sticky header sits on Paper over scrolling content, and an opened photograph floats over a full Paper backdrop that fades in, rather than over a dark overlay.

**The Flat Paper Rule.** No box-shadows, no blur, no dark scrims. If something must sit above the page, it sits on Paper.

## Shapes

Every edge is square (0px radius): photographs, rules and containers alike. The only round form is the 4px sky dot. Lines are 1px and either Hair (between sections) or Ink (the footer).

## Components

### Navigation
- **Style:** Sticky header on Paper, wordmark on the left and links on the right with 28px gaps (18px on mobile).
- **Links:** "Projetos", "Sobre", "Contacto" in Hanken Grotesk 18px, Mute at rest and Ink on hover. Instagram is a 20px outline glyph in the same colours and opens in a new tab.
- **No active-state underline or pill.**

### Project Title Block
- **Character:** A credit block, like the title of a drawing.
- **Structure:** Headline serif name, then credits as a row of pairs: a mono uppercase Mute label ("Arquitetos", "Local") followed by the value in body text. No year.

### Photo Row (signature)
- **Character:** A filmstrip of whole photographs at one shared height, read left to right.
- **Behaviour:** Horizontal scroll with snap, bleeding to the page edges; images sit on the Placeholder colour while loading and show a zoom-in cursor.

### Photo Zoom (signature)
- **Behaviour:** On click, the photograph grows from its exact position to the largest size that fits with a 40px margin (12px on mobile), over a Paper backdrop that fades in over 0.35s. The move takes 0.45s on `cubic-bezier(0.2, 0.7, 0.2, 1)`. Clicking, pressing Escape or scrolling sends it back.

### Cover Caption
- Mono Mute caption under the random cover image, formatted "architects / project / location". The cover links to its project.

### Press Ticker (currently hidden)
- Mono uppercase "Publicado em" label, then outlet names in light Newsreader (clamp(24px, 2.4vw, 34px)), Mute at rest and Ink on hover, separated by Hair rules and drifting left on a 40s linear loop that pauses on hover. With reduced motion it becomes a static wrapped list.

### Footer Invitation
- A serif sentence, "Tem um projeto para fotografar? Escreva para …", with the email underlined in Hair (Ink on hover). Location, phone, Instagram and copyright sit in a Mute column on the right.

## Do's and Don'ts

### Do:
- **Do** keep the interface to Paper (#f4f3ef), Ink (#161615), Mute (#77756f) and Hair (#d8d6cf), and let the photographs bring the colour.
- **Do** use Lisbon Sky (#8fbfe3) only on the dot of the ı.
- **Do** set every serif in Newsreader weight 300, with italic and Mute for emphasis.
- **Do** credit every project with mono uppercase labels for architects and location.
- **Do** show photographs whole, at a shared row height, with 12px gaps.
- **Do** separate sections with 1px rules and large vertical air in vh.
- **Do** honour `prefers-reduced-motion` by stopping smooth scrolling and the press ticker.

### Don't:
- **Don't** use a dark or black background; this is not a dark gallery site.
- **Don't** arrange photographs in busy masonry grids or tiled thumbnail walls.
- **Don't** add agency or startup polish: gradients, rounded cards, shadows or big CTA buttons.
- **Don't** use bold serif type or a second accent colour.
- **Don't** reintroduce a logo graphic beside the wordmark.
