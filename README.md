# wb · 个人工作台

一个跑在手机/平板上的可编程工作台：网页做界面，Termux 跑本机服务，数据只存本地。

## 结构

- `index.html` — 宿主。负责装载模块、数据分区、视图槽位、命令总线
- `server.py` — 本机服务（只监听 `127.0.0.1`），静态文件 + 几个 API
- `sw.js` — Service Worker，断网也能打开
- `modules/` — 业务模块，放一个新 js 文件就长出新功能，宿主一行不用改
- `start` — 一键启动（`sh start` 或别名 `wb`）
- `autopull` — 每 10 秒跟随仓库更新，有新提交自动拉下来

## 模块契约

模块用 `WB.define({...})` 声明，宿主按需调用：

`list() / add(text) / save(arr) / render() / init() / update(id,text) / textOf(it) / visible() / brief() / digest() / routeTags[] / views[] / composer{placeholder,search} / exportable / afterAdd()`

`modules/_template.js` 是完整样板，复制改名就是一个新模块。

## 模块一览

| 模块 | 作用 |
| --- | --- |
| 留存 `retain` | 随手记一句，按日期分组，#标签 归类 |
| 知识库 `kb` | 大目录 → 子目录两级树，标题 + 正文 + 标签，按目录归类、可搜索；本地沉淀，长期归档再走 Notion |
| 待办 `todo` | 任务、逾期提醒、勾选完成 |
| 终端 `term` | 收藏常用命令 / 脚本 |
| 台账 `table` | 粘贴或导入 xlsx/csv 表格，落成结构化记录 |
| 我的 `mymod` | 自建空模块，按样板长出自定义功能 |

## 分层思路

- **本地快记层**：工作台本体 + 各模块 + localStorage + 本地备份，只依赖本机，零令牌、零外网
- **分发通道层**：GitHub 清单 + CDN + autopull 跟随更新；ntfy 回信，只传代码和状态，不传工作内容
- **归档知识库层**：本地笔记定期沉淀到 Notion，由助手侧中转，token 不放平板

## 安全

服务只绑 `127.0.0.1`，同一 WiFi 的其他设备也连不上。远程令牌在首次运行时随机生成到 `token.txt`，既不写死在代码里，也不进这个仓库。数据目录 `backup/`、令牌、临时文件都在 `.gitignore` 里。

## 回信

平板把状态写回这个仓库的 `status.txt`：页面每次打开报一次（版本、模块、数据量），`autopull` 每次更新后报一次（本机版本、远端版本、成功与否）。

写回需要一个 GitHub 细粒度令牌：只给这个仓库 Contents 读写权限，粘贴在网页「设置 → 回信」里，服务端存成 `gh-token.txt`（不在仓库里）。没有令牌也能正常用，只是不再回报。

服务端 `POST /api/status` 收上报，`POST /api/gh-token` 存令牌，两个接口都只认本机请求。
