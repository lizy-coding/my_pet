# MQ Codex Pet

MQ is a custom Codex desktop pet generated from the owner's gray cat reference photos.

![MQ contact sheet](preview/contact-sheet.png)

## Install

Copy the `mq` folder into your local Codex pets directory:

```sh
mkdir -p ~/.codex/pets
cp -R mq ~/.codex/pets/mq
```

Then restart Codex Desktop or reselect the pet from the pet settings.

## Files

- `mq/pet.json`: pet manifest.
- `mq/spritesheet.webp`: 8x9 animated spritesheet.
- `preview/contact-sheet.png`: visual preview of all animation rows.

## Animation States

- `idle`
- `running-right`
- `running-left`
- `waving`
- `jumping`
- `failed`
- `waiting`
- `running`
- `review`

## Validation

The published spritesheet was validated as:

- Format: WebP RGBA
- Size: 1536 x 1872
- Transparent unused cells
- No validation errors or warnings
