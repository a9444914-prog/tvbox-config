# tvbox-config

TVBox / 影视仓 点播配置订阅（每日自动更新，无电视直播源）。

## 订阅地址（推荐，GitHub 加速）

- 全能聚合（624 站，点播）  
  https://gh-proxy.com/https://raw.githubusercontent.com/a9444914-prog/tvbox-config/main/config.json
- 多仓订阅（8 个仓可切换）  
  https://gh-proxy.com/https://raw.githubusercontent.com/a9444914-prog/tvbox-config/main/duocang.json

加速备用域名：把链接里的 `gh-proxy.com` 换成 `gh-proxy.org` 即可。

## 直连（能访问 GitHub 时可用）

- https://raw.githubusercontent.com/a9444914-prog/tvbox-config/main/config.json
- https://raw.githubusercontent.com/a9444914-prog/tvbox-config/main/duocang.json

## 更新机制

`.github/workflows/update-config.yml` 每日 UTC 22:10（北京时间 06:10）自动拉取上游最新聚合配置，清空 `lives`（电视直播源）后写入 `config.json`；也可在 Actions 页手动触发。

## 说明

配置内容为第三方公开聚合，仅供个人学习测试，不托管任何视频文件。
