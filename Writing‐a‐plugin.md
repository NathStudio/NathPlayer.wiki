# Writing a plugin

A `.mplugin` is a ZIP with `manifest.json` and one JavaScript file.

```js
host.register({
  async search(query) {
    const r = await host.http.get('https://api.example.com/search?q=' + encodeURIComponent(query));
    return JSON.parse(r.body).items.map(i => ({ id: i.id, title: i.title, artist: i.artist }));
  },
  async getStream(id, quality) {
    return { url: 'https://cdn.example.com/' + id + '.mp3', mimeType: 'audio/mpeg' };
  }
});
```

Steps:
1. Write `manifest.json` (declare every host in `permissions.network`).
2. Pack: `python tool/pack_plugin.py my-plugin out/my-plugin.mplugin`
3. Validate: `dart run tool/validate_plugin.dart out/my-plugin.mplugin`
4. Import it in the app.

Full reference: [PLUGIN_API.md](https://github.com/NathStudio/NathPlayer/blob/main/docs/PLUGIN_API.md). Back to [Home](Home).