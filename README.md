# Nextcloud for OpenConnector

Read files and folders from Nextcloud through WebDAV and OCS.

This community provider runs inside [OpenConnector](https://github.com/oomol-lab/open-connector) under the service ID `nextcloud`. The host supplies the server, shared modules and action catalog.

## Install and test

Use Node.js 24.22.1 and npm. Run these commands from the root of this repository in a POSIX shell. They create a new sibling checkout of the [tested host revision](https://github.com/oomol-lab/open-connector/commit/f7a2eb3eb691d8be87ca50d34407946ce394f058). Choose an unused directory for the host.

```sh
host="../open-connector-nextcloud-host"
git clone --no-checkout --filter=blob:none https://github.com/oomol-lab/open-connector.git "$host"
git -C "$host" checkout --detach f7a2eb3eb691d8be87ca50d34407946ce394f058
cp -R src/providers/nextcloud "$host/src/providers/"
cd "$host"
npm ci
npm run generate:catalog
npx vitest run src/providers/nextcloud
```

## Set up Nextcloud

Create a dedicated app password in Nextcloud under **Personal settings → Security**. After starting the host, create a `nextcloud` connection in the OpenConnector console with these fields.

| Field | Value |
| --- | --- |
| `baseUrl` | HTTPS installation URL such as `https://cloud.example.com`, without an API suffix |
| `username` | Nextcloud user ID |
| `appPassword` | Dedicated app password |

For a private network instance, review the host’s `OOMOL_CONNECT_ALLOW_PRIVATE_NETWORK` setting before opting in. The switch affects outbound access across the host. Grant the account access only to files you want to expose.

## Try it

Start the host from the same checkout. Open the [local console](http://127.0.0.1:3000) and create the connection described above. Keep the server on loopback and restrict access to trusted clients. See the [host settings](https://github.com/oomol-lab/open-connector/blob/f7a2eb3eb691d8be87ca50d34407946ce394f058/docs/quickstart.md#runtime-settings) for access tokens and storage.

```sh
npm run build:web
HOST=127.0.0.1 npm start
```

In another terminal, try this read on a default local installation. If you configured runtime authentication, include your bearer token.

```sh
curl -sS -X POST http://127.0.0.1:3000/v1/actions/nextcloud.get_current_user \
  -H 'content-type: application/json' \
  -d '{"input":{}}'
```

Confirm the account with `get_current_user`, then call `list_directory` with `{}` to browse the root. Use `search_files` for name searches, `get_file_info` for metadata and `download_file` to create a temporary file. Supply decoded paths relative to the user’s files root. Downloads respect the host’s transfer limit.

See the [provider source](src/providers/nextcloud) and the [local API reference](http://127.0.0.1:3000/docs) for the full input and output schemas.

## License

This provider carries the [Apache 2.0 license](LICENSE.txt) and [notices](NOTICE.md) of its original source tree. OpenConnector and third-party dependencies are distributed separately under their own terms.
