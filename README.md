# clash-rules
自定义 Clash / OpenClash 分流规则库

## 规则集列表 (.list)
- **Direct-Custom.list**: 微信图片域名优先直连、自建服务器及内网直连服务 (199222.xyz 等)
- **Futu.list**: 富途 / Moomoo 交易与行情强制代理 (含相关域名与腾讯云 IP-CIDR)
- **MediaScrape.list**: 基础及特殊影视刮削代理 (TMDB, TVDB, IMDb, DMM, AVBase 等)
- **Community.list**: 常用社区代理 (Hostloc, NodeSeek)
- **ClashRoyale.list**: 皇室战争专属域名；订阅转换单独分组，有 DMIT Reality 时优先使用，可手动切直连。不改道全部 Supercell 域名或裸端口 9338/9339。
- **WifiCall-UK.list**: 英国三大运营商 WiFi Calling 分流代理 (EE, Vodafone, O2, 3UK)
- **PT-Direct.list**: BT/PT 下载防泄漏全量直连规则 (常用端口、Tracker 关键词、100+ PT 站点后缀、详细 Tracker 域名、CIDR)

## 配置文件
- **openclash_custom_rules.yaml**: 可直接贴入 OpenClash 自定义规则的完整合并规则文件
- **ACL4SSR_Custom_Full_Futu.ini**: 订阅转换使用的 ACL4SSR 扩展规则配置

皇室战争：OpenClash YAML 新增两条域名规则，直接引用 `🇺🇸 美国 DMIT | Reality`，仅适用于含该同名节点的配置。已有同域名规则时应替换旧规则，并确认规则顺序。仅更新 GitHub 不会修改关闭订阅转换的 OpenClash 当前运行配置。

微信图片修复：`Direct-Custom.list` 内的两条 `wxsnsdy*.wxs.qq.com` 精确域名规则必须排在 ACL4SSR `BanAD` / `BanProgramAD` 之前；本仓库的订阅转换配置已调整顺序。只更新 GitHub 列表、不重新生成并加载 OpenClash 配置，不会改变当前运行规则。路由器上的本地优先规则保留作为即时兜底。
