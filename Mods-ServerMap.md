# ServerMap mod

Serve a pre-rendered or the current server map to clients

## Configuration

[[Configuration sample|https://github.com/ago1024/WurmServerModLauncher/blob/master/modules/mods/servermap/src/dist/servermap.config]]

# Add the serverpack with the map. Changing this to false will effectively deactivate the mod
* addServerMapPack: Add the serverpack with the map (default true)

  Changing this to false will effectively deactivate the mod

* renderServerMap: Render the map from server live data at server startup (default true)
  * true: The map is rendered from server data
  * false: The map is read from pre-rendered images SERVERNAME/MAPNAME.png, SERVERNAME/render.png or mapdump.png

* renderer: Select map renderer (default isometric)
  * shaded: renderer based on the internal flat map dump renderer
  * isometric: renderer based on the classic isometric map dump renderer