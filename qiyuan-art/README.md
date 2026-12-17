# 祈愿纪元 · 美术资源（foronly/qiyuan-art）

CDN base：`https://cdn.jsdelivr.net/gh/torionsgeofa-source/foronly@main/qiyuan-art/export/`

- `export/manifest.json`：卡端唯一入口（英雄键名→id/星级/原力/资源路径 + VFX/UI 槽位）。
- `export/heroes/<id>/`：`avatar.webp`（头像 256~512）、`portrait.webp`（立绘 1024×1400 透明底）、`card.webp`（抽卡卡面 800×1200）、`cutin.webp`（1280×640 横幅）、`skill.webp`（技能/战斗序列帧，可选）。
- `export/placeholders/`：占位 SVG。
- 路径为空或加载失败时卡端自动回退 FontAwesome 图标 + 主题色 + 程序化特效。
