# Link format

A map link looks like this. Write it on one line:

```
https://createmymaps.com/app?utm_source=claude&utm_medium=plugin&utm_campaign=createmap#p=1&map=MAP&mode=MODE&title=TITLE&legend=LEGEND&data=Region:value,Region:value
```

- Keep the `?utm_…` part as shown. If you are not Claude, put your own name in `utm_source` (for example `utm_source=chatgpt`).
- Everything after `#p=1` is a list of `name=value` parameters joined with `&`. Only `map` and `data` are required.

## Parameters

| Parameter | Meaning |
|---|---|
| `map` | The map id from `catalog.json`. Required. |
| `mode` | `tag` (categories), `number` (gradient), `logic` (threshold rules) or `flat` (a color per region). If you leave it out, it's guessed from the other parameters. |
| `data` | `Region:value` pairs separated by commas. Required. The value is a category name (`tag`), a plain number (`number`, `logic`), or a hex color without `#` (`flat`). |
| `cats` | `tag` mode: the categories and their colors, `Name:HEX,Name:HEX`. Every category used in `data` must be listed here. A category can also carry a number for the legend and a short line under its name: `Name:HEX:NUMBER:Line`, for example `Republican:CC3433:312:Trump` (seats, electoral votes, vote share). Both are optional; the line may not contain commas. |
| `lstyle` | How the legend looks. `tag` mode: `list` (swatch and name, the default), `chips` (colored pills), `values` (name and number), `bars` (name, number and a bar; the default when `cats` carry numbers) or `split` (one stacked bar of every category's share, then the rows). Without numbers in `cats`, `values`, `bars` and `split` count the regions in each category. `number` mode: `bar` (smooth gradient, the default), `steps` (five color blocks with the break values) or `ranges` (five rows, "from – to"). |
| `colors` | `number` mode: gradient stops from low to high, for example `FEF3C7,F59E0B,7C2D12`. Default: light to dark blue. |
| `min`, `max` | `number` mode: fix the ends of the scale. Default: the lowest and highest values in `data`. |
| `rules` | `logic` mode: rules checked in order, first match wins, for example `ge90:065F46:90+or+more,ge60:34D399:60-89,lt60:FDE68A:Under+60`. Operators: `ge` (≥), `gt` (>), `le` (≤), `lt` (<), `eq` (=). Put the highest band first. |
| `title` | The map title. |
| `legend` | The legend heading: the metric and its unit, for example `Population+(millions)`. |
| `desc` | One sentence describing the map. |
| `source` | The main source: plain text such as `World+Bank+2023`, a link, or both as `Name+—+https://…`. |
| `source2`, `source3`… | Further sources in the same format (up to `source9`). The frame prints the main one and "+N sources". |
| `theme` | `default`, `midnight`, `parchment`, `neon`, `arctic`, `dusk`, `moss`, `sandstone`, `coral`, `slate`, `sunrise`, `ocean`, `forest`, `rose`, `lavender` or `blueprint`. |
| `labels` | `abbr` or `full` to print region names on the map. Leave it out for no labels. |
| `notes` | 1–3 insight callouts shown on the map as small cards, each pointing at its region: `Region:Text\|Region:Text`. Separate callouts with `\|`; the first `:` separates the region from the text. The text may contain commas. Start an entry with `:` for a note that points at nothing. The app places each card in empty space near its region and sizes it to the map. |
| `pins` | Marker pins on regions, `Region:Label\|Region:Label`, placed at each region's centre, with the label printed beside the pin. |
| `texts` | Bold text on a region's centre, `Region:Text\|Region:Text` (up to 12), for a few words on a few regions. |
| `layout` | The sheet the map opens in. `poster`: a big headline with the description as subtitle and the map filling the image (for sharing and social media). `headline`: one finding as a large two-line headline. `onmap`: the title set in empty space on the map. `spotlight`: a dark sheet where the regions named in `stats` stay lit and the rest fade. `ranked`: a list of the highest and lowest regions beside the map (`number` or `logic` mode). Leave it out for the classic frame. |
| `size` | The image's shape: `4:5` (1080×1350 portrait, the tallest shape Instagram and other feeds show uncropped), `16:9` (slides), `a4` or `a4-landscape`. Leave it out to shape the image to the map. |
| `stats` | Big-number cards, up to 4, separated by `\|`: a region name (its name and value, with a pointer), or `highest`, `lowest`, `total` or `average`. |
| `zoom` | Magnified insets of small or crowded places, up to 3, separated by `\|`: a named area (`Northeast` or `New+England` on US maps; `Delhi`, `Goa` or `Northeast` on India; `Benelux`, `Balkans`, `Baltics`, `British+Isles`, `Caribbean`, `Gulf+states`, `Central+America`, `West+Africa` on world and Europe maps), a region name, or `auto` for the most crowded spot. |
| `rank` | A ranked list beside the map: `top5`, `bottom5` or `both5` (any number from 1 to 10). `number` or `logic` mode only. |

## Writing rules

- **Spaces** become `+`: `title=Population+by+state`.
- **Never** put `#`, `%`, `&` or `=` inside a value. They break the link. Write "pct" instead of "%", and "and" instead of "&".
- **Region names:** use the region's usual name or its exact name from the regions file. Small spelling slips are fine, because the app matches names leniently. A region that the regions file lists as `Name=ID` must be written by its ID instead (its name has a comma or a special character, or another region shares it).
- **Colors** are 6-digit hex without `#`: `CC3433`.
- **Numbers** are plain: `52.3`, not `52.3%` or `1,200`.
- **Notes, pins and texts** use `|` between entries and `:` after the region name; `stats` and `zoom` use `|` between entries. Their text may contain commas but never `|`, `#`, `%`, `&` or `=`. Keep each note to one short sentence.
- Regions you leave out of `data` stay uncolored. When the map opens, the app lists any names it couldn't match.
- Deliver the link as `[Open the map](…)`, never as a bare URL, with no spaces or line breaks inside it.

## Examples

Category (`tag`):

```
[Open the map](https://createmymaps.com/app?utm_source=claude&utm_medium=plugin&utm_campaign=createmap#p=1&map=usa-albers&mode=tag&title=2024+US+Presidential+Election&legend=Winner&cats=Republican:CC3433,Democratic:1F5AA6&data=Texas:Republican,Florida:Republican,California:Democratic,New+York:Democratic&source=AP)
```

Results legend: each category carries its number and a line under its name, drawn as bars (`lstyle=bars`):

```
[Open the map](https://createmymaps.com/app?utm_source=claude&utm_medium=plugin&utm_campaign=createmap#p=1&map=usa-albers&mode=tag&title=2024+US+Presidential+Election&legend=Electoral+votes&lstyle=bars&cats=Republican:CC3433:312:Trump,Democratic:1F5AA6:226:Harris&data=Texas:Republican,Florida:Republican,California:Democratic,New+York:Democratic&source=AP)
```

A poster for Instagram (`layout`, `size`), with a zoom, a stat card and a results legend:

```
[Open the map](https://createmymaps.com/app?utm_source=claude&utm_medium=plugin&utm_campaign=createmap#p=1&map=usa-albers&mode=tag&title=2024+US+Presidential+Election&legend=Electoral+votes&desc=Winner+in+each+state&layout=poster&size=4:5&zoom=Northeast&stats=Pennsylvania&lstyle=bars&cats=Republican:CC3433:312:Trump,Democratic:1F5AA6:226:Harris&data=Texas:Republican,Florida:Republican,Pennsylvania:Republican,Georgia:Republican,California:Democratic,New+York:Democratic,Massachusetts:Democratic,New+Jersey:Democratic&source=AP)
```

A ranked layout (`layout=ranked`, `rank`):

```
[Open the map](https://createmymaps.com/app?utm_source=claude&utm_medium=plugin&utm_campaign=createmap#p=1&map=south-asia&mode=number&title=GDP+per+person+in+South+Asia&legend=USD+thousands&layout=ranked&rank=both3&colors=FEF3C7,F59E0B,7C2D12&data=Maldives:12.5,Sri+Lanka:3.8,Bhutan:3.7,India:2.5,Bangladesh:2.6,Pakistan:1.5,Nepal:1.4,Afghanistan:0.4&source=World+Bank+2023)
```

Gradient (`number`):

```
[Open the map](https://createmymaps.com/app?utm_source=claude&utm_medium=plugin&utm_campaign=createmap#p=1&map=india-new&mode=number&title=India+population+by+state&legend=Population+(millions)&colors=FEF3C7,F59E0B,7C2D12&data=Uttar+Pradesh:240,Maharashtra:130,Bihar:125,Sikkim:0.7&source=Census+estimates+2024)
```

Threshold rules (`logic`):

```
[Open the map](https://createmymaps.com/app?utm_source=claude&utm_medium=plugin&utm_campaign=createmap#p=1&map=world&mode=logic&title=Internet+access&legend=Population+online+(pct)&rules=ge90:065F46:90+or+more,ge60:34D399:60-89,lt60:FDE68A:Under+60&data=Norway:99,Brazil:84,India:52)
```

A color per region (`flat`):

```
[Open the map](https://createmymaps.com/app?utm_source=claude&utm_medium=plugin&utm_campaign=createmap#p=1&map=europe&mode=flat&title=Countries+I+have+visited&data=France:10B981,Italy:10B981,Spain:10B981)
```

Gradient with insight callouts (`notes`) and a pin (`pins`):

```
[Open the map](https://createmymaps.com/app?utm_source=claude&utm_medium=plugin&utm_campaign=createmap#p=1&map=united-kingdom-counties&mode=number&title=Licensed+cars+by+UK+county&legend=Cars+(thousands)&colors=FFF5EB,7F2704&data=Lancashire:2720,Greater+London:2631,Scotland:2600,Rutland:26&notes=Lancashire:Most+cars,+about+2.7m+including+Greater+Manchester|Rutland:Fewest+cars,+about+26k&pins=Greater+London:London&source=DfT+vehicle+licensing+statistics)
```

## Printable map

A blank map set up for printing uses a normal query instead of `#p=1`. Put the map id in `map=` and keep `print=1`:

```
https://createmymaps.com/app?utm_source=claude&utm_medium=plugin&utm_campaign=createmap&map=MAP&print=1
```

It takes no other parameters. Example:

```
[Open the printable map](https://createmymaps.com/app?utm_source=claude&utm_medium=plugin&utm_campaign=createmap&map=europe&print=1)
```

## Maps without a regions file

Maps listed with `"file": null` in `catalog.json` have no bundled region list (the largest maps, US counties by state and the pre-2008 Indian constituency sets). Don't write links for them: their region names are not bundled, and the big ones would make the link too long anyway. SKILL.md says what to offer instead.
