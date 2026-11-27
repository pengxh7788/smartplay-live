# smartplay-live

SmartPlay / Media3 用的直播源清单，频道全部逐个 HTTP 测活（200 + 有效 #EXTM3U）。

- `smartplay-live.m3u` —— 播放列表（央视 / 卫视 / 地方，带 group-title）
- `channels.json` —— 结构化数据（name / url / group / 实测延迟 ms）

## 用法
在 App「设置 → 启用 IPTV 源 → m3u 播放列表地址」填入：

```
https://cdn.jsdelivr.net/gh/pengxh7788/smartplay-live@main/smartplay-live.m3u
```
（国内访问更快；备用：`https://raw.githubusercontent.com/pengxh7788/smartplay-live/main/smartplay-live.m3u`）

公开转播源寿命有限，失效时重新测活后覆盖本文件即可，地址不变。
