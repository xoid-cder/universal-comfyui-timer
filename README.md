# Universal ComfyUI Timer

A customizable on-screen timer for ComfyUI. Track how long a generation has been running, see the previous run time, and adjust the timer’s appearance and completion chime to fit your setup.

The timer interface is styled with CSS, with its browser-side behavior handled by JavaScript.

## Features

- **Live generation timer** — Displays the current run time in hours, minutes, and seconds.
- **Previous run time** — Optionally show the most recently completed generation alongside the active timer.
- **Completion chime** — Enable a chime for this timer, or mute run timers globally.
- **Sound controls** — Choose a completion sound, set its volume, and preview it from the settings panel.
- **Flexible placement** — Drag the timer to a custom position, or select a position from the display options.
- **Appearance controls** — Choose the clock color and adjust its opacity.
- **Quick reset** — Reset the timer’s position from the settings panel.

## Screenshots

### Timer display

![Timer showing the current generation time and timer controls](docs/images/timer-display.png)

### Timer settings

![Settings for chimes, sound, volume, position, color, opacity, previous time, and position reset](docs/images/timer-settings.png)

### Current and previous run times

![Timer displaying the previous run time above the current run time](docs/images/timer-previous-run.png)

## Installation

1. Download `comfyglobaltimer.rar` from the [v1.0.0 release](https://github.com/xoid-cder/universal-comfyui-timer/releases/tag/timer).
2. Extract the node folder into your ComfyUI `custom_nodes` directory.
3. Restart ComfyUI.

## Releases

Get the packaged download from the [releases page](https://github.com/xoid-cder/universal-comfyui-timer/releases).
