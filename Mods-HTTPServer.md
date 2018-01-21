# HTTP Server

Provide a HTTP Server to server files to clients

## Configuration

[[Configuration sample|https://github.com/ago1024/WurmServerModLauncher/blob/master/modules/mods/httpserver/src/dist/httpserver.config]]

* serverPort: Set a fixed port. If no port is selected a random free port will be used (default unset)
* publicServerAddress: Announce a different server name or IP address to client (default unset)

  By default the setting "External Server IP Address" will be used for pack URLs.
  This setting may be required when doing port forwarding in the router

* publicServerPort: Announce a different server port to the client (default unset)

  By default the serverPort or the automaticly choosen port will be used.
  This setting may be required when doing port forwarding in the router

* internalServerAddress: Bind the HTTP server to a specific interface (default unset)
  
  Can be 0.0.0.0 to bind to all interfaces. Default is external ip in server settings.

* maxThreads: Maximum number of threads to serve downloads in parallel (default 50)

Also see [[custom maps]] for troubleshooting advice