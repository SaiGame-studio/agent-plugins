# SaiGame agent plugins

Plugins for Claude Code and Codex from SaiGame Studio. The **ss-go Lua** plugin helps agents write, review, and debug Lua 5.1 scripts for the SaiGame server. It includes the server's Lua API contract and the return schemas of the `game.*` APIs.

## Claude Code

```sh
claude plugin marketplace add SaiGame-studio/agent-plugins
claude plugin install ss-go-lua@saigame
```

Start a new Claude Code session and run `/ss-go-lua:ss-go-lua`, or just ask Claude to write a SaiGame Lua script.

## Codex

```sh
codex plugin marketplace add SaiGame-studio/agent-plugins
```

Then start `codex`, run `/plugins`, open the **SaiGame** tab and install **ss-go Lua**. In the Codex app, open **Plugins** and add it from the same marketplace. Start a new session and ask Codex to use the **ss-go Lua** skill.

## Using the plugin

Describe the game logic and the expected `payload` and `output` schemas. The agent returns a Lua script body that follows the server's sandbox rules.

## Updating

- Claude Code: `claude plugin marketplace update saigame`
- Codex: `codex plugin marketplace upgrade saigame`

## License

MIT
