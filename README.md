# so_long

![so_long screenshot](screenshot.png)

A small top-down game in C, written for the 42 curriculum with MiniLibX. You walk through a maze, pick up every coin, and the exit opens once the last one is gone.

Most of the work is in reading the map safely. A `.ber` file is rejected if it isn't rectangular, isn't closed by walls, has the wrong number of players or exits, has no coins, or uses unknown characters. After that, a flood fill from the player checks that every coin and the exit can really be reached.

The bonus version adds enemies (`N` on the map) that end the game on contact, and shows the move count inside the window.

## Build and run

The MiniLibX in this repo is the macOS version.

```sh
make
./so_long maps/mandatory/valid.ber

make bonus
./so_long_bonus maps/bonus/<map>.ber
```

Move with WASD or the arrow keys, quit with Esc.

`maps/` also holds broken maps (`no_exit.ber`, `invalid_path.ber`, ...). `test.sh` and `test_bonus.sh` run the game on all of them, so you can see that each one is refused with a proper error.

## Map characters

| Char | Meaning |
| --- | --- |
| `1` | wall |
| `0` | floor |
| `P` | player start |
| `C` | coin |
| `E` | exit |
| `N` | enemy (bonus only) |
