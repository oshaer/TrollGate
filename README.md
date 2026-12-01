# TrollGate

A small text adventure that looks like a Turbo Pascal program running in MS-DOS text mode in 1987.

A troll guards a bridge. The toll is three truths: where you come from, what you have repaired, and what you want to build. The troll checks each answer against every answer it has heard before, and lets you cross only when all three are new. An answer can be one word or a whole sentence.

## Play

Open `index.html` in any browser, or play it online at <https://oshaer.github.io/TrollGate/>.

Press Enter on the title screen, then type commands at the `>` prompt:

| Command | What it does |
| --- | --- |
| `LOOK` or `L` | Describe where you are |
| `GO NORTH` or `N` | Walk north (also `S`, `E`, `W`) |
| `HELP` | List the commands |
| `QUIT` | End the program |

Walk north to reach the troll. Pressing any key while text is printing makes it print the rest at once. There is also a hidden command, `LEDGER`, that shows every answer the troll has collected.

## The ledger

The troll's ledger is saved in the browser's `localStorage`, so answers carry over between visits and between players on the same computer. If storage is not available, the ledger lasts for the current visit only.

To clear it, open the browser's developer console on the page and run:

```js
localStorage.removeItem("TROLLGATE.LEDGER")
```

Then reload the page. The ledger starts again with only its starting answers.

## The code

Everything is in `index.html`. The JavaScript is written the way a beginner would have written Pascal in 1987: small named procedures, `if`/`else`, `for` and `while` loops, and `setTimeout` for the slow typing. It uses no libraries.
