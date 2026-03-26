
## 核心代理模式：系统代理与虚拟网卡

Clash Verge 接管系统网络流量主要通过两种模式，二者在原理和能力上有本质区别。

### 系统代理 (System Proxy)

- 工作原理: 在操作系统的网络设置中将自身注册为 HTTP/HTTPS 代理。
- 优点: 配置简单，能满足大部分网页浏览需求。
- 缺点: 依赖应用程序遵守系统代理设置，因此无法代理某些游戏、命令行工具等应用，且通常只处理 TCP 流量。
- 如何查看:
    - *macOS*: `系统设置` -> `网络` -> `Wi-Fi(详情)` -> `代理`。
    - *Windows*: `设置` -> `网络和 Internet` -> `代理`。

### 虚拟网卡 (TUN Mode)

- 工作原理: 在操作系统层面创建一个虚拟网络适配器 (TUN)，并修改系统路由表，强制将设备上几乎所有的网络流量 (包括 TCP 和 UDP) 都导向这个虚拟网卡，从而被 Clash 核心接管。
- 优点: 实现真正的全局代理，支持所有应用和协议，控制力极强。
- 缺点: 需要更高的系统权限来创建虚拟网卡。
- `dns-hijack`: 这是 TUN 模式下的关键配置。它会强制拦截所有发往标准 DNS 端口 (53) 的查询请求，将其交由 Clash 内部的 DNS 引擎处理，从而有效防止 DNS 泄露。

>[!faq] 什么是 dns-hijack (DNS 劫持)？  
>这是 TUN 模式下的一个关键功能。它会强制拦截所有发往标准 DNS 服务器的查询请求，把它们抢过来，交给 Clash 自己的 DNS 引擎处理。这样做是为了**防止 DNS 泄露**，确保流量的走向完全由 Clash掌控。

## 实战案例

### 解决内网网站无法访问

- 问题现象: 开启 Clash 后，无法访问 `superboss.cc` 等仅在公司内部可解析的域名。
- 原因分析: DNS 解析失败。客户端的 DNS 请求被转发至公共 DNS 服务器（如 `8.8.8.8`），这些服务器无法识别内部域名，因此无法返回正确的内网 IP 地址。
- 解决方案: 使用 `nameserver-policy`，建立 DNS 查询的强制策略。这是 Clash DNS 系统中拥有最高优先级的指令。
在 `dns` 模块下，添加 `nameserver-policy` 规则，**因为这个DNS覆写是最高优先级的，只要开启其他的都不生效**
```yaml
nameserver-policy:
	+.superboss.cc:
		- '192.168.52.48'
		- '121.43.97.191'
```

### 实现特定公网站点直连

 定义规则: 在 `rules` 列表的顶部，明确指定 `linux.do` 的最终动作为直连。`DOMAIN,linux.do,DIRECT`，也可以通过脚本去新增该条。

## 配置修改的最终方法论

>[!danger] 核心排错思想
>无论通过何种方式（订阅、覆写、脚本、UI 设置）修改配置，所有操作的最终结果都会反映在 Clash Verge 的“当前配置”或“生效配置”预览中。此处展示的内容，才是最终交给 Clash 核心执行的唯一指令。排错时，必须以此处的内容为事实依据，而非依赖对某一功能行为的猜想。

### 全局拓展覆写配置 (Merge)

- 功能勘误: 在部分客户端版本的实践中，此功能的行为是 “整体替换” 而非预期的“追加合并”。
- 结论: 此功能无法被安全地用于“添加”规则或 DNS 配置。任何在覆写中使用 `rules:` 或 `dns:` 字段的尝试，都可能导致原始配置中对应的整个模块被完全覆盖。因此，不推荐使用此功能进行复杂的增量修改。

### 手动整合与本地文件

- 方法论: 此方法旨在规避所有客户端自动化功能的未知行为和潜在 Bug，通过直接编辑配置文件，确保指令的绝对准确性。
- 操作: 从订阅右键编辑文件或编辑规则进行处理

## 功能模块深度解析

### DNS 系统全方位解析

>[!note] 
>DNS 模块是 Clash 的大脑，它负责“寻路”，而规则系统负责“决策”。如果 DNS 解析返回了错误的地址，后续的规则匹配也将失去意义。**DNS覆写是最高优先级的DNS配置，任何配置都会被该DNS覆写的配置所覆盖。**

#### 核心模式与基础
- `enable: true`
  - DNS 功能的总开关。
- `listen: ':53'`
  - Clash 内置 DNS 服务器监听的地址和端口。
