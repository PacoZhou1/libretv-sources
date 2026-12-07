# LibreTV 点播源（实测可用）

2026-12-07 用 LibreTV 2.24.3 走完整链路（搜索 → 详情 → 代理播放）实测通过的点播源，共 13 个，其中 2 个可出 1080P。

订阅地址（固定，国内可直连）：

```
https://cdn.jsdelivr.net/gh/PacoZhou1/libretv-sources@main/libretv-sources.json
```

备用（raw，可能被墙）：

```
https://raw.githubusercontent.com/PacoZhou1/libretv-sources/main/libretv-sources.json
```

用法：LibreTV → 设置 → 源管理 → 数据源订阅 → 粘贴上面的订阅地址 → 订阅。

## 说明

- 源来自社区公开的苹果CMS采集站，随时可能失效或换域名；LibreTV 会对连续失败的源自动停用。
- 更新方式：改 `libretv-sources.json` 后提交，地址不变。jsDelivr 有缓存，强制刷新用 `https://purge.jsdelivr.net/gh/PacoZhou1/libretv-sources@main/libretv-sources.json`。
- 分辨率是抽样结果（“庆余年”），不代表每个片源都是该画质。
