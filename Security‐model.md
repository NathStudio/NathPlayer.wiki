# Security model

Plugins are never trusted. The app enforces every rule in Dart, outside the plugin sandbox.

**Enforced**
- Deny-by-default permissions and an explicit consent screen
- HTTPS-only network allow-list, no private/local addresses, pinned connections, redirects re-checked
- Request, response and storage limits; timeouts and quarantine
- SHA-256 integrity pin checked before every start
- All plugin output validated and sanitized

**Honest limits**
- A bug in the JavaScript engine (QuickJS) could in theory allow an escape.
- A looping plugin is stopped but its worker thread may stay busy until the app closes.
- The native audio player cannot pin DNS; the audio host is checked just before playback.
- A plugin sees your search terms and can send them to the sites it declared.

Only install plugins from people you trust. Details: [PLUGIN_API.md, section 7](https://github.com/NathStudio/NathPlayer/blob/main/docs/PLUGIN_API.md#7-security-model). Back to [Home](Home).