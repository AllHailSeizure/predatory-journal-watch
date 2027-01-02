# Predatory Journal Watch

Predatory Journal Watch checks new posts and comments for links and DOIs that point to journals or publishers on its watchlist. When it finds a match, it replies with a warning and a link to the source list. The original post or comment stays up. Each publisher gets one warning per thread.

The watchlist draws from [Beall's List](https://beallslist.net/) and the [Retraction Watch Hijacked Journal Checker](https://retractionwatch.com/the-retraction-watch-hijacked-journal-checker/).

Mods can limit checks to posts, edit the warning, and exempt specific publishers or domains. MDPI and Frontiers are exempt by default. There's also an option to match a DOI by publisher name when the domain doesn't match.

## Fetch Domains

The app requests [HTTP fetch permission](https://developers.reddit.com/docs/capabilities/server/http-fetch-policy#documentation-requirements) for this domain:

- `eimdgqymjwfljtapnuyl.supabase.co` — The operator's Supabase backend receives extracted link hostnames and DOIs, the community's allowlist, and the publisher-name matching option to check the watchlist using the `resolve-doi` edge function. When a project URL and service key are configured, the app also mirrors operational logs to `bot_logs`; these can include Reddit item/user IDs, domains, and DOIs. DOI resolver and watchlist-source requests are made by the backend, not directly by the Reddit app.

Built by AllHailSeizure.

[Terms of Service](https://allhailseizure.github.io/predatory-journal-watch/terms/) · [Privacy Policy](https://allhailseizure.github.io/predatory-journal-watch/privacy/)
