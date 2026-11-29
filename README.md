Personal paper-trading status board. `data.json` is sanitized JSON with no passwords, API keys, or account numbers.
`anim.html` is the animated pipeline page. It reads `anim.json` (sanitized, no keys). Viewing it uses no LLM tokens.
The 刷新 button re-fetches the public JSON relay first (cache-busted, no-store), then local data.json, then raw.githubusercontent.com on the data branch. The box republishes the relay about every 60s when data changed. GitHub Pages HTML is static; the button does not trigger a box rebuild.
