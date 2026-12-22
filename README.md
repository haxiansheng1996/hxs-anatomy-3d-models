# 骨骼·肌肉解剖 — 3D 模型衍生资源

「骨骼·肌肉解剖」微信小程序所使用的 3D 模型衍生文件（GLB 格式），依据
**CC BY-SA 4.0（知识共享署名-相同方式共享 4.0 国际）** 协议向公众提供。

## 原始数据与署名

- 原始模型来源：**Z-Anatomy** 项目，作者 **Lluís Vinent Juanico**
- 原始许可：CC BY-SA 4.0
- 原始项目：https://github.com/LluisVinentJuanico/Z-Anatomy

## 本仓库包含的修改（衍生作品说明）

在原始模型基础上做了如下修改，修改后的文件构成本衍生作品：

1. **减面（meshoptimizer / gltfpack）**：按几何误差坍缩边，将高模降至适配移动端浏览的规模
2. **重命名**：模型内部节点按中文解剖词条体系重命名
3. **合并**：部分骨骼按区域合并为单一网格（如参考骨架 ref-skeleton.glb）
4. **剔除**：参照用途中无意义的微小骨（听小骨、鼻甲、泪骨、鼻骨、颧骨、腭骨、犁骨、舌骨）未包含在参考骨架中

## 文件清单

| 文件 | 内容 |
| --- | --- |
| `pkg-body/pelvis-leg.glb` | 全身骨骼 — 骨盆与下肢（177 块之二） |
| `pkg-body/trunk-arm.glb` | 全身骨骼 — 躯干与上肢（177 块之二） |
| `pkg-skull/skull.glb` | 颅骨 29 块 |
| `models/ref-skeleton.glb` | 合并参考骨架（单网格，供肌肉查看页骨骼淡显） |
| `pkg-muscle/*.glb` | 髋部肌肉 浅层/深层 |
| `pkg-muscle-leg/*.glb` | 下肢肌肉 浅层/深层 |
| `pkg-muscle-trunk/*.glb` | 躯干肌肉 浅层/深层 |
| `pkg-muscle-arm/*.glb` | 上肢肌肉 浅层/深层 |
| `pkg-muscle-hn/*.glb` | 头颈肌肉 浅层/深层 |

## 许可协议

本仓库内所有 `.glb` 模型文件基于 Z-Anatomy（Lluís Vinent Juanico）的
CC BY-SA 4.0 授权修改而来，衍生作品继续以 **CC BY-SA 4.0** 协议提供：

- 你可以自由使用、修改与商业化这些模型文件
- 使用时须**署名**：Z-Anatomy（Lluís Vinent Juanico）
- 衍生作品须继续以 CC BY-SA 4.0 相同协议共享

完整协议文本见 LICENSE 文件，或访问 https://creativecommons.org/licenses/by-sa/4.0/legalcode

## 免责声明

本仓库模型仅用于解剖学习与可视化参考，不构成任何医疗建议、诊断或治疗依据。

> AI生成
