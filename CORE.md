# Core dependency

This repo is the **Web** branch of the Divine Insight platform. It does not own
the tarot card data.

The canonical dataset lives in **Divine Insight Core**:

https://github.com/mal494/divine-insight-core

## Pinned version

```
core.version = v1.6.1
```

That is deck 4.6.1, schema 1.6.1. This repo keeps no copy of the dataset.
`scripts/generate-deck.mjs` fetches it from the public Core repo. The tag comes
from `core.version`. The filename is the separate `DATASET` constant in the
script (`tarot_data_v1.6.1.json`). Bump both when the filename changes.

```
https://raw.githubusercontent.com/mal494/divine-insight-core/<tag>/data/tarot_data_v1.6.1.json
```

## Generated deck

`src/data/deck.generated.ts` is built by that script and committed, so the app
build itself needs no network. Regenerate with:

```
node scripts/generate-deck.mjs
```

`TarotCard.id` is the Core `slug`, not Core `id` or `key`. Artwork URLs use that id.

| Generated field | Source |
| --- | --- |
| `id` | Core `slug` |
| `name`, `astrology` | copied |
| `arcana` | `"major"` or `"minor"` from Core `arcana == "Major"` |
| `suit` | Core `suit`, or `null` for majors |
| `meaning` | `meanings.upright.description` only. Reversed text is dropped |
| `keywords` | the first three `meanings.upright.keywords`, lowercased. A card with one or two keywords still passes |
| `element` | majors: Core `element` as written, including a compound such as `Earth/Fire`. Minors: the suit map (Wands Fire, Cups Water, Swords Air, Pentacles Earth), not Core `element` |
| `numerology.value` | Core `number` |
| `numerology.note` | majors: `deck-presentation.json` `majors[slug].numerologyNote`. Minors: `numerologyByValue[number]` plus `suitNumerologyFlavor[suit]` |
| `symbol` | majors: `majors[slug].symbol`. Minors: `suitGlyphs[suit]`. A missing major entry becomes `"?"` |

Not copied: `short_description`, `key`, `card_type`, `tags`, `life_domains`, `elemental_weight`, `positional_weights`, `positional_text`. Core v1.6's `short_description` does not change the generated type.

The script throws when the card count is not 78, a slug is duplicated, upright
meaning or keywords are empty, or `symbol` or the numerology note is `""`. A
missing major numerology note is `""` and fails. The `"?"` glyph does not.

Glyphs and numerology notes live in `scripts/deck-presentation.json`. That file
is hand-maintained. Core does not carry them.

## Artwork

Faces: `public/cards/<slug>.webp`. `src/data/artwork.ts` builds `ART_IDS` from
every generated id, so `artUrlFor` returns `/cards/<id>.webp` for the whole
deck. `CardFace` draws the glyph underneath and covers it when the image loads.
A failed image, or an id that is not in the deck, leaves the glyph.

The back CSS uses `/card-back/card-back.webp`
(`public/card-back/card-back.webp`). `public/cards/card-back.webp` and
`public/cards/card-back-rare.webp` are not referenced. Core
`art/manifest.json` maps slugs to Rider-Waite basenames; this repo's filenames
are the slugs.

## Rules

1. Never edit card copy in this repo. Card changes land in Core first.
2. Never hand-edit `src/data/deck.generated.ts`. Regenerate it.
3. To take a new dataset: cut the Core release, bump `core.version`, update
   `DATASET` in the generator if the filename changed, rerun it, and commit the
   regenerated deck in the same PR.
