# CREDITS · 开源素材与灵感来源

本作 **v3.0** 起引入了一批许可清晰的 **CC0 1.0（公有领域）** 开源素材，用于提升战场画面质感；坦克模型、玩法、UI、音效、音乐与全部代码仍为本项目原创。

> **版权边界**：玩家反馈中提到《暴走装甲》与《红色警戒》的坦克原型。我们**没有**提取、复制或再分发 EA / 暴走装甲的任何模型、贴图、音频、名称、徽标或其它受版权保护的资产；仅在造型语言上参考了经典 RTS 坦克的公共类型母题（双联重坦、光棱/棱镜坦克、幻影/隐身坦克、灰熊式主战坦克、V3 式火箭发射车、磁暴/工兵支援车），并以原创车体、涂装、标识与数值重新设计。

## 1. Poly Haven — CC0 1.0 Universal

许可：<https://creativecommons.org/publicdomain/zero/1.0/> · 素材站：<https://polyhaven.com/> · 许可说明：<https://polyhaven.com/license>

### HDRI 天空
| 素材 | 作者 | 来源 | 本地文件 |
|---|---|---|---|
| Table Mountain 1 (Pure Sky) — 1K HDR | Greg Zaal、Jarod Guest（天空编辑） | <https://polyhaven.com/a/table_mountain_1_puresky> | `public/arena/hdri/table_mountain_1_puresky_1k.hdr` |

### PBR 材质
| 素材 | 作者 | 来源 | 本地文件（WebP 重编码，1024px） |
|---|---|---|---|
| Dry Ground Rocks — 法线 / 粗糙度 | Rob Tuytel | <https://polyhaven.com/a/dry_ground_rocks> | `public/arena/textures/ground_rock_nor.webp`、`ground_rock_rough.webp` |
| Dense Sand — 颜色 / 法线 / 粗糙度 | Dimitrios Savva | <https://polyhaven.com/a/dense_sand> | `public/arena/textures/sand_diff.webp`、`sand_nor.webp`、`sand_rough.webp` |
| Cliff Side — 颜色（岩壁三向投影细节） | James Ray Cock、Jenelle van Heerden、Dario Barresi | <https://polyhaven.com/a/cliff_side> | `public/arena/textures/cliff_diff.webp` |

### 扫描模型 / 道具（1K，已重编码贴图并内嵌为自包含 JSON）
| 素材 | 作者 | 来源 | 本地文件 |
|---|---|---|---|
| Namaqualand Cliff 01 | Jenelle van Heerden、Rico Cilliers | <https://polyhaven.com/a/namaqualand_cliff_01> | `public/arena/models/namaqualand_cliff_01/namaqualand_cliff_01.json` |
| Namaqualand Boulder 03 | Jenelle van Heerden、Dario Barresi | <https://polyhaven.com/a/namaqualand_boulder_03> | `public/arena/models/namaqualand_boulder_03/namaqualand_boulder_03.json` |
| Namaqualand Boulder 04 | Jenelle van Heerden | <https://polyhaven.com/a/namaqualand_boulder_04> | `public/arena/models/namaqualand_boulder_04/namaqualand_boulder_04.json` |
| Barrel_01 | Jorge Camacho | <https://polyhaven.com/a/Barrel_01> | `public/arena/models/Barrel_01/Barrel_01.json` |
| Barrel 03 | Serhii Khromov | <https://polyhaven.com/a/barrel_03> | `public/arena/models/barrel_03/barrel_03.json` |
| Old Military Crate | Jack Mavar | <https://polyhaven.com/a/old_military_crate> | `public/arena/models/old_military_crate/old_military_crate.json` |
| Concrete Road Barrier | Amal Kumar | <https://polyhaven.com/a/concrete_road_barrier> | `public/arena/models/concrete_road_barrier/concrete_road_barrier.json` |
| Utility Box 01 | James Ray Cock | <https://polyhaven.com/a/utility_box_01> | `public/arena/models/utility_box_01/utility_box_01.json` |
| Old Military Compressor | Brian Speight | <https://polyhaven.com/a/old_military_compressor> | `public/arena/models/old_military_compressor/old_military_compressor.json` |

**处理说明**：原始下载为 Poly Haven 的 1K glTF + JPG 贴图；本项目将贴图转为 WebP（质量 82）并将 `.bin` / 贴图以 data URI 内嵌到每个模型的 JSON 中，以避免零散 `.bin` 请求被网络 / MIME 层拦截；同时把岩石与道具按战场地面高度重新摆放、缩放与旋转。原始许可仍为 CC0；重编码与摆放不改变其公有领域状态。

## 2. 开源参考 / 工具

- **Three.js** r170（MIT）— <https://github.com/mrdoob/three.js>
- **Vite** 6（MIT）— <https://github.com/vitejs/vite>
- **Playwright-core**（Apache-2.0）— 验收脚本使用
- 开源坦克竞技参考项目（仅作为 Three.js 坦克表现与 CC0 资源检索的参考；**未直接复制其代码或资源**）：
  - `stateloop-connected/source-opentop`（MIT）— <https://github.com/stateloop-connected/source-opentop>
  - `EVEngine/EVEngine` 的 `armored-command-3d` 示例（CC0 资源说明可参考）— <https://github.com/EVEngine/EVEngine>
  - `ksafranski/tnk`（Three.js 坦克游戏) — <https://github.com/ksafranski/tnk>
- 坦克造型灵感（公共类型母题、非资产来源）：《红色警戒》系列的经典 RTS 单位原型（天启式双联重坦、光棱坦克、幻影坦克、灰熊主战坦克、V3 火箭发射车、磁暴/维修车），以及《暴走装甲》对这些原型的载具化表达。仅借鉴“双联重炮 / 长棱镜炮 / 隐身长炮 / 履带主战 / 仰角蜂窝火箭 / 等离子熔炉”这类通用玩法与轮廓语汇，并全部以原创几何、贴图与品牌完成。

## 3. 原创资产

- 六辆坦克模型（`src/models/`）：程序化 Three.js 几何、原创涂装 / 贴花 / 队色 / 标识，全部本会话内生成。
- 场景：`src/arena/` 的程序化地形（`heightAt` 高度场）、可碰撞岩体、零号引擎、冷却塔、雷达站、基地、信标、晶体、氛围粒子与水池 / 熔岩着色器。
- UI：`src/ui/` 的 HTML / CSS / Canvas 小地图 / 图标。
- 音频：`src/audio/` 的 42 个 SFX 与 4 首程序化 BGM。
- 玩法、数值、模式与本地存档：`src/game/`。

如对署名或素材处理有疑问，请通过项目仓库 / 会话联系维护者；CC0 素材可自由使用，无需事先许可。
