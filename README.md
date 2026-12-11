# wb · 个人工作台

一个跑在手机/平板上的可编程工作台：网页做界面，Termux 跑本机服务，数据只存本地。

## 怎么用

平板上装好 Termux，然后：

```sh
mkdir -p ~/storage/shared/wb && cd ~/storage/shared/wb
curl -fsSL -o autopull https://aka.doubaocdn.com/s/kNmEeYOzu7
sh autopull
```

`autopull` 每 10 秒读一次本仓库的 `manifest.txt`，版本号变了就把文件全换一遍。
换完浏览器刷新页面即可；如果 `server.py` 也在这次更新里，需要重启一次服务。

启动服务：`sh start`（或先做个别名 `wb`）。

## 为什么代码不放在这个仓库里

`manifest.txt` 里每行指向一个 CDN 上的文件，代码本体放那边。
这样每次改动只需要改一份几百字节的清单，不用把 60KB 的 `index.html` 整个推上来。
仓库在这里的角色是**固定地址的公告板**——地址永不变，内容随时能改。

## 结构

- `index.html` — 宿主。装载模块、数据分区、视图槽位、命令总线
- `server.py` — 本机服务（只监听 `127.0.0.1`），静态文件 + 几个 API
- `sw.js` — Service Worker，断网也能打开
- `modules/` — 业务模块，放一个新 js 就长出新功能，宿主一行不用改
- `start` — 一键启动
- `autopull` — 自动跟随更新

## 模块契约

`list() / add(text) / save(arr) / render() / init() / update(id,text) / textOf(it) / visible() / brief() / digest() / routeTags[] / views[] / composer{placeholder,search} / exportable / afterAdd()`

`modules/_template.js` 是完整样板。

## 安全

服务只绑 `127.0.0.1`。远程令牌首次运行随机生成到 `token.txt`，不写死在代码里，也不进仓库。数据目录 `backup/`、令牌、临时文件都在 `.gitignore` 里。
