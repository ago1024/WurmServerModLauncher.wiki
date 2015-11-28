# ServerPacks

The mod serves additional graphics packs for mods to clients

The mod scans the mod configuraions for an entry "serverPacks" and generates download links for those packs and will send the download links to all connecting clients.

The mod opens an HTTP server to handle the download requests.

## Configuration options

* serverPort: Set a fixed port. By default a random free port will be used. Set this to a fixed free port to allow creating firewall rules
* publicServerAddress: Set the announced server name or address for download links. The HTTP server will use the external server IP address for download links by default. The external address may not be reachable from clients if the server runs behind a firewall or port forwarding is used.
* publicServerPort: Set the announced server port for download links. The port selected in serverPort may not be reachable when the server runs behind a firewall or when using port forwarding.

## Advanced usage

To reduce server load an external proxy can be used to server the pack download.
* Set publicServerAddress and publicServerPort to point to the proxy
* Setup the proxy to forward "/packs/*" links to the game servers external address and serverport
* The file names are SHA-1 hashes of the file contents. The proxy can be configured to never validate the file again

Any announced download links will point to the proxy and will be served by the proxy. Only the first download will be redirected from the proxy to the server. All following download can be served by the proxy alone.


