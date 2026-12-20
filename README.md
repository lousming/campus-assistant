# 小轻助手 · Campus Assistant

面向高校辅导员、院系管理员和学生的校园事务管理系统。管理端负责发布任务、维护学生资料和查看统计，微信小程序供学生办理事务，也为辅导员提供移动工作台。

## 主要功能

| 场景 | 功能 |
| --- | --- |
| 通知 | 模板、草稿、图文附件、阅读追踪与未读提醒 |
| 考勤 | 上课签到、请假、位置上报、电子围栏、学情分析 |
| 学生服务 | 学生呼声、宿舍检查与整改、荣誉奖励、就业追踪 |
| 基础数据 | 学生、班级、群组、宿舍、部门、管理员及角色权限 |
| 移动端 | 微信绑定、扫码登录、订阅消息、AI 辅导员 |

## 目录与技术栈

- `campus-assistant-admin` 使用 Vue 3、TypeScript、Vite 和 Element Plus。
- `campus-assistant-miniprogram` 使用微信原生小程序、TypeScript 和 TDesign。
- `campus-assistant-gateway` 是 Spring Boot 应用入口，数据库脚本在 `src/main/resources/db/mysql`。
- `common`、`auth`、`system`、`notice`、`sign`、`feedback` 和 `file` 是 Maven 子模块，目录统一带有 `campus-assistant-` 前缀。
- `compose.yml` 和 `scripts/` 用于部署、检查与备份。

## 首次部署

准备 Linux 服务器、Docker Compose v2、Bash、OpenSSL、curl、可用域名和微信小程序凭据。详细步骤见[腾讯云与宝塔部署指南](生产部署零基础指南.md)。

在项目根目录执行以下命令，按提示输入域名和微信配置。

```bash
chmod +x scripts/*.sh
./scripts/prepare-production.sh
./scripts/deploy-production.sh
./scripts/check-production.sh
```

Compose 启动 MySQL、Redis、后端和管理端。将 HTTPS 反向代理指向服务器的 `127.0.0.1:5173`。首次创建空数据库时会导入表结构、角色权限和基础分类。管理员表为空时，后端按初始化配置创建 `admin`。

在服务器私有文件 `.env` 中查看 `BOOTSTRAP_ADMIN_PASSWORD`。首次登录修改密码后，将 `BOOTSTRAP_ADMIN_ENABLED` 改为 `false`，清空 `BOOTSTRAP_ADMIN_PASSWORD`，执行 `docker compose up -d backend`。已有账号不会自动重置。

## 微信小程序

1. 在 `campus-assistant-miniprogram/project.config.json` 填写自己的 AppID，与后端保持一致。
2. 修改 `miniprogram/config/env.ts` 的 baseUrl，使用自己的 HTTPS 域名并保留 `/api`，在微信后台配置合法域名。
3. 在小程序目录使用 Node.js 22 执行 `npm ci` 和 `npm run build`，再用微信开发者工具导入该目录。见[小程序说明](campus-assistant-miniprogram/README.md)。

## 开发与维护

后端使用 JDK 17 和 Maven 3.9。在根目录执行 `mvn -pl campus-assistant-gateway -am package`。管理端在其目录执行 `pnpm install --frozen-lockfile` 和 `pnpm build`。高德地图、腾讯云 COS、订阅消息和 AI 服务需自行配置。

请勿提交真实学生资料、密钥、数据库备份、上传文件或本地配置。上线前核对数据访问范围、定位授权与附件访问权限。仓库中的校徽、品牌图片和第三方组件沿用各自权利归属，使用前请确认授权。
