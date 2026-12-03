# DeepSeek ChatBox Wiki

基于 DeepSeek 官方 API 的本地全功能对话客户端。当前版本 **v1.18.2**（uniqueVersion `101802`）。

## 从这里开始

| 页面 | 内容 |
| --- | --- |
| [[快速开始]] | 5 分钟做一个「输入清理」插件：目录、`data.json`、`contents/*.json`、打包、安装、验证 |
| [[CPL 插件开发]] | 插件包**完整目录结构**（`data.json` / `contents/` / `scripts/` / `assets/` / `fav.png`）、全部清单字段、六种写法、权限、依赖、**mixin 复用**、**界面扩展（片段与控件）**、调试 |
| [[JSON 插件参考]] | `contents/*.json` 逐字段参考：方法对象、action 对象、`event` 的三种形态、`{{…}}` 取值、执行顺序、常见报错 |
| [[JS 插件]] | `scripts/*.js` 入口签名、`cdcp` 库、注册工具 / hook / 插件 API / UI、存储与网络、沙箱限制 |
| [[TypeScript 插件]] | **推荐**：`scripts/*.ts` 类型擦除、ESM 改写、多文件、类型补全、支持与不支持的语法 |
| [[Lua 与 Ruby 插件]] | `scripts/*.lua` / `*.rb` 长驻子进程、`cdcp` 库写法、解释器配置、排错 |
| [[Python 插件]] | 设置里指定解释器、`import cdcp` 的三种写法、装饰器、调用全部接口、协议与生命周期、排错 |
| [[CPL 接口文档]] | 203 个 API 全表（按命名空间分组），含权限与调用示例 |
| [[CPL Hook 目录]] | 169 个 hook 全表，标注是否可改写上下文 |
| [[内置工具]] | 44 个内置工具的说明 |
| [[常见问题]] | 安装、版本条件、hook、js、py、运行环境的排错对照表 |

## 一页看懂插件包

```
myplug/
├─ data.json        清单（必需）：id / version / name / permissions / requires …
├─ contents/        方法定义 *.json（json 插件的主体）
│  └─ trim.json     { id, name, actions:[{type,event,args}], before, after }
├─ scripts/         代码：*.ts / *.js / *.py / *.lua / *.rb（根目录才算入口）
│  ├─ main.ts       import cdcp from 'cdcp' … cdcp.run()
│  ├─ main.js       老写法 module.exports = function (api) { … } 仍然可用
│  └─ main.py       import cdcp … cdcp.run()
├─ assets/          静态资源（可选）
└─ fav.png          图标（可选）
```

打包时 `data.json` 必须在 zip 根目录：进入插件目录压缩，不要压外层文件夹。

## 常用入口

- 插件管理：程序内 `/cpl`
- 设置：`/settings/general`（含 **Python 解释器**）、`/settings/model`、`/settings/gen`、`/settings/data`、`/settings/about`
- 插件日志：`GET /api/cpl/logs?plugin=<id>&limit=200`
- Python 探测：`POST /api/python/probe`、`GET /api/python/status`
- 自检：`node scripts/check.mjs`
