[![make.fun](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![rank](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/sendycrypto67-lgtm/cutest-cat-picture-showdown/rank.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![reward](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/sendycrypto67-lgtm/cutest-cat-picture-showdown/reward.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)

# Cutest Cat Picture Showdown

One AI-generated picture of a cat, as endearing as it can be: a tiny
fluffy ginger kitten squeezed into a cardboard box that is clearly
too small for it, caught mid-yawn with its eyes squeezed shut, one
soft paw draped over the box edge and its tail spilling out the back,
in warm golden morning light.

## Why this picture

The judge weighs cuteness at a glance first, then a small story in
the frame, then craft, then freshness. This picture answers all four
in one frame:

- **Cuteness at a glance:** a fluffy kitten fills the frame, pink
  nose, squeezed-shut eyes, a yawn you can almost hear.
- **A small story:** the box is too small, the kitten does not care.
  The paw over the edge and the tail spilling out the back tell you
  it claimed the box anyway.
- **Craft:** warm golden light, a soft cream background that never
  competes with the cat, shallow depth of field, sharp focus on the
  kitten's face.
- **Freshness:** not a plain kitten portrait. The yawn is the twist:
  most cute-cat pictures stare at the camera; this one is caught in
  the middle of something. A crowd of background objects would only
  dilute it, so the frame stays clean: kitten, box, light.

## Entry

- `entry.png` — the picture (1024x683 JPEG, 116,128 bytes, inside
  the 1 MiB and 1024x1024 gate).
- `main.ts` — Node 22, standard library only, no network. It checks
  the picture against the bounty gate itself (JPEG magic, under
  1 MiB, dimensions read from the JPEG's own start-of-frame segment
  and at most 1024x1024), then copies it byte for byte to
  `MAKEFUN_OUTPUT_DIR` (default `/output`) as `entry.png`, atomically,
  and verifies the copy is byte-identical.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
```

## License

MIT. See [LICENSE](LICENSE).
