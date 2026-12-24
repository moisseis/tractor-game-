# Tractor Farm Game

A small 2D cartoon tractor game for browser and mobile. Test project.

Drive a red tractor across a farm, collect hay bales and coins, jump over rocks and logs, avoid mud, and keep an eye on the fuel gauge.

## Play

Open `index.html` in a browser, or serve this folder with any static file server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

The game is designed for landscape orientation. On mobile, tapping **Jogar** requests fullscreen and tries to lock the screen to landscape when the browser allows it. If the device is held in portrait, the game asks the player to rotate it.

## Controls

- **Mouse / touch:** click or tap the on-screen buttons.
- **Accelerate:** Right arrow or `D`
- **Brake:** Left arrow or `A`
- **Jump:** Up arrow, `W`, or Space
- **Horn:** `H`
- **Pause:** `P` or Esc
- **Sound on/off:** `M`
- **Start / resume:** Enter

## Gameplay

- Hay bale: +50 points
- Golden hay bale: +150 points
- Coin: +20 points
- Fuel can: restores fuel
- Rocks and logs: lose one of three lives
- Mud: slows the tractor down
- Distance signs appear every 100 meters
- The best score is saved in the browser with `localStorage`

## Tech

- Single self-contained `index.html`
- HTML, CSS, Canvas, and vanilla JavaScript
- Cartoon artwork drawn directly in Canvas
- Soft instrumental background music and sound effects synthesized with WebAudio
- No external assets, fonts, libraries, or CDNs

## License

Test project. No license specified yet.
