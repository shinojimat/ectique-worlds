# ectique-worlds

The list of Ectique's VRChat worlds, read by the worlds board inside each world when someone comes in (community kit).
Made by `_kits/community/profile/render.py` from `profile/profile.json`; do not edit by hand.

## live/ (kit 2.0: the same files for every world)

Each world reads these three and lays them out in its own look (`CommunityWorldsLive`): its own cards and colours, the names in its own
type, the white text tinted with its own ink.

- `live/worlds.json`: `v` (changes when anything in the three files changes), `thumbs` and `text` (the two pictures' sizes) and `worlds`
  (`id`, `name`, `ascii`, and rects `[x, y, w, h]` in picture pixels from the top left: `thumb` in thumbs.png; `nameBox`, `line`, `chips`
  and, for the first (featured) world, `long` in text.png)
- `live/thumbs.png`: the worlds' pictures, 4:3
- `live/text.png`: white text on transparent: names, one-line descriptions, platforms, the featured world's long description

## worlds.json, worlds.png (the boards before 2.0)

The whole board as one picture in the kit's own look, with the places to press. Read by the worlds uploaded before 2.0; kept until they
are uploaded again with the live board.
