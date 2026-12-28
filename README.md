# Terminal adventure

Play a turn-based text adventure using keyboard choices.

[![CI](https://github.com/Sohail-AI-Architect/cli_adventure_game/actions/workflows/ci.yml/badge.svg)](https://github.com/Sohail-AI-Architect/cli_adventure_game/actions/workflows/ci.yml) ![TypeScript](https://img.shields.io/badge/TypeScript-155e75?style=flat-square) ![Node.js](https://img.shields.io/badge/Node.js-374151?style=flat-square) ![License](https://img.shields.io/badge/license-MIT-166534)

[Check runs](https://github.com/Sohail-AI-Architect/cli_adventure_game/actions) · [Report an issue](https://github.com/Sohail-AI-Architect/cli_adventure_game/issues)

## How it works

The game loop reads an action, updates player and opponent state and displays the outcome.

## Run locally

Use Node.js 24 and npm.

~~~sh
git clone https://github.com/Sohail-AI-Architect/cli_adventure_game.git
cd cli_adventure_game
npm ci --ignore-scripts
node index.js
~~~

Start a round, choose an action and check the updated health values.

No environment keys are required for this example.

## Verify changes

~~~sh
npm ci --ignore-scripts
node --check index.js
~~~

## Attribution

The package credits Syeda Shanzay as the author.
