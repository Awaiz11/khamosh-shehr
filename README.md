# Khamosh Shehr

A first-person co-op zombie shooter set in Lahore at night, played straight in the browser with Urdu voices. Season 1 has twelve missions with two endings, Season 2 has begun with its first four episodes, and there is a survival mode, three AI teammates and six special infected.

Plain HTML, CSS and JavaScript modules on raw WebGL2, with no libraries. The game files are packed in `pack/`; Cloudflare Pages unpacks them when it builds https://khamosh-shehr.pages.dev, and the old Vercel address forwards there. To run it on your own machine:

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
| Shift, Ctrl, Space | Run, crouch, jump (hold Space to bunny hop) |
| M, Esc | Sound, pause |

Phones get on-screen buttons.

## Story

Short in-game films tell the story across twelve missions: how the city fell silent, what Aawaiz has forgotten, who the crying girl is, and one last choice with two endings. In the prison the guns are gone and every standing footstep wakes the sleepers. Voices are in Urdu; menus, objectives and subtitles are in English.

Season 2, "The Voice", picks up forty days later. In Season 1 you had to stay quiet; now you cannot trust anything you hear. Part one (episodes 1 to 4) goes from a Lahore drowned in fog to the motorway, a train full of sleeping passengers on a bridge, and the Khewra salt mine. Episodes 5 to 12 are still to come.

## Credits

- MakeHuman community: human models and clothes (CC0)
- Motion capture: the data used in this project was obtained from mocap.cs.cmu.edu. The database was created with funding from NSF EIA-0196217.
- Poly Haven: some textures (CC0)
- Weapons, CC BY 4.0, repainted and re-fitted for this game: "M1911 pistol" by egorbelous; "MP5 Submachine Gun" by Rotuma; "FPS Arms remington (shotgun)" by ccransh with the 870 by tris09; "M24 Bounty Hunter Sniper Rifle" by Naudaff3D (all on Sketchfab, https://creativecommons.org/licenses/by/4.0/)
- AK-47: the Operation Steel Tide mesh by AetherRadar and its sources (nisu, taradavies, Quaternius), MIT / CC0. The rifles, pistol and shotgun came by way of the IRONLINE project by Kwuang Tang (MIT)
- Gloved first-person arms, CC BY 4.0, recoloured and re-posed for this game: "Fps arms" by bumstrum (DJMaesen, https://sketchfab.com/3d-models/fps-arms-9452ce4cddde4110a4fd73e555a8e412), with the arm rig and grips of "FPS AK-74m animations", "FPS pistol animations", "FPS animations sniper rifle" and "FPS Arms remington (shotgun)" by ccransh (Sketchfab), by way of the IRONLINE project
- The Free Firearm Sound Library (Ben Jaszczak et al., Still North Media): every gunshot and every reload sound, from field recordings of an AK-47, 1911, Swedish K, PPSh, Winchester Model 12, Benelli Nova, Charles Daly, Tikka T3 and Mosin Nagant (CC0)
- GunLib by Deases and the Freesound recordists it lists: weapon handling sounds (CC0)
- rubberduck, lavender.pet, Ben Burnes, HOA, Kenney, OpenGameArt and Freesound contributors: creature, horror and other sound recordings (CC0)
- Supertonic 3 (Supertone Inc., OpenRAIL-M): the characters' voices. They are computer generated, not recordings of real people
- Lalezar, Barlow Condensed and the signboard fonts: SIL Open Font License

All places and people are fictional.
