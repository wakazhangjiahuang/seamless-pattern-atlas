# 仨藏 · 无缝图案结构库

`seamless-pattern-atlas` · 资产版本 **2.0.0**

为 `create-seamless-pattern-series-v3` 提供可按编号读取的排版规则、独立 Tile 示意和铺排检查图。包含已确认的离线 HTML，保留单元／3×3／6×6、放大、拖动、下载和批注功能。

## 上传 GitHub

1. 创建仓库，推荐名称 **seamless-pattern-atlas**。
2. 解压本包，把本目录中的文件和子目录上传到仓库根目录。根目录应直接看到 `manifest.json` 与本 README；不要只上传 ZIP。
3. 按 [Skill 接入说明](docs/SKILL_INTEGRATION.md) 将仓库接入优化后的 Skill。建议使用明确的 commit SHA 固定资产版本。

## 入口

| 任务 | 文件 |
|---|---|
| 人工查看与下载 | [Seamless_Pattern_Studio.html](Seamless_Pattern_Studio.html)，下载后浏览器打开 |
| Skill 首次读取 | [manifest.json](manifest.json) |
| 筛选结构 | [data/index.json](data/index.json) |
| 读取一个完整规则 | `data/records/{id}.json` |
| 单元示意 | `assets/tiles/{id}.svg` |
| 铺排检查图 | `assets/previews/3x3/{id}.svg`、`assets/previews/6x6/{id}.svg` |
| 全量数据与来源 | [data/seamless-layouts.v2.json](data/seamless-layouts.v2.json)、[data/sources.json](data/sources.json) |
| 实测记录 | [tests/quality-run-record.json](tests/quality-run-record.json) |

58个档案中，**22个默认适配，36个研究参照**。分类包含传统排列、植物、动物组合、场景、几何、纹理、线条及费尔岛印花转译。题材变体不等于新增数学重复类型。`E01` 是单轴边饰，不能作为四方无缝图。

## 使用边界

- 默认要求：最小可平铺矩形单元、留白45%–60%、中等密度、负形均匀、四边四角精确续接、无安全白边。
- 22个默认条目通过默认参数下的面积和四边参与检查；不是全部审美和生产条件的自动合格证。
- SVG是原创结构示意，不是画风参考或已验收商业成稿。实际创作仍以用户原稿锁定笔触与色彩。
- 有限格点有整格轴向周期检查；其他矢量仅测试指定候选位移，不宣称对任意连续平移完成数学证明。
- Skill 生成的新图必须重新验收，不能沿用示意图的通过记录。

## 本地读取与检查

仅需 Python 3.9+，无第三方 Python 依赖：

```bash
python scripts/query.py list --scope default --query 动物
python scripts/query.py get A04
python scripts/validate.py
python scripts/build.py
```

`build.py` 从 `src/` 的精确嵌入源码重建 HTML。结构内容变更须同步数据、单条记录、SVG和质量记录，见 [维护说明](docs/MAINTENANCE.md)。

这是仓库资产包，未创建远程仓库、未更新已安装 Skill、未启动 MCP 服务。GitHub URL 本身不是 MCP 端点；可通过已有 GitHub 连接读取这些文件。
