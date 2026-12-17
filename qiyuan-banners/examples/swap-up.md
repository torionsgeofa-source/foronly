# 换当期 UP 卡池示例（作者操作）

## 情况 A：只换限定池 UP 英雄（保底跨期继承）

把 `pools.json` → `pools[1]`（`id: "limited-current"`）改成：

```json
{
  "id": "limited-current",
  "type": "character-limited",
  "name": "限定祈愿 · 冰冠之誓",
  "subtitle": "限定角色池",
  "pityGroup": "character-limited",
  "up5": ["<新 UP 五星英雄>"],
  "up4": ["布洛克·石盾", "艾莉娅·晨星"],
  "pool5": ["<新 UP 五星英雄>"],
  "pool4": ["布洛克·石盾", "艾莉娅·晨星"],
  "pool3": [],
  "rulesText": "限定角色池：90 抽小保底、180 抽大保底；保底跨期继承。",
  "bannerImage": "https://cdn.jsdelivr.net/gh/OWNER/qiyuan-art@v0.1.0/export/ui/banner_icecrown.webp",
  "theme": "crimson"
}
```

并把顶部 `"version": "2026-12-17-02"` 递增，然后网页上 Commit 到 `main`。

- `pityGroup` 保持 `"character-limited"` → 玩家的限定池保底（小保底/大保底）继续累计。
- 想这期独立保底 → 把 `pityGroup` 改成 `"character-limited-icecrown"`（新组从 0 开始）。

## 情况 B：同时开两个限定池

`pools` 数组里保留两个 `type: "character-limited"` 对象，用不同 `id`；`pityGroup` 相同则共享保底，不同则各自独立。

## 情况 C：换专武池 UP

改 `weapon-current` 的 `up5` / `up4` / `fateList`（武器必须在卡内已有定义），换 `bannerImage` / `rulesText` 即可。

## 提交后

- 玩家进入游戏 / 打开祈愿 / 点「刷新卡池」会拉取最新 `pools.json`（Raw/Pages 缓存约 1~5 分钟）。
- 断网或拉取失败时使用上一次缓存/卡内默认常驻+专武池，不影响游玩。
