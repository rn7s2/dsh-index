# dsh-index

A plugin index for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness). It lists the four bundles I maintain, each pinned to a commit.

The current releases require DeepSeek Harness **0.3.0-rc.2+** (below 0.4.0).

| Bundle | What it does |
|---|---|
| `dsh-claude-oauth` | Claude OAuth sign-in and Claude model registration |
| `dsh-lore-memory` | Per-workspace lore and agent memory, with one page to manage every scope |
| `dsh-multi-workspace` | Combines several folders into one workspace |
| `dsh-session-header` | Sends the session UUID as `x-claude-code-session-id` on every pi-ai call |

## Use it

1. Open **Plugins → Experimental** and enable **Custom plugin indexes** (`@deepseek-ai/dsh-experimental-plugin-market-bundle`). The **Discover** tab appears next to **Installed**.
2. In **Discover**, choose **Add index source** and enter `https://raw.githubusercontent.com/rn7s2/dsh-index/main/index.json`.
3. Pick a bundle and install. The confirmation shows the repository and the pinned commit.
