# 天命何归 | China Reborn

**天命何归：开局建立明唐汉宋/中华民国 | China Reborn: Start as Ming, Tang, Han or the ROC**

A Victoria 3 mod (game version 1.15.x, mod version 0.1.6). If you play as China, a popup at the start of the game lets you keep the Qing, found the Republic of China, or restore one of eight Han dynasties.

一个《维多利亚3》模组（游戏版本 1.15.x，模组版本 0.1.6）。玩家扮演中国时，开局弹出事件，可选择保留大清、建立中华民国，或复立八个汉族王朝之一。

- **Steam Workshop 创意工坊:** [https://steamcommunity.com/sharedfiles/filedetails/?id=3849985398](https://steamcommunity.com/sharedfiles/filedetails/?id=3849985398)
- Mod id: `tianminghegui`. Every key, file and variable uses the prefix `tmhg_`.

---

## 功能 Features

### 1. 开局选择 Start-of-game choice (`tmhg_start.1`, `tmhg_start.2`)
Only a **player-controlled** China gets the popup. An AI-run China always stays Qing.

| Path 路线 | Ruler surname 国姓 | Primary cultures 主体文化 |
|---|---|---|
| 大清 Qing | (unchanged 爱新觉罗) | Manchu + Han (vanilla) |
| 中华民国 ROC | (president, Intelligentsia) | Han, Manchu, Mongol, Uyghur (回), Tibetan — 五族共和 |
| 秦 Qin | 嬴 | Han |
| 汉 Han | 刘 | Han |
| 晋 Jin | 司马 | Han |
| 隋 Sui | 杨 | Han |
| 唐 Tang | 李 | Han (+ Multicultural law) |
| 宋 Song | 赵 | Han |
| 明 Ming | 朱 | Han |
| 顺 Shun | 李 (Rural Folk, land reformer) | Han |

The base game has no Hui culture, so 回 uses the Uyghur culture.

### 2. 每条路线的内容 What each path gets
- **New ruler and heir** with the dynasty surname. The ROC gets a president and no heir.
- **Laws.** Dynasties: tenant farmers + national supremacy, plus signature laws (Qin outlawed dissent, Ming secret police, Shun peasant proprietorship, etc.). Tang: multicultural + free trade. Han and Song: mercantilism. ROC: presidential republic, census voting, multicultural, interventionism, protectionism, public schools, professional army and more.
- **10-year founding buff** unique to each path (`common/static_modifiers/tmhg_modifiers.txt`).
- **Country name** (大明, 大唐, 中华民国 …), **map color** and **flag** (calligraphy flags for the dynasties; the ROC uses the five-color flag).

### 3. 整合边疆 Frontier popup (`tmhg_start.3`, v0.1.5)
After any path, a second popup offers to annex **Tibet** (西藏, a Qing vassal), **Sakhalin's native tribes** (鄂温克、阿伊努、乌尔塔 — not the Japanese or Russian parts), both, or neither.

### 4. 爱新觉罗流亡 Aisin-Gioro exile (v0.1.3–v0.1.4)
If you leave the Qing, the six Aisin-Gioro characters are exiled at once and again every month, so none of them can become ruler, heir or president. The ROC keeps the president the mod creates (`keep_current_ruler_var`).

### 5. 与原版的衔接 Base-game compatibility
- 脆弱的统一 (warlord China) and 清朝的覆灭 are pre-set so a new China isn't punished on day one.
- 义和团运动 (Boxer Rebellion) still happens for the Qing but never for a restored China (v0.1.6).

### 6. 语言 Languages
Simplified Chinese and English, plus machine-assisted Japanese, Korean, Russian, German, French, Spanish, Brazilian Portuguese, Polish and Turkish. Corrections are welcome.

---

## 文件 Files

| Path | What it does |
|---|---|
| `events/tmhg_start_events.txt` | The three start popups |
| `common/on_actions/tmhg_on_actions.txt` | Fires the popup at game start; monthly Aisin-Gioro exile check |
| `common/scripted_effects/tmhg_effects.txt` | Cultures, laws, rulers, heirs, exile, frontier annexation |
| `common/scripted_triggers/tmhg_triggers.txt` | Conditions for the frontier options |
| `common/static_modifiers/tmhg_modifiers.txt` | Founding buffs |
| `common/named_colors/tmhg_colors.txt` | Dynasty map colors |
| `common/coat_of_arms/coat_of_arms/tmhg_coa.txt` + `gfx/coat_of_arms/textured_emblems/te_tmhg_*.dds` | Dynasty flags |
| `localization/<language>/tmhg_l_<language>.yml` | Text in 11 languages |
| `.metadata/metadata.json` | Name, version, Workshop tags |

### 覆盖原版的文件 Base-game file overrides
These files replace the base-game file of the same name, so they **must be re-copied from the game and re-patched whenever a game update changes the original**. Each one marks the mod's changes with `tmhg`.

- `common/dynamic_country_names/00_dynamic_country_names.txt` — dynasty and ROC names
- `common/dynamic_country_map_colors/00_default.txt` — dynasty map colors
- `common/flag_definitions/00_flag_definitions.txt` — dynasty flags
- `common/journal_entries/00_boxer_rebellion.txt` — hides 义和团运动 for a restored China

Because of these overrides, other mods that change the same files will conflict.

---

## 开发与测试 Development and testing
- Install: put this folder in `Documents/Paradox Interactive/Victoria 3/mod/` and enable it in a launcher playset.
- When testing local edits, enable the **local** copy, not the Workshop copy.
- Useful console commands: `event tmhg_start.1`, `research_technology pan-nationalism`.
- Check `Documents/Paradox Interactive/Victoria 3/logs/error.log` for lines containing `tmhg`.
- Release: bump `version` in `.metadata/metadata.json`, then upload from the launcher (Mods → Upload). Steam keeps only the latest upload, so tag or zip each release.

## 版本历史 Changelog
- **0.1.6** — ROC: all five 五族共和 cultures primary + multicultural law; 义和团运动 only for the Qing.
- **0.1.5** — 整合边疆 popup (Tibet / Sakhalin's native tribes).
- **0.1.4** — ROC president no longer replaced; monthly Aisin-Gioro exile.
- **0.1.3** — Dynasty heirs get the dynasty surname; Aisin-Gioro exiled.
- **0.1.2** — Nine more languages.
- **0.1.1** — Signature laws per dynasty; ROC law set.
- **0.1.0** — First Workshop release.
