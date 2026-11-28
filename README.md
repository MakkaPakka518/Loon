# Loon 插件

每个插件存放在仓库根目录下的同名子目录。

## [LocalDevVPN 本机回环](./LocalDevVPN/)

让访问 `10.7.0.1` 的应用连回本机。适用于 iOS、iPadOS 上的 Loon 3.5.3（Build 1007）及以上版本。

[一键导入 Loon](https://www.nsloon.com/openloon/import?plugin=https%3A%2F%2Fraw.githubusercontent.com%2FMakkaPakka518%2FLoon%2Fmain%2FLocalDevVPN%2FLocalDev-Loopback.plugin) · [插件直链](https://raw.githubusercontent.com/MakkaPakka518/Loon/main/LocalDevVPN/LocalDev-Loopback.plugin)

启用插件，断开 LocalDevVPN 并重新连接 Loon，即可在原应用中使用本机回环。插件启用期间，Loon 隧道的 IPv6 地址会关闭。
