# 更新日志

本文件记录 `astrbot_plugin_emby` 的所有主要版本变更。

格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [未发布]

### 新增

- AI 工具 `browse_emby_media` 支持按片名搜索、从媒体库逐层浏览到单集、按季号或集号定位和翻页。
- AI 工具 `refresh_emby_media` 支持刷新电影、剧、季或单集，可选择递归处理整剧或整季，默认补缺。
- WebUI 新增 `refresh_admin_only`，默认仅允许已绑定 Emby 的 AstrBot 管理员提交刷新。

## [v1.4.1] - 2026-11-02

### 修复

- 修复插件在 AstrBot v4.29.4 下加载失败的问题：`astrbot.api.all` 的通配符导入会带入
  `astrbot.core.message.components` 中的 pydantic v1 `Field`，覆盖插件从 `pydantic`
  导入的 v2 `Field`，导致 LLM 工具类的 `parameters` 变成 pydantic v1 的 `FieldInfo`
  对象，在 AstrBot 4.29.x 的 jsonschema 校验中抛出 `ValidationError`，插件因此加载失败。
  现已移除 `from astrbot.api.all import *`，改用显式导入，并补充说明注释。

### 变更

- 统一插件注册装饰器中的作者与版本信息（`cyilin36` / `v1.4.1`），与 `metadata.yaml` 保持一致。
- 新增本 `CHANGELOG.md`。

## [v1.4.0] - 2026-08-22

### 修复

- 修正 `metadata.yaml` 中的版本号，避免版本展示与更新检测异常。

## [v1.4] - 2026-08-16

### 新增

- `/emby search` 及 LLM 搜索工具支持按观看状态过滤（全部 / 已看 / 未看）。

## [v1.3] - 2026-04-06

### 新增

- `/emby latest` 支持按媒体类型筛选（电影 / 电视剧 / 音乐 / 家庭视频 / 照片 / 全部）。
- `/emby latest` 仅返回最近上新的媒体条目。

### 修复

- 未绑定 Emby 用户的 UID 禁止访问媒体接口（`/emby search`、`/emby latest`、`/emby detail` 及对应 LLM 工具）。

### 文档

- README 补充绑定文件（`user_bindings.json`）的备份说明。

## [v1.2] - 2026-02-05

### 修复

- 最近上架数据改为获取最新一集的信息。
- 移除提交内容中的私人信息。
- 修正版本号。

## [v1.1] - 2026-02-03

### 新增

- 新增 WebUI 插件配置面板，可设置 Emby 服务器地址、API 密钥、搜索与最近上新条目数量。

### 优化

- 优化 `/emby ls` 绑定列表的输出。

## [v1.0] - 2026-02-01

### 新增

- 首个版本：`/emby` 指令组、LLM 自动检索 Emby 媒体库、UID 与 Emby 用户绑定、服务器状态查询。
