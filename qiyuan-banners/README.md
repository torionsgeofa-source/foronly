# 祈愿纪元 · 云端卡池配置仓库（GitHub）

《艾泽拉斯：祈愿纪元》的**云端当期卡池配置**：作者在 GitHub 上改 `pools.json`（换当期 UP 英雄/武器、改池名、改概率/保底/图片等）并提交，玩家卡端读取后**立刻按新配置展示当期卡池**，不需要重新打包角色卡。

- **没有时间表**：`pools.json` 里写了哪些池，玩家当前就开放哪些池；作者想换就改文件并提交，随时可换。
- **仓库必须公开**（卡端直接读取 `pools.json`）。
- 卡池立绘/横幅等图片资源可继续放 `qiyuan-art`（jsDelivr `@tag`），或同仓库 `qiyuan-banners/assets/` 走 jsDelivr（`https://cdn.jsdelivr.net/gh/torionsgeofa-source/foronly@<tag>/qiyuan-banners/assets/...`）；`pools.json` 里只写 URL。
- 可以把每次换池前的文件复制一份到 `archive/YYYY-MM.json` 留档；但卡端只读根目录 `pools.json`。

## 1. 目录

```
qiyuan-banners/
├─ pools.json                  # 唯一运行时拉取的文件：当前开放的卡池 + 规则
├─ schema/pools.schema.json    # JSON Schema（编辑器校验用）
├─ examples/swap-up.md         # 换当期 UP 的操作示例
├─ archive/                    # （可选）历史卡池快照留档
└─ README.md
```

## 2. 卡端怎么读（计划实现）

- 已定仓库与拉取地址（作者提供的公开仓库 `torionsgeofa-source/foronly`，配置放在仓库子目录 `qiyuan-banners/` 下，不干扰模板项目）：
  - **主地址（GitHub Raw）**：`https://raw.githubusercontent.com/torionsgeofa-source/foronly/main/qiyuan-banners/pools.json`
  - 备选（GitHub Pages，若启用）：`https://torionsgeofa-source.github.io/foronly/qiyuan-banners/pools.json`
  - 卡端以主地址为准，失败再试备选或本地缓存/内置默认。
- 拉取时机：进入游戏、打开祈愿/切换池子时、或在祈愿页面点「刷新卡池」时；带防缓存参数 `?v=<时间戳>` + `cache: 'no-store'`，超时约 6 秒。
- 缓存与兜底：
  1. 成功拉取 → 校验 → 写入 `localStorage['mz_banner_config']`（含 `fetchedAt` 与 `version`），立即替换当前展示的卡池；
  2. 拉取失败/断网 → 用最近一次成功的缓存；从没成功过 → 用卡内内置「常驻角色池 + 专武池」兜底，保证游戏可玩；
  3. 校验失败（字段写错）→ 保留上一次有效配置并在控制台/祈愿页提示，不破坏界面。
- 校验与夹取：`id` 唯一、`type` 合法、`up5/pool5` 至少有一项（或空池跳过）、概率 ≥0.1%、`pity5` 10~200、价格非负、未知英雄/武器跳过并警告。

## 3. `pools.json` 字段说明

