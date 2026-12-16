# 国内 IPTV 自托管列表

本机 iptv-api 定时采集、测速、过滤死源后产出的国内央视/卫视频道列表，定时同步到本仓库。

## 订阅地址（仓库建好后替换 `<user>/<repo>`）

- GitHub Raw：`https://raw.githubusercontent.com/<user>/<repo>/main/cn.m3u`
- jsDelivr 镜像（国内更稳）：`https://cdn.jsdelivr.net/gh/<user>/<repo>@main/cn.m3u`

## 节目单 EPG

`https://live.fanmingming.com/e.xml`

## 说明

- 仓库只托管频道列表文本，不中转直播流；播放器拿到列表后直连各家 CDN。
- 源列表由本机 iptv-api 每 12 小时测速更新，死源/低清自动过滤。
