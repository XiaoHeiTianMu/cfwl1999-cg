# 《重返未来：1999》MVU 角色卡 · 图床分类与命名规范

本仓库用于存放 《重返未来：1999》SillyTavern MVU 角色卡的全部前端与剧情静态/动态素材，并通过 **jsDelivr** 向酒馆提供全球 CDN 加速加载。

- **jsDelivr 固定根前缀**：`https://cdn.jsdelivr.net/gh/XiaoHeiTianMu/cfwl1999-cg@main`
- **完整拼接示例**：`https://cdn.jsdelivr.net/gh/XiaoHeiTianMu/cfwl1999-cg@main/assets/cgs_webp/prologue/00_01_%E8%BF%9C%E5%A4%84%E7%9A%84%E8%80%81%E9%BC%A0.webp`
- **体积硬上限**：jsDelivr 对单文件限制在 **20 MB 以内**；同时为了保证手机与海外网络秒开，所有剧情背景、CG、角色立绘统一转为 **WebP**，动态壁纸统一转为 **MP4（H.264 静音循环）**，禁止上传动辄几 MB 的原尺寸 `.png` 剧情背景或 CG。

---

## 一、目录分类一览（严格按 `assets/` 原相对路径对应）

| 目录路径 | 用途说明 | 命名格式与示例 | 推荐体积/规格 |
| :--- | :--- | :--- | :--- |
| `assets/story_bg_webp/<章节>/` | 剧情舞台背景图 | `Cg-<英文或拼音场景名>.webp`<br>例：`prologue/Cg-hean.webp`、`chapter1/Cg-jiaoshulin_zao.webp`、`chapter2/Cg-hotel.webp` | WebP（推荐质量 `82~88`，单张 `< 150 KB`） |
| `assets/cgs_webp/<章节>/` | 剧情定格 CG 图版 | `<两位数章节号>_<两位数序号>_<中文标题>.webp`<br>例：`prologue/00_01_远处的老鼠.webp`、`chapter1/01_21_抉择.webp`、`chapter2/02_01_标题.webp` | WebP（单张 `< 120 KB`，编号必须与 `section-scenes.json` 中 `cgCatalog` 的 `id` 完全一致） |
| `assets/characters/` | 角色图鉴与剧情舞台通用透明底立绘 | `<角色英文ID>.webp`（全小写+下划线）<br>例：`vertin.webp`、`sonetto.webp`、`druvis_iii.webp` | 透明背景 WebP（竖幅高清，`<= 300 KB`） |
| `assets/characters/skins/` | 角色皮肤全幅展品卡立绘 | `<角色英文ID>_skin<序号>.webp`<br>例：`sonetto_skin1.webp`、`druvis_iii_skin2.webp` | WebP（含背景完整插画，仅在角色图鉴展品卡显示，`< 400 KB`） |
| `assets/characters/skins_cutout/` | 角色皮肤剧情舞台透明抠图 | `<角色英文ID>_skin<序号>.webp`<br>例：`sonetto_skin1.webp`、`regulus_skin1.webp` | **透明背景 PNG/WebP 抠图**（只有放入此目录且登记到 `skins-manifest.json` 的 `storyPortrait`，皮肤才能直接上舞台替换） |
| `assets/characters/items/` | 角色随身单品与衣着拆分单品图标 | 原皮单品：`<角色英文ID>_item_<两位序号>.webp`<br>皮肤单品：`<角色英文ID>_garment_<两位序号>.webp` | 方形小图标 WebP（`< 50 KB`） |
| `assets/ui/official/` | 复古手提箱 UI 装饰件、章节封面与图标 | `<类别>_<名称>.png` 或 `.webp`<br>例：`cover_chapter1.png`、`logo_reverse1999.png` | PNG（需极细无损透明边缘时）或 WebP |
| `assets/ui/currency/` | 货币与抽卡资源图标 | `<英文名>_<中文名>.webp`<br>例：`clear_drop_纯雨滴.webp`、`unilog_独一律.webp` | 透明背景 WebP（`< 30 KB`） |
| `assets/ui/backgrounds/` | 首页手提箱静态背景图与旧海报 | `suitcase_<状态>_<中文说明>.webp`<br>例：`suitcase_day_箱中庭院日间.webp`、`suitcase_rainy_箱中庭院雨天.webp` | WebP（`< 1.5 MB`） |
| `assets/ui/backgrounds/wallpapers/` | **首页动态壁纸（MP4 + 静态首帧海报）** | 每个壁纸一组 4 个文件：<br>`<壁纸ID>_1080p.mp4`（高画质）<br>`<壁纸ID>_720p.mp4`（桌面默认）<br>`<壁纸ID>_480p.mp4`（移动端省流）<br>`<壁纸ID>_poster.webp`（首帧静态垫图） | **必须无音轨（`-an`）+ 快速起播（`-movflags +faststart`）**，单个 MP4 建议 `<= 5 MB`（严禁超过 jsDelivr 的 `20 MB` 单文件上限） |

---

## 二、后续版本（第二章及以后）扩充命名模板

1. **新增第二章《夜色温柔》或后续章节时**：
   - 剧情背景放进 `assets/story_bg_webp/chapter2/Cg-<scene_slug>.webp`（第三章用 `chapter3/`，以此类推）。
   - 剧情 CG 放进 `assets/cgs_webp/chapter2/02_01_<中文标题>.webp`（章节号两位 `02`、`03`…，序号两位 `01`、`02`…；**不要使用空格或 `# ? %` 等特殊符号**）。
2. **新增可收集角色或新皮肤时**：
   - 角色基础透明立绘：`assets/characters/<char_id>.webp`（如 `picrasma.webp`、`an_an_lee.webp`，全部小写字母与下划线）。
   - 皮肤全幅插画：`assets/characters/skins/<char_id>_skin1.webp`。
   - 若同时抠好透明背景用于剧情对话舞台：`assets/characters/skins_cutout/<char_id>_skin1.webp`。
   - 对应随身单品图标：`assets/characters/items/<char_id>_item_01.webp` ～ `_03.webp`；衣着拆解单品：`assets/characters/items/<char_id>_garment_01.webp` ～ `_NN.webp`。
3. **新增首页动态壁纸时**：
   - 压制三档分辨率静音 MP4 + 1 张 WebP 首帧封面，按统一前缀放进 `assets/ui/backgrounds/wallpapers/`：
     - `<wall_id>_1080p.mp4` / `<wall_id>_720p.mp4` / `<wall_id>_480p.mp4` / `<wall_id>_poster.webp`。

---

## 三、严禁上传到本图床仓库的文件（本地备份即可）

- `assets/story_bg/**/*.png` 与 `assets/cgs/**/*.png`：未压缩大体积 PNG 原图（合计超过 `140 MB`，仅供本地备份或再转码，实际前端已全部切到 `_webp` 目录）。
- `assets/ui/backgrounds/suitcase_lobby_live.mp4`：未分档的巨型原始视频母片（已拆分进 `wallpapers/suitcase_lobby_*.mp4`）。
- 若未来新增 `audio/`（语音/BGM），单个文件也务必控制在 `20 MB` 以内再传。
