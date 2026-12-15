# JSON 格式化器

Flint 的插件：输入 JSON 实时格式化成树视图；可 `open 文件路径` 从磁盘载入文档。
独立窗口运行：左右分栏编辑 + 树，不挤宿主启动器的页面。

## 安装

在 Flint 里搜「json」回车，或命令行：

```bash
flint plugin install dev.flint.jsonfmt
```

安装前会显示它申请的能力（`ui.window`、`fs.read`），拒绝就不下载。

## 开发

宿主仓库：[JNNarrator/flint](https://github.com/JNNarrator/flint)

协议与开发指南见宿主仓库 `docs/插件开发.md`——插件只依赖 Spark Protocol
（`flint-protocol` crate，通过 crates.io 或 git 引入），不链接宿主代码。

```toml
# plugin.toml 关键项
schema = "spark/1"
id = "dev.flint.jsonfmt"        # 全局唯一，registry 按它索引
entry = "flint-plugin-jsonfmt"  # 包内可执行名
window = "detached"             # 或 attached
capabilities = ["ui.window", "fs.read"]  # 少报比多报危险
```

## 发布

1. 双架构构建，lipo 成 universal 二进制
2. `flint plugin pack <dir> --out jsonfmt-<版本>-macos-universal.flintplugin`
3. 打 tag `v<版本>`，把 `.flintplugin` 上传到该 release
4. 在宿主仓库 `registry/plugins/<id>.toml` 登记条目：`repo` 指本仓库、
   `release` 指 tag、assets 带 sha256

宿主构建时会跑 `scripts/build-registry.sh` 重建 index.json 并校验。
