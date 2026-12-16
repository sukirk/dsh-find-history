# Contributing / 开发说明

## 文件结构

```
index.mjs          Host：HTTP 路由、语料、检索、回填调度
scan.mjs           多帧 zstd 读取、行预筛、标题与消息提取
store.mjs          侧车读写与增量续读
backfill.mjs       回填子进程（每批约 12MB，最多 2 并发）
client.js          Client：侧栏入口、搜索页与结果渲染
cordis.patch.yml   bundle 声明
icon.svg           插件列表图标
locale/            zh / en 文案
docs/              README 截图
test/              node:test 测试
scripts/           基准脚本
```

## 本地开发

```bash
# 把本地目录装进 profile
dsh plugin --profile web add /path/to/dsh-find-history
```

Host 代码改动后需要先 remove 再 add，然后刷新页面；Client 代码改动后刷新页面即可。

## 测试与基准

```bash
npm test
node --check index.mjs scan.mjs store.mjs backfill.mjs client.js
node scripts/bench-search.mjs
```

基准脚本可传一个旧版 `index.mjs` 路径作为对比：`node scripts/bench-search.mjs /path/to/old-index.mjs`。

## 发布

插件版本号与适配的 DSH 版本保持一致，例如 `0.3.0` 适配 DSH `0.3.x`。发布前同步更新 `package.json`、README 徽章和 `CHANGELOG.md`。
