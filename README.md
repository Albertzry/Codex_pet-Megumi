# Megumi Codex Pet

Megumi is a pixel-art Codex desktop pet inspired by Megumi Kato's quiet, gentle visual style: short dark bob hair, white beret, pink cardigan, white blouse, white skirt, and a calm understated expression.

![Contact sheet](qa/contact-sheet.png)

## Install

Copy the pet folder into your Codex pets directory:

```bash
mkdir -p ~/.codex/pets/megumi
cp pet/pet.json ~/.codex/pets/megumi/pet.json
cp pet/spritesheet.webp ~/.codex/pets/megumi/spritesheet.webp
```

Then restart Codex or reopen the pet appearance picker and select **Megumi**.

## Files

- `pet/pet.json` - Codex pet manifest.
- `pet/spritesheet.webp` - Final 8x9 Codex pet spritesheet.
- `qa/contact-sheet.png` - Visual QA sheet for all states.
- `qa/previews/*.gif` - Per-state animation previews.
- `qa/validation.json` - Atlas validation output.
- `source/` - Source prompt and pet request metadata.

## States

Megumi includes all Codex pet states:

- `idle`
- `running-right`
- `running-left`
- `waving`
- `jumping`
- `failed`
- `waiting`
- `running`
- `review`

The final atlas validates with transparent alpha, no transparent RGB residue, and no validation errors.
