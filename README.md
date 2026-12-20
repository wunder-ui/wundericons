<p align="center">
  <a href="https://wundericons.com"><img src="assets/banner.png" alt="WunderIcons: one icon set, eight looks" width="100%"></a>
</p>

<p align="center">
  <a href="https://wundericons.com">Website</a> ·
  <a href="https://wundericons.com/icons/app">Browse icons</a> ·
  <a href="https://wundericons.com/icons/docs">Docs</a> ·
  <a href="https://wundericons.com/icons#pricing">Pricing</a>
</p>

<p align="center">
  <img alt="MIT license" src="https://img.shields.io/badge/license-MIT-555CF3">
  <img alt="6,308 icons" src="https://img.shields.io/badge/icons-6%2C308-555CF3">
  <img alt="24 px grid" src="https://img.shields.io/badge/grid-24%20px-555CF3">
  <a href="https://www.npmjs.com/package/@wunderui/icons"><img alt="npm version" src="https://img.shields.io/npm/v/@wunderui/icons?label=npm&color=555CF3"></a>
</p>

# WunderIcons

**6,308 free SVG icons for dashboards, apps and websites.** Drawn on a 24 px grid with a 1.5 px line and rounded corners, sorted into 66 categories, under the MIT license.

## Use an icon

**Copy the code.** Open an icon in the [icon browser](https://wundericons.com/icons/app), set color, size and line width, and copy it as SVG or as a component for React, Vue, Svelte, Angular, React Native or Flutter.

**Install the React package.** Your app loads only the icons you import:

```sh
npm install @wunderui/icons
```

```tsx
import { SearchIcon } from "@wunderui/icons"

<SearchIcon size={20} />
```

**Let your AI tool add icons.** The MCP server works with Claude, Cursor and other tools. For Claude Code:

```sh
claude mcp add wundericons "--" npx -y @wunderui/icons-mcp
```

[Setup for the other tools](https://wundericons.com/icons/docs/mcp)

**Take the file.** Every icon is one SVG in [`svg/`](svg), sorted by category:

```
svg/time/calendar.svg
```

**Paste it into HTML.** The line takes the color of the text around it (`currentColor`):

```html
<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none">
  <path d="M17.2 17.2l4.3 4.3m-19.5-11a8.5 8.5 0 1 1 17 0 8.5 8.5 0 1 1-17 0zm3.75 0a4.75 4.75 0 0 1 4.75-4.75" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
</svg>
```

Change `width` and `height` for the size and `stroke-width` for the line. In an `<img>` the icon stays black, because a picture does not know the text color.

Next to a label, hide the icon from screen readers with `aria-hidden="true"`. An icon that stands alone in a button needs an `aria-label` on the button.

## Find an icon

[`icons.json`](icons.json) lists every icon with its category and search words:

```json
{"name":"calendar","category":"time","tags":["date","schedule","event","day","month","appointment"]}
```

| Category | Icons | Category | Icons | Category | Icons |
| --- | --- | --- | --- | --- | --- |
| [Agents](svg/agents) | 35 | [Energy](svg/energy) | 86 | [Nature](svg/nature) | 38 |
| [AI](svg/ai) | 100 | [Essential](svg/essential) | 158 | [Network](svg/network) | 82 |
| [Animals](svg/animals) | 49 | [Files](svg/files) | 153 | [Notifications](svg/notifications) | 53 |
| [Animation](svg/animation) | 36 | [Filter](svg/filter) | 26 | [Programming](svg/programming) | 94 |
| [Archive](svg/archive) | 46 | [Food](svg/food) | 131 | [Religion](svg/religion) | 41 |
| [Arrows](svg/arrows) | 366 | [Games](svg/games) | 71 | [School](svg/school) | 81 |
| [Arrows, filled tip](svg/arrows-filled-tip) | 15 | [Git](svg/git) | 30 | [Science](svg/science) | 25 |
| [Astrology](svg/astrology) | 31 | [Grid](svg/grid) | 144 | [Search](svg/search) | 27 |
| [Audio](svg/audio) | 69 | [Hands](svg/hands) | 50 | [Security](svg/security) | 142 |
| [Award](svg/award) | 28 | [Health](svg/health) | 98 | [Settings](svg/settings) | 89 |
| [Building](svg/building) | 119 | [Hierarchy](svg/hierarchy) | 30 | [Shapes](svg/shapes) | 118 |
| [Business](svg/business) | 170 | [Home](svg/home) | 58 | [Shop](svg/shop) | 64 |
| [Call](svg/call) | 36 | [Image](svg/image) | 135 | [Space](svg/space) | 33 |
| [Car](svg/car) | 41 | [Kitchen](svg/kitchen) | 46 | [Sport](svg/sport) | 112 |
| [Clothing](svg/clothing) | 61 | [Laundry](svg/laundry) | 35 | [Support](svg/support) | 49 |
| [Content](svg/content) | 182 | [Legal](svg/legal) | 29 | [Symbols](svg/symbols) | 22 |
| [Crypto](svg/crypto) | 62 | [Letters](svg/letters) | 220 | [Time](svg/time) | 117 |
| [Cursor](svg/cursor) | 53 | [Location](svg/location) | 147 | [Transport](svg/transport) | 88 |
| [Database](svg/database) | 30 | [Math](svg/math) | 220 | [Type](svg/type) | 159 |
| [Delivery](svg/delivery) | 59 | [Media](svg/media) | 21 | [Users](svg/users) | 84 |
| [Design](svg/design) | 311 | [Messages](svg/messages) | 167 | [Video](svg/video) | 101 |
| [Devices](svg/devices) | 350 | [Money](svg/money) | 246 | [Weather](svg/weather) | 139 |

## Seven more looks

The icons here are Rounded stroke. [WunderIcons Pro](https://wundericons.com/icons#pricing) has every icon in seven more looks: Rounded in bold, twotone and duotone, and Sharp in stroke, bold, twotone and duotone. That is 50,464 icons in total, paid once. They are not part of this repository.

## Feedback

Something looks wrong, or an icon is missing? [Open an issue](https://github.com/wunder-ui/wundericons/issues) with the name of the icon or what it should show.

## License

[MIT](LICENSE). It covers everything in this repository, also for commercial work. WunderIcons Pro has a license of its own.

Made by the team of [WunderUI](https://wunderui.com).
