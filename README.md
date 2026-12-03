# LibreTV 订阅源

给 LibreTV 用的订阅链接（LibreTV-SourceList JSON 格式），在 LibreTV 的「设置 → 数据源订阅」里粘贴对应链接即可导入。

## 订阅地址

- 正常（影视+直播）：`https://cdn.jsdelivr.net/gh/vie201314/libretv-subscriptions@main/libretv-sources.json`
- 成人专区：`https://cdn.jsdelivr.net/gh/vie201314/libretv-subscriptions@main/libretv-sources-adult.json`

## 内容

- `libretv-sources.json`：38 个点播源 + 8 个直播源（源自 rss1126 的整理，已逐个验证；其中「魔都动漫」返回空列表，已剔除）。
- `libretv-sources-adult.json`：3 个成人源（星夜 / 精品 / 大地，均带 `isAdult: true`）。使用前需在 LibreTV 设置里关闭「成人内容过滤」，否则成人源不可用。

源站由第三方采集站提供，与本仓库无关；失效源会定期清理。