```jsonc
{
  "schema": 1,
  "version": "2026-12-17-01",       // 每次改池建议递增（卡端用于提示「卡池已更新」）
  "updatedAt": "2026-12-17T16:00:00+08:00",
  "notice": "公告（可空）",
  "defaults": {
    "singleCost": 160,              // 单抽（星辉石）
    "tenCost": 1600,                // 十连
    "character": {
      "pity5": 90,                  // 90 抽必出五星
      "softPityStart": 74,          // 第 74 抽起概率提升
      "softPityStep": 6,            // 每抽 +6%
      "bigGuarantee": 180,          // 限定池 90+180 大保底（未开启写 0）
      "bigGuaranteeCarry": true,    // 大保底是否跨同 pityGroup 卡池继承
      "fourStarRate": 5.1,
      "fourStarPity": 10,
      "dupeCrystal": { "5": 40, "4": 20, "3": 10 }
    },
    "weapon": {
      "pity5": 80,
      "softPityStart": 63,
      "softPityStep": 5.5,
      "fatePoint": true,            // 定轨
      "fateCarry": true,            // 定轨跨同 pityGroup 武器池继承（作者已确认：继承）
      "fourStarRate": 6,
      "fourStarPity": 10
    }
  },
  "heroes": {
    // 可选：远程附带的新英雄定义（键名 = 英雄键名，字段同 formal-heroes/hero-template.yaml 与 HeroDef）
    // 卡端校验并夹取后注册到本地覆盖层；只更新卡池不用重新打包角色卡。
    "英雄键名": { "id": "slug", "name": "英雄键名", "rarity": 5, "gender": "女", "role": "输出", "element": "死亡", "tags": { "职业": "死亡骑士", "种族": ["人类"], "阵营": ["中立"], "原力": ["死亡"], "定位": "输出", "武器类型": "单手武器", "来源": "星辉英雄" }, "base": { "hp": 0, "atk": 0, "def": 0, "speed": 0 }, "skills": [] }
  },
  "weapons": {
    // 可选：远程附带的新武器定义（键名 = 武器名）；已拥有即按武器类型可供英雄装备
    "武器名": { "名称": "武器名", "星级": 5, "武器类型": "单手武器", "配套英雄键名": "英雄键名", "是否通用": false, "描述": "待填" }
  },
  "pools": [
    {
      "id": "standard-char",        // 唯一 id；换期建议保留旧 id 或换新 id（保底按 pityGroup 存，不按 id）
      "type": "character-standard", // character-standard 常驻角色池 | character-up UP角色池 | weapon-standard 常驻武器池 | weapon-up UP武器池 | novice 新手
      "name": "常驻祈愿 · 星辉长明",
      "subtitle": "常驻角色池",
      "pityGroup": "character-standard", // 同组共享保底（小保底/大保底/四星保底）；不同组独立
      "up5": ["凯尔·逐影", "莉亚·星火"],
      "up4": ["布洛克·石盾", "艾莉娅·晨星"],
      "pool5": ["凯尔·逐影", "莉亚·星火"], // 5★ 出货范围（非 UP 的常驻五星也列这里）
      "pool4": ["布洛克·石盾", "艾莉娅·晨星"],
      "pool3": [],
      "rulesText": "常驻角色池：90 抽必出五星；四星 5.1%，十连必出四星。",
      "bannerImage": "",            // 可选：外链横幅/立绘（qiyuan-art jsDelivr）
      "theme": "gold"               // gold | arcane | crimson | jade
    },
    {
      "id": "limited-current",      // ← 当期 UP 池：作者每次换池改这里
      "type": "character-up",
      "name": "限定祈愿 · <当期卡池名>",
      "subtitle": "限定角色池",
      "pityGroup": "character-limited", // 保持同组 = 限定池跨期继承 90/180 保底；想要每期独立就改成新组名
      "up5": ["<当期UP五星>"],
      "up4": ["布洛克·石盾", "艾莉娅·晨星"],
      "pool5": ["<当期UP五星>"],
      "pool4": ["布洛克·石盾", "艾莉娅·晨星"],
      "pool3": [],
      "rulesText": "限定角色池：90 抽小保底、180 抽大保底，保底跨同组限定池继承；四星 5.1%，十连必出四星。",
      "bannerImage": "https://cdn.jsdelivr.net/gh/OWNER/qiyuan-art@v0.1.0/export/ui/banner_xxx.webp",
      "theme": "crimson"
    },
    {
      "id": "weapon-current",       // ← 当期专武池：可只把本期 UP 专武列进 up5/fateList
      "type": "weapon-standard",
      "name": "专武祈愿 · 铸星",
      "subtitle": "专武池",
      "pityGroup": "weapon-standard",
      "up5": ["暮影双刃", "星火之杖", "风暴战锤"],
      "up4": ["铁炉堡壁垒", "晨星圣契", "影牙短匕"],
      "pool5": ["暮影双刃", "星火之杖", "风暴战锤"],
      "pool4": ["铁炉堡壁垒", "晨星圣契", "影牙短匕"],
      "pool3": [],
      "fateList": ["暮影双刃", "星火之杖", "风暴战锤"], // 可定轨五星
      "rulesText": "专武池：80 抽必出五星专武；四星 6%；可定轨一把五星专武；重复专武精炼 +1（1~5）。",
      "bannerImage": "",
      "theme": "arcane"
    }
  ]
}
```

