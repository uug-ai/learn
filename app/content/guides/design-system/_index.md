---
title: Design system
description: How we brand our products and build their interfaces from one design system, with brand guidelines, studios, a Storybook of HTML and CSS components, emails, illustrations and Draw blocks that AI turns into framework-specific code.
toc: true
type: docs
---

Our design system lives at [design.uug.ai](https://design.uug.ai/) and in the
public [uug-ai/design](https://github.com/uug-ai/design) repository. It is the
single source for how Agent, Vault, Factory and Hub look and sound: the brand,
the tokens, the components, the emails and the illustrations.

It is written once, as plain HTML and CSS with a React reference, and treated
as **data**. When a product in another stack needs a component, we hand that
data to an AI coding agent, which builds the Angular, React or email version
from it. This page explains what is in the system and how to use it.

## At a glance

- **One source.** Brand rules, tokens and components start in uug-ai/design
  and then move to the products. Nothing is designed first inside a product.
- **Brand guide.** Colours, typography, spacing, logo, favicon, values and
  voice on [design.uug.ai](https://design.uug.ai/), with studios that export
  the logo, social banners and email signatures.
- **Storybook.** Every component, screen area, email, illustration and Draw
  building block, with its states, at
  [design.uug.ai/storybook](https://design.uug.ai/storybook/).
- **A catalog for agents.** The same elements as Markdown and JSON at
  [design.uug.ai/catalog](https://design.uug.ai/catalog/index.md) and
  [llms.txt](https://design.uug.ai/llms.txt), so an agent can check what
  exists before it builds anything.
- **AI does the translation.** The HTML, CSS, class names and tokens are the
  spec; an agent generates the framework-specific component in the product.

## What is in the design system

| Part | Where | What it gives you |
| --- | --- | --- |
| Foundations | [Colors](https://design.uug.ai/colors), [Typography](https://design.uug.ai/typography), [Spacing](https://design.uug.ai/spacing) | Tokens as CSS custom properties, with usage examples |
| Branding | [Branding](https://design.uug.ai/branding) | Logo, favicon, colours, values, voice and tone, plus the logo, banner and signature studios |
| Components | Storybook, **Components** | Hub's reusable widgets as React and CSS, in light and dark |
| Areas | Storybook, **Areas** | Whole screen sections: sign in, onboarding, account activation and platform setup |
| V2 | Storybook, **V2** | The next Hub design: foundations, components and full screens, each beside today's version |
| Emails | Storybook, **Emails** | Redesigned customer email templates, in HTML and plain text |
| Illustrations | Storybook, **Components / Illustrations** | Isometric line-art figures, rendered as plain SVG |
| Draw | [Draw](https://design.uug.ai/draw), Storybook, **Draw** | Architecture templates and building blocks for [Draw](https://draw.uug.ai/) |
| Catalog | `/catalog/` and `/llms.txt` | Every element above, one line each, with props, states, classes and source links |

## Brand

The direction is editorial and precise: large headlines, white space, crisp
neutral layouts and a blue-to-magenta accent. It should show scale and
intelligence without becoming noisy.

### Values

- **Bold clarity.** Lead with simple, high-contrast statements before product
  detail.
- **Operational scale.** Use metrics, maps and system views to show that the
  platform handles real-world complexity.
- **Focused accents.** Keep the gradient for actions, highlights and section
  dividers, never as a full-page fill.
- **Human confidence.** Write with authority; keep the interface reassuring,
  crisp and controlled.

### Voice and tone

| Be | Means |
| --- | --- |
| Direct | Start with a clear claim, then support it with product proof. |
| Technical | Use precise language that reflects real operational capability, not hype. |
| Confident | Sound certain and informed, with concise sentences and strong hierarchy. |
| Measured | Avoid decorative marketing language when product evidence can do the work. |

### Logo and favicon

The logo is the word **UUG** set in Outfit, with open letter spacing. The
typography is the identity; there is no symbol or decoration.

- Keep at least 16px of clear space around it.
- Do not modify, rotate or distort it.
- Use the plain ink wordmark on light backgrounds and white on dark ones.
- Make sure it contrasts with its background.

The favicon is the white wordmark on the midnight background. The Branding
page has a **Download full favicon set (.zip)** button with every browser,
Apple and Android icon, a web manifest and the HTML to paste into a site.
The website, Learn, the design site and Storybook all use this artwork.

### Colour

A restrained palette: neutrals do most of the work, and the gradient is the
signal of brand energy.

| Token | Value | Use |
| --- | --- | --- |
| `--primary-color` | `#2713ff` | Primary blue, the start of the gradient |
| `--primary-dark` | `#1807c7` | Hover and pressed states of the primary |
| `--secondary-color` | `#ff0059` | Signal magenta, the end of the gradient |
| `--accent-color` | `#7426ff` | Kickers and small accents |
| `--brand-gradient` | `linear-gradient(90deg, #2713ff 0%, #ff0059 100%)` | Calls to action and brand moments only |
| `--text-primary` | `#0b0b12` | Ink: body text and the wordmark |
| `--text-secondary` | `#626676` | Secondary copy |
| `--background` | `#ffffff` | Page background |
| `--surface` | `#f7f5fb` | Soft, lilac-tinted surfaces |
| `--surface-strong` | `#efeafb` | Raised surfaces |
| `--border` | `#e6e0f0` | Borders |

```css
.button-primary {
  background: var(--brand-gradient);
  color: var(--background);
  border: 0;
}

.metrics-card {
  background-color: var(--surface);
  border: 1px solid var(--border);
}
```

### Typography

Two typefaces, with distinct roles:

- **Outfit** for titles: display headlines, section titles and key figures.
- **Inter** for everything else: paragraphs, navigation, interface copy and
  dense product information.

| Style | Size | Line height | Use |
| --- | --- | --- | --- |
| Display | 4.5rem | 0.96 | Hero headlines and statement banners |
| Heading 1 | 3.5rem | 1.02 | Page titles |
| Heading 2 | 2.5rem | 1.08 | Section headings |
| Heading 3 | 1.75rem | 1.15 | Card and module headings |
| Body large | 1.125rem | 1.8 | Intro paragraphs |
| Body | 1rem | 1.7 | Default body text |
| Small | 0.875rem | 1.5 | Labels, metadata and helper text |

Weights are 400 for body text, 500 for emphasis, 600 for navigation and
labels, and 700 for headings and key statistics.

### Spacing

A scale of `4, 8, 16, 24, 32, 48, 64, 80` pixels, from tight icon gaps (`xs`)
to hero sections (`3xl`) and beyond (`4xl`). Hub's own interface uses a 12px
spacing unit and a 4px radius.

### Brand studios

The [Branding](https://design.uug.ai/branding) page embeds three studios. Each
runs in the browser: the logo and banner studios download a ready-to-use PNG,
and the signature studio copies the signature (or its HTML) to paste into your
mail client, so nobody needs a design tool for everyday brand assets.

| Studio | Use it for | Output |
| --- | --- | --- |
| [Logo Studio](https://design.uug.ai/brand/logo.html) | Avatars and profile pictures | The wordmark in six appearances (white or midnight with a brand ring, classic, and three banner backgrounds), as a circle, full square or rounded square, at 400 to 2048px |
| [Social Banner Studio](https://design.uug.ai/brand/banner.html) | LinkedIn and YouTube covers | The website hero (dotted world map, orbit lines, location cards) at 4200 x 700, 1584 x 396 or 2560 x 1440, with your own headline |
| [Email Signature Studio](https://design.uug.ai/brand/signature.html) | Everyone's email signature | The globe mark with your name, role, tagline and contact details, copied as a signature or as HTML |

The signature uses Arial instead of Outfit and Inter, because most mail clients
cannot load web fonts, and keeps the brand colours inside the globe mark.
Ready-made press images for directories and partners have stable URLs: the
[1024px logo](https://design.uug.ai/brand/press/uug-logo-1024.png) and the
[4200 x 700 banner](https://design.uug.ai/brand/press/uug-banner-4200x700.png).

## Components

**Components** in Storybook holds Hub's reusable widgets, extracted from the
Angular Hub frontend: buttons, forms, selection, date and time, scheduling,
menus, tables, navigation, notifications, feedback, surfaces, modals, the
control bar and tooltips. Each story shows the states that matter: disabled,
read-only, error, loading and active, in Hub's light and dark themes (use the
**Hub theme** toolbar).

Every component is plain markup and CSS with a thin React wrapper:

- Colours, shadows, breakpoints, the radius and the spacing unit come from
  Hub's own SCSS variables, so they match production.
- Styles are scoped to `.hub-widgets` and use stable class names.
- Icons come from [Iconoir](https://iconoir.com/).
- Stories use local demo state only; no API or framework services are loaded.

```tsx
import { HubButton, HubTheme } from './components/HubWidgets'

<HubTheme theme="dark">
  <HubButton>Add camera</HubButton>
</HubTheme>
```

**Areas** go one step up: complete sections of a screen built from those
components, such as sign in, onboarding, account activation and platform
setup. **V2** shows where Hub's design is going: tokens that pass WCAG AA in
both themes, eight type sizes, three radii, three shadows, and new
components and full screens, each next to today's version with the reasons
for every change.

## From HTML and CSS to any framework

Our products are built in different stacks: Hub in Angular, Factory, Vault
and Agent in React, and our emails in Go and Python services. Keeping a
hand-written component library in sync across all of them would be slow, so
we don't. We keep **one** reference, and let AI do the translation.

```text
uug-ai/design          The component as HTML, CSS, tokens and states (React reference)
  -> Storybook           Every state, in light and dark, to compare against
  -> Catalog             Props, allowed values, classes and source, as Markdown and JSON
  -> AI coding agent     Builds the component in the product's framework
  -> Product             Angular, React or email template, with the same classes and tokens
```

### The catalog

The catalog is the design system written for agents. It is generated from the
source on every build and served next to Storybook:

| Path | What it is |
| --- | --- |
| [`/catalog/index.md`](https://design.uug.ai/catalog/index.md) | One line per element: what it is and when to use it |
| `/catalog/<element>.md` | Props and allowed values, states (with Storybook links), CSS classes and a source link; for emails also the service, subject and placeholders |
| [`/catalog/catalog.json`](https://design.uug.ai/catalog/catalog.json) | The same data for scripts |
| `/catalog/emails/<name>.html` and `.txt` | The generated email templates |
| [`/llms.txt`](https://design.uug.ai/llms.txt) | The index with absolute links |

### Building a component with AI

1. **Point the agent at the catalog.** Give it
   `https://design.uug.ai/llms.txt` or the element's page, and the product
   you are working in.
2. **Let it reuse first.** The agent checks whether an element already fits
   before it designs anything new.
3. **Generate in the product's framework.** The agent builds the Angular
   component, React component or email template from the page and the
   source, keeping the **class names, tokens and states** unchanged.
4. **Compare with Storybook.** Open the element's stories, switch between
   light and dark, and check every state against your build.

A prompt as short as this is enough:

```text
Build the date picker for the Angular Hub frontend from
https://design.uug.ai/catalog/HubDatePicker.md. Keep its class names, tokens
and states, and compare it with the Storybook stories it links to.
```

### Reuse, adjust or add

The catalog states the same three rules for people and agents:

1. **Reuse** an element when its purpose matches and its props cover the
   need. Composing elements into something new is reuse.
2. **Adjust** an element (a variant, prop or state) when its purpose and
   structure stay the same and only its look or content changes. Existing
   uses must keep working. A change to its structure or behaviour makes a new
   element.
3. **Add** an element only once a second place needs it. The first time,
   build it in the feature from existing elements and mark it with a
   `design-candidate: <what it is for>` comment. When a second place needs
   something similar, a search for `design-candidate` finds it; propose the
   element in a pull request on uug-ai/design, with a story and a summary,
   and replace both uses with it.

New and changed elements land in the design system first, with a story, and
then move to the products.

### Distributed components

A few components are not only a reference but the implementation itself:
the **control bar**, **tooltip**, **KPI tile** and **retention input**. Each
is a plain `.jsx`, a `.d.ts` and a `.css` file with no dependency beyond
React 16.8 and react-dom, so Factory, Vault and Agent take them as they are. A sync script copies
them into each app and a check fails when an app's copy drifts. Change them in
uug-ai/design, never in the app's copy.

## Emails

**Emails** in Storybook holds the redesigned templates for our customer
emails: the license emails, and the Hub emails for welcome, password reset,
new logins, detections, camera status, usage, sharing, tasks and
invitations. **Emails / Overview** shows them side by side.

These are the designs the services will move to, not what they send today.
The services still send their current templates. A few are new and not sent
by any service yet: the license reminder before expiry and the expired
notice (hub-license only sends the issued license email), and the warnings
at 50% and 75% of the daily upload limit.

All of them share one layout: a card with a category colour (License,
Account, Security, Detection, Camera status, Usage, Sharing, Tasks or
Members) on its
top edge, label and button, and a 16:9 isometric spot illustration, so the
purpose of an email is clear before its text is read. The markup is
table-based with inline styles, so it renders in mail clients.

Each email's content is written once and generates both the HTML and the
plain-text version, with the same placeholders the sending services fill
(`$name` for hub-license, `{{name}}` for hub-pipeline-notification). The
templates in `/catalog/emails/` can replace a service's current template name
for name.

## Illustrations

Our illustrations are isometric line art: neutral surfaces with only the live
parts in the accent colour, glowing in dark mode. They are drawn in code and
rendered as plain SVG strings (`renderIsoSvg`), so any stack can use them
without React. They cover the products (Agent, Vault, Factory, Hub and the
ecosystem), empty and error states, onboarding and setup, and the tutorials
on this site.

On Learn, embed one with the `iso-figure` shortcode; its SVG is exported from
the design library into `app/assets/iso/`:

```text
{{</* iso-figure figure="hub" caption="How an event moves through Hub." */>}}
```

## Draw building blocks

[Draw](https://draw.uug.ai/) is our tool for designing architectures. The
[Draw page](https://design.uug.ai/draw) shows real basic, hybrid and cloud
setup templates, and Storybook's **Draw / Building blocks** lists every block:
generic devices, our own products, AWS, Azure, Google Cloud, Kubernetes and
isometric blocks. They are a synchronised snapshot of Draw's own renderer, so
what you see is what Draw draws.

## Contributing

- Change the brand, tokens, components, emails and illustrations in
  [uug-ai/design](https://github.com/uug-ai/design), with a story for every
  new or changed element and a one-line summary in
  `src/components/catalog.json`.
- Run `npm run storybook` to work locally on port 6006, and `npm run dev` for
  the design site.
- `npm run test:catalog` fails when an element has no summary or a broken
  source or Storybook link.
- A merge to `main` publishes the site, Storybook and catalog.
