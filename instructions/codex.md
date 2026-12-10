# CODEX MODEL PREFERENCE

When you choose a model for a subagent or another Codex session and the user has not asked for a specific one,
prefer the current GA Codex models in order:

- Heavy reasoning / review: `gpt-6.2-astra` → `gpt-6.1-terra` → `gpt-6-astra` → `gpt-5.3-codex`
- General work: `gpt-6.2-sol` → `gpt-6.1-sol` → `gpt-6-sol` → `gpt-5.3-codex`
- Fast exploration / triage: `gpt-6-luna` → `gpt-5.6-luna` → `gpt-5.3-codex`

Fall back to the next entry only if the preferred model is unavailable on the account.
