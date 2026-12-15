# Nextcloud for OpenConnector

**Use the built-in Nextcloud provider for new installations.** [OpenConnector 1.12.0](https://github.com/oomol-lab/open-connector/tree/v1.12.0/src/providers/nextcloud) includes the `nextcloud` service. This repository preserves the earlier implementation for reference. Registering another provider with the same service ID would prevent startup.

If you previously copied this code into OpenConnector, use a clean upstream release and keep your connection settings. No separate package or custom registration is needed.

## Set up Nextcloud

Create a dedicated app password in Nextcloud under **Personal settings → Security**. After starting the host, create a `nextcloud` connection in the OpenConnector console with these fields.

| Field | Value |
| --- | --- |
| `baseUrl` | HTTPS installation URL such as `https://cloud.example.com`, without an API suffix |
| `username` | Nextcloud user ID |
| `appPassword` | Dedicated app password |

For a private network instance, review the host’s `OOMOL_CONNECT_ALLOW_PRIVATE_NETWORK` setting before opting in. The switch affects outbound access across the host. Grant the account access only to files you want to expose.

## Try it

Use `nextcloud.get_current_user` to check the connection. Call `nextcloud.list_directory` with `{}` to browse the root. The bundled provider also exposes `nextcloud.search_files`, `nextcloud.get_file_info` and `nextcloud.download_file`. See the [current action definitions](https://github.com/oomol-lab/open-connector/blob/v1.12.0/src/providers/nextcloud/actions.ts).

## License

This provider carries the [Apache 2.0 license](LICENSE.txt) and [notices](NOTICE.md) of its original source tree. OpenConnector and third-party dependencies are distributed separately under their own terms.
