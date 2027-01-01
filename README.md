# PiGallery2 定制版（ffvz7850）

在 [bpatrik/pigallery2](https://github.com/bpatrik/pigallery2) 基础上做的个人定制，目标是**手机竖屏看图体验**。

当前版本：**4.0.0**（上游基线 4.0.0，Node 26 / Angular 22）

## 定制内容

| 功能 | 说明 |
|---|---|
| 竖图流（vertical flow） | 灯箱内改为竖向连续滚动，虚拟滚动 + 粘性全图 URL，一屏一张、甩动跳过 |
| 2160 内存预览档 | 服务端 sharp 现生成、只驻内存不落盘（LRU 24 张 / 96 MB，并发 2），JPEG 编码替 WebP（快 2.4~5 倍） |
| 界面缩放 | 设置页 `interfaceZoom` 50~150%，作用于 `<html>` 的 `zoom` |
| 灯箱打开即原图 | 不再等"预览够大"或放大才切原图 |
| 720 底图开关 | 设置页可关，关掉后窗口内全部直接上屏 |
| 底图颜色 | 设置页 `flowVoidColor`，默认 `#4e4636` |

12 个源文件的改动，完整对比见 `docs/4.0.0-移植说明.md`。

## 目录

```
src/     完整可构建源码（当前 4.0.0 + 定制）
docs/    每个版本的改动说明（1.3.x 系列 + 4.0.0）
tests/   滚动/节流/加载链路的探针脚本
tools/   构建与推送脚本
```

## 镜像

```
ghcr.io/ffvz7850/pigallery2:4.0.0
```

内置 HTTPS（Caddy），暴露 80 / 443。挂载点与上游一致：

```
/app/data/config   /app/data/images   /app/data/tmp
```

## 构建

```bash
npm ci --ignore-scripts --no-audit --no-fund
npx tsc -p tsconfig.release.json
npx ng build --configuration production,release --no-progress
npx gulp localize-bundles
```

镜像构建方式见 `docs/4.0.0-移植说明.md` 第 2 节。

## 版本对应

| tag | 上游基线 | 说明 |
|---|---|---|
| v4.0.0 | 4.0.0 | 竖图流移植到 4.0（signal 重写版灯箱） |
| v1.3.24 | 3.5.2 | 时序参数定稿 + 代码清理 |
| v1.1.5 | 3.5.2 | 竖列原图浏览 + 界面缩放 |

每个 tag 对应当时的 `src/` 完整源码。

## 升级注意

4.0.0 相对 3.x 是破坏性变更：Node `^24.15.0 || ^26.12.0`、Angular 22、Express 5、TypeORM 1、扩展系统重写、首次启动重建数据库。3.x 的扩展不能直接用。

缩略图路径算法与 3.5.2 一致（`tmp/tc/<相对目录>/<名>_720q80cs.webp`），从 1.3.x 升上来**不需要重算已有缩略图**。
