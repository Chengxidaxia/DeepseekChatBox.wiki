# DeepSeek ChatBox Wiki

基于 DeepSeek 官方 API 的本地全功能对话客户端。当前版本 **v1.16.5**（uniqueVersion `101605`）。

## 文档

| 页面 | 内容 |
| --- | --- |
| [[CPL 插件开发]] | 插件包结构、`data.json` 字段、三种写法、依赖与版本条件、调试 |
| [[CPL 接口文档]] | 144 个 API 全表（按命名空间分组），含权限与调用示例 |
| [[CPL Hook 目录]] | 169 个 hook 全表，标注是否可改写上下文 |
| [[内置工具]] | 44 个内置工具的说明 |

## 常用入口

- 插件管理：程序内 `/cpl`
- 设置：`/settings/general`、`/settings/model`、`/settings/gen`、`/settings/data`、`/settings/about`
- 自检：`node scripts/check.mjs`
