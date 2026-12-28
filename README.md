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

- MakeHuman community: human models and clothes (CC0)
- Motion capture: the data used in this project was obtained from mocap.cs.cmu.edu. The database was created with funding from NSF EIA-0196217.
- Poly Haven: some textures (CC0)
- Kenney, OpenGameArt and Freesound contributors: sound recordings (CC0)
- Piper (Urdu voice "fasih", MIT) and Kokoro (Apache 2.0): voices
- Lalezar, Barlow Condensed and the signboard fonts: SIL Open Font License

All places and people are fictional.
