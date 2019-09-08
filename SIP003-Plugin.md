# Support SIP003 Plugin
Up from version 1.8.0.

## Embed plugins

- [simple-obfs](https://github.com/shadowsocks/simple-obfs)
- [kcptun](https://github.com/shadowsocks/kcptun)
- [v2ray-plugin](https://github.com/shadowsocks/v2ray-plugin) (up from v1.9.0)

The `Plugin` field should be given `simple-obfs`, `kcptun` or `v2ray-plugin`.

Please reference the home page of the plugins for how to configure `Plugin Opts`.

## How to add custom plugins

Copy or link your plugin executable file to the directory: "~/Library/Application Support/ShadowsocksX-NG/plugins".
The `Plugin` field should be the filename in plugins directory.

Ref: [SIP003](https://github.com/shadowsocks/shadowsocks-org/issues/28)
