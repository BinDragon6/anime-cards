---
name: anime-card-sourcing
description: 二次元双面典藏抽卡应用的卡牌素材采集、结构化打标与自动化校验工作流。在向 cards.json 批量扩充新卡牌或新增异画卡时使用。
---

# 二次元卡牌素材采集与打标技能（anime-card-sourcing）

本技能用于规范向项目 `cards.json` 批量补充二次元角色卡牌的采集、字段打标、图片选源与自动化校验流程。

## 1. 批次与编号规范
- **分批与全量补齐节奏**：常规扩充按 **15–20 张** 为一批；当用户明确要求**补齐某部作品或现有卡池全角色**时，必须**同时涵盖主角团与普通/配角/路人角色（尤其是 `R` 级普通配角）**，不要只挑高人气主角而忽略普通角色，一次性完整补齐。
- **编号递增**：读取现有 `cards.json` 中最大的 `cardId`，新卡按既有格式严格顺序递增接续，禁止跳号或重号。
- **稀有度禁令**：严格使用四级体系 `R` / `SR` / `SSR` / `UR`，**严禁出现 `N` 级**。
  - 主力 `SR` / `SSR` / `UR` 采用一角一卡策略；
  - `R` 池优先补充经典吉祥物、配角、路人梗角色；
  - 仅极少量超高人气角色可制作变装/异画卡。

## 2. 图源采集硬性要求
- **严禁编造或猜测图片 URL**：每一张卡的图片链接必须来自真实可访问的公开数据源。
- **优先图源**：
  1. Bangumi（番组计划）
  2. AniList
  3. MyAnimeList（MAL）
  4. Safebooru
  5. PokéAPI（宝可梦 / 吉祥物类透明底图）
- **明确黑名单（必须避开）**：
  - `i.pximg.net` 原链（带严格 Referer 防盗链，前端加载必报 403）
  - 萌娘百科图片直链（同样存在 403 防盗链与跨域限制）
- **构图与 `image` 字段配置**：
  - 竖版人物立绘：`"objectFit": "cover"`，`"objectPosition": "50% 15%"`
  - 全身吉祥物 / 透明底图：`"objectFit": "contain"`，`"objectPosition": "50% 50%"`

## 3. 字段打标与六维模板校验
每张新卡必须包含完整且符合前端 schema 的字段，重点要求如下：

### 3.1 `statTemplate` 与 `stats` 6 轴严格映射
每张卡的 `stats` 键名必须**精确匹配**所选 `statTemplate` 对应的 6 个轴（不多不少、不混用）：

| `statTemplate` | 适用题材 | 必须包含的 6 个 `stats` 键名 |
| --- | --- | --- |
| `shonen` | 热血战斗 | `combat`, `strategy`, `willpower`, `burst`, `aura`, `destiny` |
| `romance` | 恋爱日常 | `heartbeat`, `tsundere`, `gentleness`, `banter`, `charm`, `angst` |
| `mystery` | 悬疑智斗 | `iq`, `composure`, `insight`, `acting`, `madness`, `survival` |
| `comedy` | 搞笑整活 | `absurdity`, `kaoge`, `durability`, `tsukkomi`, `cringe`, `luck` |
| `isekai` | 异世界 | `magic`, `combat`, `cheat`, `wisdom`, `adventure`, `bond` |
| `general` | 通用/路人梗 | `popularity`, `appearance`, `presence`, `meme`, `luck`, `moe` |

### 3.2 文案与标签要求
- **`summary`（背面档案简评）**：严格控制在 **20–35 个汉字/字符**，优先摘取 Bangumi / 萌娘百科 / 官方设定等二次元站点原生表述，避免生硬的 AI 腔总结。
- **特性描述（`traits[].desc`）**：同样优先摘录二次元站点的原生角色设定或词条描述，避免编造浮夸文案；前端默认隐藏并在点击特性胶囊时展开。
- **`quote`（正面斜体台词）**：必须填写该角色的经典台词或高辨识度名梗语录。
- **`tags`（标签数组）**：填写 **3–5 个** 标签，且其中必须包含题材/类型关键词（如热血、恋爱、悬疑、搞笑、吉祥物等）。

### 3.3 异画 / 变装卡（Variant）锁死规则
若新增某已有角色的变装/异画卡：
1. 必须与原卡共享完全相同的 `characterKey`；
2. `statTemplate` 与 `stats` 六维数值必须与原卡**完全锁死一致**；
3. 仅更换图片 URL、更新 `variant` 标识，并额外附带 1 枚简洁的限定徽章（`{ "name": "典藏异画", "rarity": "UR", "category": "limited", "desc": "" }`，前端渲染为 `【UR】典藏异画`，不写冗余描述文本）。

## 4. 写入后强制脚本校验
每次修改 `cards.json` 后，**必须**运行自动化校验脚本（Node.js 或 Python），确认以下检查项全部通过：
1. **JSON 合法性**：文件可被标准 JSON 解析器无报错解析。
2. **唯一性检查**：
   - 无重复 `cardId`；
   - 无重复图片 URL（`image.url`）。
3. **稀有度合规**：所有卡牌 `rarity` 仅属于 `{"R", "SR", "SSR", "UR"}`，绝对不存在 `"N"`。
4. **图源黑名单检查**：不含 `i.pximg.net` 及萌娘百科直链。
5. **六维模板匹配**：每张卡的 `statTemplate` 合法，且 `Object.keys(stats)` 与该模板规定的 6 轴完全一致。
6. **文案与适配检查**：`summary` 长度在 20–35 字范围内，`quote` 非空，`tags` 数量为 3–5，`image.objectFit` 为 `"cover"` 或 `"contain"` 且 `objectPosition` 规范。
7. **异画卡锁死检查**：按 `characterKey` 分组后，同角色多张卡的 `statTemplate` 与 `stats` 必须完全相等，且 `variant` 互不相同。

校验未全部通过前，禁止视为本批次采集完成。
