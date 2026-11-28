# Phigros PEZ 全谱面集合

本仓库包含 [7aGiven/Phigros_Resource](https://github.com/7aGiven/Phigros_Resource) 仓库 `chart` 分支的全部 Phigros 谱面，已转换为 [Phira](https://phira.moe/) 可用的 `.pez` 格式，并按**章节**和**难度**归类。这是此前 Gitee 上 12 个分卷仓库合并后的完整单仓库版本（含音乐与原始曲绘）。

## 统计

| 项目 | 数量 |
|---|---|
| 曲目数 | 329 |
| PEZ 文件总数 | **1046** |
| EZ（EASY） | 329 |
| HD（HARD） | 329 |
| IN（INSANE） | 329 |
| AT（ATROPHY） | 58 |
| SP（SPECIAL） | 1 |
| 章节/精选集分类 | 42 |

## 目录结构

```
<章节编号>_<章节名>/<难度>/<曲目ID>-<难度>.pez
```

例如：

```
00_Chapter Legacy 过去的章节/EZ/000AinSophAur.Yumeji.0-EZ.pez
39_Chapter 9 穹顶孤舟/IN/STARGAZERS.Team Grimoire-IN.pez
```

章节按编号 `00` → `41` 顺序排列：主线章节（Legacy、5~9）→ 支线章节（Side Story 1~4）→ 各联动/精选集（Ex-*）→ 单曲精选集。

## PEZ 文件内容

每个 `.pez` 是一个 ZIP 包，包含：

- `info.txt` — 曲目元信息（曲名、难度、曲师、画师、谱师等）
- `<曲目ID>.json` — Phira 谱面文件
- `<曲目ID>.png` — 原始曲绘（低分辨率版）
- `<曲目ID>.ogg` — 音乐文件

可直接导入 Phira 游玩。

## 数据来源与归类依据

- 谱面、元数据、音乐、曲绘来源：[7aGiven/Phigros_Resource](https://github.com/7aGiven/Phigros_Resource)
- 章节归类参考：[萌娘百科 Phigros 曲目列表](https://mzh.moegirl.org.cn/Phigros/曲目列表) 及官方更新记录
- 主线/支线/精选集划分参考：[Phigros Fandom 章节列表](https://phigros.fandom.com/zh/wiki/章节列表)

## 在线下载站

- **GitHub Pages**：https://wlfzawa.github.io/Phigros_PEZ_Site/
- 支持三种下载方式：GitHub 在线、Gitee 镜像（国内更快）、本地数据源
- 可按曲名/曲师搜索，按章节、难度筛选，按章节顺序/曲名/定数排序

## 说明

谱面版权归原作者及游戏开发商所有，本仓库仅提供整理与格式转换，请勿用于商业用途。
