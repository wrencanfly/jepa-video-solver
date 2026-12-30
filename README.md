# jepa-video-solver

A seamless loop of a robot hand spinning a pen. One command, no install on macOS:

```sh
open https://wrencanfly.github.io/jepa-video-solver
```

On Linux, use `xdg-open`. With ffmpeg installed:

```sh
ffplay -loop 0 https://wrencanfly.github.io/jepa-video-solver/pen.mp4
```

The clip is cropped from `figures/pen-spin.mp4` in [Trinkle23897/beating-neural-nets](https://github.com/Trinkle23897/beating-neural-nets). All credit for the video goes to its author.
