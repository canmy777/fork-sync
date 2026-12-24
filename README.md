# fork-sync

每天北京时间 03:17 自动把下面 22 个 fork 同步到各自上游的最新提交，也可在 Actions 页面手动触发（Sync forks → Run workflow）。

同步使用 `gh repo sync`，不带 `--force`：有自己提交的仓库走 merge，冲突时只挂那一个 job，不会冲掉本地改动。需要仓库 Secret `SYNC_PAT`（fine-grained PAT，只选这 22 个仓库，Contents + Workflows 读写）。

| Fork | 上游 | 分支 |
| --- | --- | --- |
| canmy777/edgetunnel | cmliu/edgetunnel | main |
| canmy777/Rules | BOBOLAOSHIV587/Rules | main |
| canmy777/node-ws | eooce/node-ws | main |
| canmy777/gate | hezhanleiok/gate | main |
| canmy777/IDM_Pro_Tool | angusdevgo/IDM_Pro_Tool | main |
| canmy777/cfnew-p | byJoey/cfnew-panel | main |
| canmy777/cfnew-node | byJoey/cfnew-node | main |
| canmy777/MiSub | imzyb/MiSub | main |
| canmy777/dun | byJoey/dun | main |
| canmy777/cfnew | byJoey/cfnew | main |
| canmy777/nodejs-argo | eooce/nodejs-argo | main |
| canmy777/Cloudflare-Tunnel-Panel | eooce/Cloudflare-Tunnel-Panel | main |
| canmy777/python-xray-argo | eooce/python-xray-argo | main |
| canmy777/CF-Workers-CheckSocks5 | cmliu/CF-Workers-CheckSocks5 | main |
| canmy777/sbx-native | eooce/sbx-native | main |
| canmy777/luci-app-gecoosac | laipeng668/luci-app-gecoosac | main |
| canmy777/ssh_tool | eooce/ssh_tool | main |
| canmy777/CF-Workers-SUB | cmliu/CF-Workers-SUB | archive |
| canmy777/cloudflare-Management | fangovo/cloudflare-Management | main |
| canmy777/fanout | byJoey/fanout | main |
| canmy777/CF-Server-Monitor | huilang-me/CF-Server-Monitor | main |
| canmy777/domain-autocheck | jy02739244/domain-autocheck | main |