- `enhanced-mode: fake-ip`
  - 定义: DNS 增强模式，是 TUN 模式的基石。
  - 目的: 解决在网络层（TUN 模式）无法直接看到应用层请求域名的问题。
  - 工作流程: 当收到 DNS 请求时，Clash 并不立即向上游 DNS 服务器查询，而是直接从 `fake-ip-range` (`198.18.0.1/16`) 地址池中返回一个“假 IP”给应用程序。当应用程序携带此假 IP 发起网络连接时，Clash 核心能够通过内部的 IP-域名映射表，准确反查出该连接对应的原始域名，从而应用精确的域名规则。
- `ipv6: true`
  - 是否允许 Clash 进行 IPv6 (AAAA 记录) 的查询和处理。

#### DNS 服务器组

Clash 将 DNS 服务器分为不同组别，以应对不同场景。
- `default-nameserver`
  - 定位: 默认 DNS 服务器组。
  - 用途: 主要用于解析直连流量（特别是国内域名）。建议设置为快速、无污染的国内公共 DNS (如 `223.5.5.5`)，以优化国内网站的访问速度和 CDN 效果。`system` 是一个特殊值，代表使用操作系统自身配置的 DNS。
- `fallback`
  - 定位: 回退 DNS 服务器组。
  - 用途: 主要用于解析需要代理的流量（特别是国外域名）。通常设置为可靠的境外公共 DNS (如 `8.8.8.8`, `1.1.1.1`)。
- `nameserver`
  - 定位: 常规 DNS 服务器组。
  - 用途: 在现代配置中，此项更多作为后备选项。当 `fallback-filter` 逻辑不适用或 `respect-rules` 无法判断时，它会作为最后的选择。可以看作是 `default-nameserver` 和 `fallback` 都未处理的流量的归宿。

#### 智能分流与策略控制

这部分是 DNS 模块最核心的逻辑，决定了“什么域名该去问哪个服务器组”。
- `fallback-filter`
  - 定义: 一个过滤器，用于决定哪些域名应当使用 `fallback` 组的 DNS。
  - 工作机制:
    - `geoip: true` 与 `geoip-code: 'CN'`: 当一个域名的解析结果（IP 地址）的地理位置不属于中国时，该域名满足过滤条件，其后续的 DNS 查询将被强制交由 `fallback` 组处理。
    - `domain`: 一个例外列表。即使一个域名满足了 `geoip` 条件，但如果其后缀出现在此列表中，`fallback-filter` 也会忽略它。
- `fake-ip-filter`
  - 定义: Fake-IP 过滤器，用于指定哪些域名不使用 Fake-IP 机制。
  - 目的: 某些域名需要被 `nameserver-policy` 或 `fallback-filter` 基于其真实解析结果进行精确处理。而 Fake-IP 的默认行为是“直接返回假 IP”，这会绕过需要真实 IP 的后续策略判断。
  - 工作机制: 将域名加入此列表，会强制 Clash 在处理该域名的 DNS 请求时，先进行一次真实的 DNS 查询，然后再返回假 IP。这次真实查询的结果，就是为了给 `nameserver-policy` 和 `fallback-filter` 等后续模块提供判断依据。
- `nameserver-policy`
  - 定义: 拥有最高优先级的 DNS 策略表。
  - 目的: 实现对特定域名的强制解析策略，无视所有其他分流逻辑。
  - 工作机制: 建立一个 `(域名 -> 指定DNS服务器)` 的强制映射。只要域名匹配此列表，就必须使用这里指定的 DNS 服务器去解析。这是解决内网穿透、DNS 解锁等疑难杂症的最终手段。
- `respect-rules: true`
  - 定义: 一个协调开关，用于联动规则系统。
  - 工作机制: 设为 `true` 后，DNS 模块在决定使用 `default-nameserver` 还是 `fallback` 时，会预先检查该域名在 `rules` 列表中匹配的策略。如果规则为 `DIRECT`，则倾向于使用 `default-nameserver`；如果规则指向代理，则倾向于使用 `fallback`。

### 规则 (Rules) 系统

