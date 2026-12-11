# el-bibi-auth

A static page for TikTok's Login Kit redirect URI (TikTok doesn't accept localhost). Pages: index.html (about), terms.html, privacy.html, tiktok-callback.html (Login Kit redirect URI).

After Pops approves
EL-BIBI on TikTok, TikTok sends the browser here with `?code=...&state=...`. The page only shows that
address with a Copy button; Pops pastes it on EL-BIBI's TikTok page, which swaps the code for tokens.

No external scripts, no analytics, no network requests (strict Content-Security-Policy, `no-referrer`).
The code is single-use, short-lived, and useless without EL-BIBI's client secret.
