# 国内 IPTV 自托管列表

本机 iptv-api 定时采集、测速、过滤死源后产出的国内频道列表，定时同步到本仓库，任何网络都能直接订阅。

## 订阅地址

### 版本一：精简央视/卫视（自动测速，每 12 小时更新）

- GitHub Raw：`https://raw.githubusercontent.com/ArrowBlack123/iptv-live/main/cn.m3u`
- jsDelivr 镜像（国内更稳）：`https://cdn.jsdelivr.net/gh/ArrowBlack123/iptv-live@main/cn.m3u`
- EPG：`https://live.fanmingming.com/e.xml`

### 版本二：my-tv 全量（央视 + 卫视 + 港澳台 + 地方台，266 频道 / 497 线路，IPv4+IPv6）

- GitHub Raw：`https://raw.githubusercontent.com/ArrowBlack123/iptv-live/main/mytv.m3u`
- jsDelivr 镜像（国内更稳）：`https://cdn.jsdelivr.net/gh/ArrowBlack123/iptv-live@main/mytv.m3u`
- 纯 IPv4 版（央视 + 卫视，58 频道 / 95 线路，给没有 IPv6 的宽带）：
  - GitHub Raw：`https://raw.githubusercontent.com/ArrowBlack123/iptv-live/main/mytv-ipv4.m3u`
  - jsDelivr 镜像：`https://cdn.jsdelivr.net/gh/ArrowBlack123/iptv-live@main/mytv-ipv4.m3u`
- EPG：`https://gitee.com/mytv-android/myepg/raw/master/output/epg.gz`（my-tv 内置默认节目单，填订阅地址后一般不用单独设置）

## 说明

- 仓库只托管频道列表文本，不中转直播流；播放器拿到列表后直连各家 CDN。
- `cn.m3u` 由本机 iptv-api 每 12 小时测速更新，死源/低清自动过滤。
- `mytv.m3u` / `mytv-ipv4.m3u` 为精选多线路列表（同频道保留多条备用线路），随 `cn.m3u` 同步发布。
- 若 jsDelivr 被缓存旧版本，可把 `@main` 改为具体提交号或改用 GitHub Raw。