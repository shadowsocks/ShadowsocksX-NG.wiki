# Support SIP003 Plugin
Up from version 1.8.0.

## Embed plugins

- [simple-obfs](https://github.com/shadowsocks/simple-obfs)
- [kcptun](https://github.com/shadowsocks/kcptun)

The `Plugin` field should be given `simple-obfs` or `kcptun`.

Please reference the home page of the plugins for how to configure `Plugin Opts`.

## How to add custom plugins

Copy or link your plugin executable file to the directory: "~/Library/Application Support/ShadowsocksX-NG/plugins".
The `Plugin` field should be the filename in plugins directory.

Ref: [SIP003](https://github.com/shadowsocks/shadowsocks-org/issues/28)