- 匹配引擎: 自上而下，匹配即停。规则的顺序至关重要。
- ex: `RULE-SET,Bilibili-Site,Bilibili`、`DOMAIN,ntp.aliyun.com,DIRECT`。
- 规则类型:
  - `DOMAIN-SUFFIX`: 匹配域名后缀 (e.g., `google.com`)。
  - `DOMAIN`: 精确匹配域名 (e.g., `www.google.com`)。
  - `DOMAIN-KEYWORD`: 匹配域名中的关键字 (e.g., `google`)。
  - `IP-CIDR`: 匹配 IP 地址段 (e.g., `192.168.1.0/24`)。
  - `GEOIP`: 匹配 IP 的地理位置 (e.g., `CN`)。
  - `MATCH`: 匹配所有剩余流量，必须放在规则列表的最后作为默认策略。
  - `RULE-SET`: 用于判断一系列的网址走相应的规则，如`RULE-SET,Bilibili-Site,Bilibili`中`Bilibili-Site`就是一个网址的合集，
	  ```yml
	  rule-providers:
		  Bilibili-Site:
			  type: http # 说明这个规则集文件需要通过网络下载下来
			  behavior: domain # 规则集的行为模式,代表里面内容是域名
			  format: mrs # 规则文件的格式，二进制，更小
			  url: https://cdn.jsdmirror.com/gh/HosheaPDNX/rule-set@V2.0.0/mihomo/Bilibili/Bilibili-Site.mrs # 规则集文件的下载地址
			  path: ./ruleset/Bilibili-Site.mrs # 下载下来的规则集文件保存在本地的路径
			  proxy: DIRECT # 意思是下载这个文件的时候应该通过直连的方式而不是代理
			  interval: 86400 # 自动更新规则集文件的时长 24小时
```
- 策略类型:
  - `DIRECT`: 直连。
  - `REJECT`: 拒绝连接，常用于广告屏蔽。
  - [代理组](Clash-Verge.md#代理组%20(Proxy%20Groups))`名称`: 将流量交给指定的代理组处理。
- `no-resolve` 参数:
  - 用于 `IP-CIDR` 类型的规则后，指示 Clash 在匹配此规则时，如果遇到的是域名，不执行 DNS 解析来获取 IP。这可以避免不必要的 DNS 查询，提升匹配效率。

可以采用全局扩展脚本的方式对配置进行修改，如
```js
function main(config, profileName) {

// 打印当前正在处理的配置文件名，方便调试

// console.log(`[Global Script] Processing profile: ${profileName}`);


// --- 规则修改模块 ---

// 确保 config.rules 是一个数组

if (Array.isArray(config.rules)) {

// 使用 unshift 将新规则添加到规则列表的最前面

config.rules.unshift('DOMAIN-KEYWORD,raycloud,DIRECT');

config.rules.unshift('DOMAIN-KEYWORD,superboss,DIRECT');

} else {

// 如果原始配置没有 rules 字段，可以考虑创建一个

config.rules = ['DOMAIN-KEYWORD,superboss,DIRECT'];

config.rules = ['DOMAIN-KEYWORD,raycloud,DIRECT'];

}

// 必须返回修改后的 config 对象

return config;

}
```

### 代理组 (Proxy Groups)

- 作用: 组织和管理代理节点，实现负载均衡、故障转移等高级策略。**指定网站或者规则走特定的代理组，比如可以实现谷歌的网站走香港代理，edge的网站走直连。而不需要手动修改规则了。**
- 常见类型:
  - `select`: 在 UI 中手动选择要使用的节点。
  - `url-test`: 自动测试组成员的延迟，并选择延迟最低的节点。
  - `fallback`: 故障转移。按顺序使用节点，当首选节点不可用时，自动切换到下一个。
  - `load-balance`: 负载均衡。将流量分散到多个健康的节点上。
- 嵌套: 代理组的成员可以是单个节点，也可以是另一个代理组。

### 软件内代理设置

- 监听端口: Clash 会在本地（`127.0.0.1`）开启 HTTP 和 SOCKS5 代理端口（默认如 `7890`, `7891`）。
- 手动配置: 你可以在其他不支持或不遵循系统代理的软件（如 Telegram, Terminal, IDE）中，手动将其代理服务器设置为 `127.0.0.1` 和对应的端口。
- 协议推荐: 优先推荐使用 SOCKS5 端口，因为它功能更全面，支持 UDP 流量的代理。

## 日常使用与排错

### 判断流量走向

>[!faq] 如何判断一个访问走的是代理还是直连？
>最权威的工具是 Clash Verge 的 “连接 (Connections)” 面板。通过查看每一条连接的 `Host` (目标地址)、`Rule` (命中的规则) 和 `Chain/Endpoint` (经过的节点或策略)，可以精确了解其最终去向。

### 查看日志排错

- 日志面板: “日志 (Logs)” 面板会记录 Clash 核心运行时的关键信息和错误报告。
- 调整级别: 在“设置”中可以将日志级别调整为 `info` 或 `debug`，以便在排错时获取更详细的线索。

### 其他实用功能

- 节点测试: 可对所有节点进行网络延迟测试，或进行流媒体解锁测试（如 Netflix, Disney+）。
- 配置热重载: 大部分配置修改后，Clash Verge 会自动重启核心以应用新配置。
- 缓存清理: 当遇到无法解释的疑难杂症时，可以尝试：
    1.  重启 Clash 核心。
    2.  清空操作系统的 DNS 缓存。
    3.  使用浏览器的无痕模式或隐私窗口进行测试，以排除浏览器缓存干扰。