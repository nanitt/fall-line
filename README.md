# Fall Line

A slope trainer for green reading that runs in your phone's browser.

<img src="screenshot.png" alt="Fall Line practice screen" width="320">

**[Open it on your phone](https://nanitt.github.io/fall-line/)**

## How it works

1. **Feel it.** Stand on the spot and guess the slope with your feet.
2. **Measure it.** Lay the phone flat on the green for a two-second capture.
3. **Compare.** See your guess against the measured slope and the direction of the fall line.

Your reads are saved on your device, with your average miss, your bias and an error distribution.

## Accuracy

- **Calibration:** zero the phone on a surface you trust to be flat.
- **Precision mode:** capture twice, turning the phone 180° in between, to average out sensor bias.

## Running it

Everything is in `index.html`, with no build step or dependencies. Phones need to load it over HTTPS and may ask for motion sensor permission. On a computer, choose demo mode to try it with simulated readings.
