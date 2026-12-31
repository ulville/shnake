# Shnake

A faithful clone of the classic mobile Snake game for terminals written in __\* pure bash__.

> \* except the use of stty -echo. Could not find a way to do it in pure bash for now

Feed the snake to make it grow. Avoid walls and your own tail. Enjoy!

> [!CAUTION]
> It can be addictive. I cannot count how many times I just lost myself in playing
> when I should be just testing a change in the code.

## Game Play

![shnake continue screen record](/assets/shnake-continue.gif)

## Touch Screen Controls

![shnake touch screen record](/assets/touch.gif)

## Keyboard Controls

- Snake can be controlled using `arrow keys`, numpad `2468` keys, `wasd` keys or `hjkl` vim keys.
- Press `q` to quit
- Press `p` or `esc` or `space key` to pause the game

## Features

- Save high scores to a score-board file.
- Save game on quit. Continue where you left from.
- Set speed by `-i <interval_in_milliseconds>`
- On-Screen controls for touch screens. Intended for mobile usage like Termux. Enable by `-t`
