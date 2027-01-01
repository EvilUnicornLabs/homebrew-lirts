# homebrew-lirts

Homebrew tap for [lirts](https://github.com/EvilUnicornLabs/lirts), a btop-style terminal
dashboard for ports, processes, Docker containers and the services behind them.

```bash
brew tap evilunicornlabs/lirts
brew install lirts
```

The formula installs lirts with the `mcp` extra, so `lirts mcp` (the MCP server for coding
agents) works out of the box. A person updates it from
[packaging/homebrew/lirts.rb](https://github.com/EvilUnicornLabs/lirts/blob/master/packaging/homebrew/lirts.rb)
after a lirts release.

Licensed under the Apache License 2.0, like lirts.

## Who uses it and where

| | |
|---|---|
| Who uses it | People who install lirts with Homebrew |
| When | When they install or update it |
| Where it runs | On their own computer |

**What a push, a merge and a tag start:** there are no workflows here, but **a push to the default branch is what Homebrew gives people the next time they update**. To go back, revert the commit.

**Run and test it yourself:** `brew tap evilunicornlabs/lirts`, `brew install --build-from-source evilunicornlabs/lirts/lirts`, then `brew test evilunicornlabs/lirts/lirts`.

**Looked after by:** Evil Unicorn.

