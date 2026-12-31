# Khamosh Shehr

A first-person co-op zombie shooter set in Lahore at night, played straight in the browser with Urdu voices. Six story missions, a survival mode, three AI teammates and six special infected.

Plain HTML, CSS and JavaScript modules on raw WebGL2, with no libraries. The game files are packed in `pack/`; Vercel unpacks them when it builds. To run it on your own machine:

```
mkdir public && cat pack/game.tar.gz.* | tar xz -C public
cd public && python3 -m http.server
```

## Controls

| Key | Action |
|---|---|
| W A S D, mouse | Move, look |
| Left click, right click | Shoot, shove |
| R, E, F | Reload, use, torch |
| 1 to 5 | Weapons, bomb, first aid, pills |
| Shift, Ctrl, Space | Run, crouch, jump |
| M, Esc | Sound, pause |

Phones get on-screen buttons.

## Credits

- MakeHuman community: human models, hands and clothes (CC0)
- Motion capture: the data used in this project was obtained from mocap.cs.cmu.edu. The database was created with funding from NSF EIA-0196217.
- Poly Haven: some textures (CC0)
- The Free Firearm Sound Library (Ben Jaszczak et al., Still North Media): gunshot recordings (CC0)
- GunLib by Deases and the Freesound recordists it lists (serøutōnin--deprivəd, TheRichardGamer, lumikon, GFL7, LeMudCrab, areniporgen and others): shots and reload recordings (CC0)
- rubberduck, lavender.pet, Ben Burnes, HOA, Kenney, OpenGameArt and Freesound contributors: creature, horror and other sound recordings (CC0)
- Supertonic 3 (Supertone Inc., OpenRAIL-M): the characters' voices. They are computer generated, not recordings of real people
- Lalezar, Barlow Condensed and the signboard fonts: SIL Open Font License

All places and people are fictional.