## 4. 换当期 UP 怎么操作（作者）

1. 打开 GitHub 网页 → 你的 `qiyuan-banners` 仓库 → 点 `pools.json` → 编辑（铅笔图标）。
2. 改 `limited-current`（或新增一个限定池对象）：
   - `up5` / `pool5` 改成新 UP 五星英雄名；`up4` / `pool4` 改成新四星 UP；
   - `name`、`bannerImage`、`rulesText` 按需改；`version` 末尾数字 +1；
   - 想让这期**独立保底**：把 `pityGroup` 改成新值（如 `character-limited-2026-12`）；想**继承上期保底**：保持 `character-limited` 不变。
3. 拉到网页底部点 **Commit changes**（直接提交到 `main`）。
4. 等 1~5 分钟（Raw/Pages 缓存），玩家下次打开祈愿或点「刷新卡池」就会看到新 UP。
5. 旧内容可复制到 `archive/2026-12-17.json` 留档（可选）。

> 同时开多个限定池：在 `pools` 数组里放多个 `type: "character-limited"` 对象即可（用不同 `id` 与 `pityGroup` 区分保底是否独立）。

## 5. 保底与历史约定（卡端实现，作者已确认）

- **限定角色池默认跨期继承**：保持 `pityGroup: "character-limited"`，小保底 90 / 大保底 180 跨期限定池继承；想要某期独立就换新组名。
- **专武定轨继承**：`defaults.weapon.fateCarry = true`，同武器池组（`weapon-standard`）内定轨与定轨点跨期继承。
- 保底按 `pityGroup` 存：`星辉祈愿.卡池保底[groupId] = { 小保底, 大保底, 四星保底, 定轨, 定轨点 }`；老字段（`常驻池保底/限定池保底/限定池大保底/专武池保底/专武池大保底/专武池定轨`）自动迁移到默认组。
- 抽卡记录保留 `poolId / poolName` 快照（换池后旧记录仍可辨认）；换池不回溯。
- 卡端在祈愿页显示「当期卡池版本 / 更新时间」与「刷新卡池」按钮。

## 6. 作者已确认与待补

**已确认（2026-12-17）**
1. 限定角色池跨期继承保底；专武定轨继承。
2. `pools.json` 允许顶层 `heroes` / `weapons` 直接附带新英雄/武器定义（带 schema 校验与预算夹取），**只更新卡池不用改卡**。
3. GitHub 仓库：`https://github.com/torionsgeofa-source/foronly`（公开），卡池配置放在子目录 `qiyuan-banners/`；主拉取地址：`https://raw.githubusercontent.com/torionsgeofa-source/foronly/main/qiyuan-banners/pools.json`。

**待补**
1. 第一期限定池（平行世界「阿尔嘉·米奈希尔」：2 限定五星 + 4 限定四星）的池名、双五星同池 UP 权重/是否拆池、4★ 权重。
2. 6 名角色的完整档案/技能/专武/立绘（见 `卡片/formal-heroes/drafts/banner-01-阿尔嘉.md` 与 `examples/banner-01-arthas.example.json` 骨架，详细档案待作者提供）。
3. 正式发布时间与 `pools.json` 当期内容（第一期限定池角色档案/技能/立绘补齐后写入）。
