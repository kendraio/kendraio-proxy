**Kendraio Proxy**

Kendraio Proxy is a fork of **CORS Anywhere**, a NodeJS proxy which adds CORS headers to the proxied request.

The url to proxy is taken from the "target-url" header.

The proxy does not put any restrictions on the http methods or headers, except for
cookies. Requesting [user credentials](http://www.w3.org/TR/cors/#user-credentials) is disallowed.

## Documentation

### Kendraio App proxy default

Proxy settings for Kendraio App are managed from the app settings page: https://app.kendra.io/core/settings

### Allowed destinations

The proxy reads its destination rules at startup. Restart the local server
after changing either file. The following examples use reserved hostnames.

For a whole host, add a hostname to
[conf/destinationAllowlist.txt](conf/destinationAllowlist.txt). Start at
the first column. A space separates the hostname from an optional note.

```text
assets.example.org Public assets
```

For a subset of paths, map each hostname to an array of path prefixes in
[conf/pathAllowlist.json](conf/pathAllowlist.json). Use plain hostnames
without a scheme, port or path in both files.

```json
{
  "api.example.org": ["/v1/catalog/", "/v1/images/"]
}
```

The path check uses a literal prefix. With these entries,
`api.example.org/v1/catalog/42` matches and `api.example.org/v1/orders/42`
does not. A matching path entry is sufficient on its own. If the same
host appears in both files, the path restrictions still apply. Hosts
absent from both files are rejected.

### Fly.io

The proxy runs on fly.io. Settings for the fly.io installation are available in fly.toml.

When running on fly.io, the proxy is available on the standard http and https ports.

Deployment is automated. Any changes to the master branch will be automatically deployed.

### Docker config

The server setup is defined in the Dockerfile. This file will be used by fly.io to build the proxy.
The docker image is built on top of a standard node.js image, and simply installs the required packages,
copies in our code and starts the server.

### Testing

Tests are run using the following command.

```cli
  npm test
```

Most of the original CORS Anywhere tests have been removed. The tests in this repo only cover functionality specific to app.kendra.io.
