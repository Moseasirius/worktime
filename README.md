# 工时记录（worktime）

微信小程序「工时记录」项目总仓库。包含两个独立子仓库：

| 子目录 | 内容 | 仓库地址 |
|--------|------|---------|
| `wk-miniapp/` | 微信小程序前端（原生开发，无框架） | `git@github.com:Moseasirius/wk-miniapp.git` |
| `wk-server/` | Go 后端 API（原生 net/http + MySQL） | `git@github.com:Moseasirius/wk-server.git` |

> 本仓库只维护本 README，不包含两个子仓库的代码内容（已通过 .gitignore 排除）。

## 功能概览

- 打卡：上班/下班自动交替，一天可多次打卡
- 统计：本周/本月/本年 工时、加班、出勤
- 月历：加班热力色、点日期看当天上下班、翻月
- 补卡：补完整时间段 / 补下班（忘打下班），支持备注
- 导出：CSV 导出全部打卡记录
- 安全：所有接口校验 openid 与 user_id 匹配

## 快速开始

1. 后端：见 `wk-server/README.md`（需要 MySQL + 微信 AppID/Secret）
2. 前端：微信开发者工具导入 `wk-miniapp/` 目录，确认 `pages/index/index.js` 里 `baseUrl` 指向后端地址
3. 部署上线：需要 HTTPS 域名（备案）+ 小程序后台配置服务器域名

## 目录约定

- 两个子目录各自是独立 Git 仓库，分别提交、分别推送
- 本目录的 Git 仓库只跟踪 README 与 .gitignore
