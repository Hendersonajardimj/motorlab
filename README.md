# MotorLab

An interactive robotics lesson about motor feedback. Inspect a schematic motor, wheel and encoder, predict the effect of load, then compare a fixed drive command with a proportional–integral controller.

[Try the lesson](https://hendersonajardimj.github.io/motorlab/)

## Try it

1. Read the short lesson. Two identical motors turn side by side in a no-load preview: one driven by a fixed command, one by feedback.
2. Choose predictions in step 02 and record them to unlock the comparison.
3. Press **Run load test** under the motors. The same load arrives at 4 seconds and ends at 9. Pause, reset, or drag the timeline (arrow keys work too) to revisit any moment.
4. Compare the measured speeds and drive, then try the unreachable-target preset.
5. Explain the chain of causes and check your four statements against the run.

## Engineering decisions

- A deterministic first-order motor model separates simulation from rendering. The PI controller uses feedforward and conditional integration to prevent windup at the drive ceiling.
- The mechanism is drawn from the same model samples as the graph. Each wheel turns by its own simulated angle (shown at 0.2×), a brake shoe closes while the load is applied, each motor's band glows with its drive command, and the encoder pickup flashes as marks pass. Only the feedback motor has a cable from its encoder back to its controller. A caption, the readouts and the control-loop line state the numbers for the moment on screen.
- Three.js supplies the inspectable 3D scene. Keyboard camera controls, a still view and a face-on 2D fallback keep the lesson usable without motion or WebGL. Add `?fallback=1` to force the fallback.
- Motion follows the system reduced-motion setting unless the learner chooses otherwise with **Still view**. In still view the parts stay put while the experiment, readouts, graph and timeline keep working. Progress saved by earlier versions is kept; a record that predates this setting is copied once, untouched, to `motorlab-public-progress-v1-before-motion-setting`.
- Predictions are recorded before a run. Changing its parameters invalidates the prior prediction and results so the evidence corresponds to the current settings.
- Progress stays in the browser. Export it as JSON, or keep a backup when starting a fresh lesson.
- The coach checks the chosen statements against the run and saves the written note.

## The model

Each motor is a first-order model: `dω/dt = (200u − ω − d) / 0.65`, integrated with a 0.01-second Euler step. Load is an equivalent speed loss, not torque; normalized drive is not voltage or current. The loaded steady-state capacity is `max(0, 200 × drive ceiling − load)` rpm.

At the default 100 rpm target and 45 rpm-equivalent load, the fixed command approaches 55 rpm while feedback recovers near 100 rpm. At an 80% ceiling and 70 rpm-equivalent load, capacity is 90 rpm: feedback cannot achieve a 160 rpm target. The model leaves out electrical dynamics, sensor noise, delay and thermal limits. The wheels turn at 0.2× speed so you can follow them.

## Run locally

Requires Node.js 22 or later and npm.

```sh
npm ci
npm test
npm run build
npm start
```

Open `http://127.0.0.1:4319`. `MOTOR_LAB_PORT` changes the server port. `dist/` is a standalone static site that also works under a subdirectory such as GitHub Pages; `MOTOR_LAB_BASE=/motorlab npm start` serves it the way Pages does, at `http://127.0.0.1:4319/motorlab/`, including the redirect without a trailing slash and the 404 page. The build versions the app's own modules by content so a page never mixes cached files from two releases.

## Tests and deployment

`npm test` covers the model, the coach, the animation frames, the motion setting and the build. Every pull request runs the tests and builds the static site; merges to main deploy it to GitHub Pages.

`scripts/browser-check.mjs` runs the built lesson in Chromium: playback, keyboard scrubbing, reduced motion, the 2D fallback and four screen widths. It needs `playwright-core` and a Chromium.

## Credits and license

I built this lesson with AI assistance while learning robotics. The side-by-side motors and phase timeline were inspired by Techartist’s Two Hearts lesson.

MIT licensed. Three.js has its own MIT license, included in `THIRD-PARTY-NOTICES/three-LICENSE.txt` and in the build.
