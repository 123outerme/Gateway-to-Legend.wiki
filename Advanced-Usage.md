## FPS Limit / Cap
The FPS, or frames-per-second, for the uninitiated, is locked at 60 FPS by default. You can change this cap or remove it entirely by going to the "Change FPS" option in the Settings menu. You can also change it by going directly into `GatewayToLegend.cfg` and modifying the line that starts with `FPS=`.
For example, if that line reads `FPS=80`, then the game will run at its closest approximation to 80 FPS. Usually that means a few FPS above the target. For example, when locked at 60 FPS, the game actually runs closer to 62 FPS, due to the fact that 1000 ms / 60 FPS = 16.6666... ms, as the time that should be spent per frame. This isn't a whole number of ms, so I round down to 16 ms, which makes the FPS a little faster.
If that line reads `FPS=0`, then framecap is disabled and the game will run as fast as your computer lets it. However, code timings are based on milliseconds and not on frames, so everything should happen at the same rate, regardless of the framerate.

## Accessing Console
Run `GatewayToLegend.exe -d` or `GatewayToLegend.exe --debug` in a console of your choice. Doing so will activate debug mode, which will allow you to access the console by pressing `~` in the overworld. You have many choices for commands, which is covered more extensively in the [Console page](Console#commands).

## Sound Test
At any time, you can access the Sound Test menu under Options -> Sounds. Here you can play back music or sound effects, as much as you like.