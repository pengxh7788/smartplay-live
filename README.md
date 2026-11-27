# smartplay-live

SmartPlay / Media3 用的直播源清单，频道全部逐个 HTTP 测活（200 + 有效 #EXTM3U）。

- `smartplay-live.m3u` —— 播放列表（央视 / 卫视 / 地方，带 group-title）
- `channels.json` —— 结构化数据（name / url / group / 实测延迟 ms）

## 用法（App 设置 → 启用 IPTV 源 → m3u 播放列表地址）

国内网络下 raw.githubusercontent.com 与 cdn.jsdelivr.net 常被重置，实测可用的是 gh-proxy：

```
https://gh-proxy.com/https://raw.githubusercontent.com/pengxh7788/smartplay-live/main/smartplay-live.m3u
```

备用（网络允许时）：

```
https://raw.githubusercontent.com/pengxh7788/smartplay-live/main/smartplay-live.m3u
https://cdn.jsdelivr.net/gh/pengxh7788/smartplay-live@main/smartplay-live.m3u
```

## 更新

公开转播源寿命有限。重新测活后覆盖 `smartplay-live.m3u` 即可，地址不变
（raw 有约 5 分钟缓存，gh-proxy 视缓存策略可能更久）。
