# Emotional support alligator simulator

A 3D office game that runs in the browser, built with [three.js](https://threejs.org). You are Gary, a certified emotional support alligator in a red vest, loose in an office from 9 to 5.

**Play:** https://alligator-simulator.stanislavlabs.com

## Things to do

- Eat staplers, laptops, other people's lunches and the birthday cake
- Smash printers (the coworkers cheer), desks, vending machines and the servers
- Run straight through glass and cubicle walls
- Comfort stressed coworkers
- Eat the boss's toupee and wear it
- Dodge Denise from HR, or bite her clipboard to appeal a write-up
- Get your performance review at 5:00, or stay late with no clock

A workday lasts four minutes. Gary makes office jokes the whole time.

## Controls

| Key | Action |
|---|---|
| WASD or arrows | Move |
| J or Space | Chomp |
| K | Tail |
| L or E | Support the nearest coworker |
| B | Burp, once the meter is full |
| P or Esc | Pause |
| Drag | Look around |

Phones and tablets get a joystick and buttons.

## How it works

Everything is in `index.html`, with no build step and no image or sound files.

- **Gary:** a body mesh bent along a chain of 36 rings each frame, so the tail follows and whips.
- **Office:** more than 200 props, each baked into one coloured mesh, that can be eaten, thrown or broken.
- **Debris:** pooled instanced chunks and fluttering paper.
- **Sound:** effects and elevator music are synthesised with the Web Audio API. Gary's voice uses the browser's own speech.

three.js 0.149.0 loads from the jsDelivr CDN, so the game needs an internet connection. Your best score is saved in the browser.

## Run it locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000.
