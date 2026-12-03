# Private Skill SDK dependencies

本仓库是「上架变现工厂」专家团的**依赖托管仓库**（Phase 4 依赖迁移的目标）。

工厂在工作流的 Phase 4 会把外部依赖包下载、解包、按新名字改名后，作为独立子目录 push 到本仓库，再把项目中的依赖地址改写为指向本仓库的 git 地址，确保上架后的专家团在云端可以拉取依赖。

**本仓库必须是公开的**：私有仓库会导致成品在云端运行时无法拉取依赖。

## 说明

- 图库（Figure gallery）已于 2026-12-03 迁移到独立仓库 [`iso-figure-forge-gallery`](https://github.com/shuangquanH/iso-figure-forge-gallery)，本仓库不再托管画廊内容。
- 本仓库保留 MIT LICENSE。
