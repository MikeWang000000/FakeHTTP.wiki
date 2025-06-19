# FakeHTTP

一个能将所有 TCP 连接混淆为 HTTP 协议的工具。使用 Netfilter Queue (NFQUEUE) 实现。

> 注：该项目目前正处于初步开发阶段。交流群组：https://t.me/hellonatter 。帖文：https://v2ex.com/t/1135702


## 使用方法

进入 [Releases](https://github.com/MikeWang000000/FakeHTTP/releases) 页面，下载对应 CPU 架构的压缩包。解压后即可直接执行 `fakehttp` 文件。

```bash
fakehttp -h www.example.com -i eth0
```

上述命令中 `www.example.com` 为混淆域名，`eth0` 为需要绑定的网络接口。

如果您不是 root 用户，**请使用 `sudo` 执行**。

> 注：不能同时运行多个 `fakehttp`。目前仅支持绑定单个网络接口。

后台运行：

```bash
fakehttp -h www.example.com -i eth0 -d
```

后台运行并记录日志：

```bash
fakehttp -h www.example.com -i eth0 -d -w /tmp/fakehttp.log
```
> 注：OpenWRT 路由器等存储空间有限设备，小心日志写满存储空间。您也可以使用 `-s` 选项不记录 IP 地址信息。

## 适用平台

**详见：**[各系统支持情况](https://github.com/MikeWang000000/FakeHTTP/wiki/%E5%90%84%E7%B3%BB%E7%BB%9F%E6%94%AF%E6%8C%81%E6%83%85%E5%86%B5)

**内核：** Linux >= 3.8

**依赖：** nft >= 0.9.6 或者 iptables >= 1.4.20。OpenWRT 依赖见下文。

### 嵌入式平台

例如 OpenWRT，嵌入式平台 Linux 的内核大多是精简过的。需要使用以下命令安装相关内核模块与 iptables 扩展。

最新 OpenWRT（使用 nft）：
```sh
opkg install nftables kmod-nft-queue
```

上古 OpenWRT (使用 iptables)：
```sh
opkg install iptables iptables-mod-conntrack-extra iptables-mod-nfqueue
```

如果在安装依赖时，出现以下报错：
```
Collected errors:
 * pkg_hash_check_unresolved: cannot find dependency kernel (= ...) for kmod-module
 * pkg_hash_fetch_best_installation_candidate: Packages for kmod-module found, but incompatible with the architectures configured
 * satisfy_dependencies_for: Cannot satisfy the following dependencies for pkg:
 * 	kernel (= ...)
 * opkg_install_cmd: Cannot install package pkg.
```

原因可能是：
- 您正在使用官方原生正式版本 OpenWRT，但 opkg 源配置错误。（您需要更新 opkg 源）
- 您正在使用定制化的固件，并且固件中缺少相关内核模块。（您需要重新编译并刷入新的固件）

OpenWRT 通常选择的网络接口是 `pppoe-wan`。

### WSL

可以在最新版的 WSL2 内核上使用 FakeHTTP。如果出现缺少内核模块的提示，您的 WSL 内核可能不是最新，请执行以下命令更新 WSL2。

```batch
wsl --update
```

## 命令说明
```
用法：fakehttp [选项]

选项说明：
  -4                 使用 IPv4
  -6                 使用 IPv6
  -d                 以守护进程方式运行
  -f                 跳过防火墙规则
  -h <主机名>        用于混淆的主机名（必需） 
  -i <网络接口>      网络接口名称（必需） 
  -k                 结束正在运行的进程
  -m <标记>          用于绕过队列的 fwmark
  -n <编号>          指定 netfilter 队列号
  -r <重复次数>      将生成的数据包重复 <重复次数> 次 
  -s                 启用静默模式
  -t <ttl>           指定生成数据包的 TTL
  -w <文件>          将日志写入 <文件>，而不是标准错误输出
  -x <掩码>          设置 fwmark 的掩码
  -z                 使用 iptables 命令，而不是 nft
```


## 开源许可证
GNU General Public License v3.0