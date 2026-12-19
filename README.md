# Create My Maps for Claude and ChatGPT

Ask Claude for a map and get a link that opens it finished on [createmymaps.com](https://createmymaps.com). For example: "map India's population by state", "color the 2024 US election by winner", or "shade Europe by GDP per capita". You can then edit the map and export it as PNG or SVG.

## What it covers

- 500+ maps, including the world (standard and equal-area), continents, countries, US states, Indian states and constituencies, districts and counties of many countries, UK and European regions, historical maps of the world by year, physical maps (deserts, mountain ranges) and a few fictional worlds for fan maps.
- Four coloring styles: categories (for example election winners), gradients (for example population), threshold rules (for example percentage bands) and flat colors.
- Titles, legends, descriptions, region labels, 16 color themes, and one or more cited sources.
- Results legends with seat or vote counts shown as bars or one split bar, and stepped or range legends for gradients.
- Printable blank maps: a link that opens the map as a clean outline on A4, ready to print or color in.
- Up to three insight callouts printed on the map beside the regions they describe, marker pins with their names, and text labels.
- Layouts: the classic frame, a poster, a headline, the title on the map, a spotlight and a ranked list, sized for social feeds (4:5), slides or A4, with zoom insets and big-number stat cards.

## Use it

The same plugin works in Claude (`.claude-plugin/plugin.json`) and ChatGPT (`plugin.json`). Both use the skill in `skills/createmap/`.

Install the plugin from Claude's directory ([Create My Maps](https://claude.ai/customize/plugins/id/93246a5d-9ba3-4b63-960e-f19a64accc63%40anthropic-plugin-directory?via=directory)), then type `/createmap` or just ask Claude for a map in plain words. You can provide your own data, or ask Claude to research or estimate it. Claude picks the right map, matches every name to the exact regions, and replies with a link plus a short note on anything it couldn't match or had to estimate.

The largest maps (US counties, Indian districts and UK constituencies, German, Turkish and Thai districts, Nigerian and Australian local government areas and the like), the US county maps by state and the Indian constituency maps from before 2008 are listed, but their region lists are not bundled, to keep the plugin small. For those, Claude can use the separate Create My Maps connector from the Claude directory (claude.ai/directory/create-my-maps), whose tools match region names on the server and store large maps behind a short link; without it, Claude points you to Build with AI on createmymaps.com.

## Data

The plugin files contain only instructions and the bundled map catalog and region lists (Markdown and JSON); there is no code. Claude's only output is a link; the plugin sends nothing anywhere. The optional Create My Maps connector, if you add it yourself from the directory, receives only the map details Claude sends to it for a map (the map id, region names and values, title, legend, sources and colors), never your conversation; it stores a map only when it is too large for a link, so that a short link can open it.

The map's contents are carried in the link's `#` fragment, which browsers don't send to servers. When you open the link, createmymaps.com builds the map in your browser. From then on, the site's own practices apply as for any visitor: it records anonymous usage analytics (including that the visit came from Claude), and if you export or share a map, it saves a copy of that map on its server. See the site's [privacy policy](https://createmymaps.com/privacy) and [terms](https://createmymaps.com/terms).

## Updating the bundled map data

The files in `skills/createmap/references/` are generated from the site's map assets by running `node tools/build-claude-plugin.js` in the site repo.
