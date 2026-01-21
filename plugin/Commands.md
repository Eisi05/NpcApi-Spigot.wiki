# Commands

## Core

- `/npc create`
- `/npc copy <uuid>`
- `/npc edit` (toggle edit-mode)
- `/npc list` (opens NPC list GUI)
- `/npc tp <uuid>`
- `/npc tphere <uuid>`
- `/npc reload`
- `/npc version`
- `/npc update` (checks for a new plugin version)

## Config

- `/npc config reload`
- `/npc config debug [true|false]`
- `/npc config avoid-command-check [true|false]`
- `/npc config look-at-update-interval [ticks]`
- `/npc config input-time [seconds]`
- `/npc config auto-update [true|false]`
- `/npc config placeholder-timer [ticks]`
- `/npc config list`

## Exceptions (startup load failures)

- `/npc exceptions [page]`
- `/npc exceptions show <name>`
- `/npc exceptions delete <name>`

## Paths

All path commands are under:

- `/npc path ...`

Main subcommands:

- `point add [index] [location] [rotation]`
- `point remove [index|location]`
- `point list [page]`
- `point clear`
- `create [name] [maxIterations] [allowDiagonalMovement]`
- `delete <name>`
- `list [page]`
- `visualize [name]`
- `visualize points`
- `record start|stop`
- `test <name> [speed]`
- `edit <name>`

## Wait trigger

Used with the `Wait` click action (command mode):

- `/npc wait <player> <name> [values...]`
