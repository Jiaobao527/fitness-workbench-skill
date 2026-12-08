---
name: fitness-workbench
description: 部署和运营一个「减脂健身工作台」（WorkBuddy 资料库托管页面 + 4 张云表）：一键搭建页面与身体/训练/饮食/习惯四张数据表、绑定并发布，之后日常记录饮食/训练/睡眠/体重数据、估算营养与热量消耗、给出当日热量与蛋白缺口建议。触发场景：用户要建健身/减脂/体重追踪工作台或看板、记饮食或训练、上报手环/体脂秤/体重 App 截图、调整训练计划、问今天还差多少热量或蛋白。
---

# 减脂健身工作台

一个基于 WorkBuddy 资料库的减脂追踪工作台：单页 HTML 看板 + 4 张云表，记录身体指标、训练、饮食、习惯（睡眠/步数/饮水），离线内置食物营养库，支持一句话记饮食、按日估算营养与热量缺口。

本 skill 有两个职责：

1. **部署**：把 `page/fat-loss-tracker.html` 模板 + `schema/tables.json` 的 4 张表，部署成用户自己的资料库页面并发布。
2. **运营**：日常把用户口头/截图上报的数据写入 4 张表，复核算账，给当日缺口与趋势建议。

## 目录

```
SKILL.md                        # 本文件
page/fat-loss-tracker.html      # 页面模板（表 ID 用占位符，部署时替换）
schema/tables.json              # 4 张表的字段定义（建表 schema）
references/data-conventions.md  # 数据口径（必读）
references/food-nutrition.md    # 通用食物营养库（45 项）
```

## 依赖

部署与写表依赖 WorkBuddy 内置的 **library** skill（资料库）：它提供建表、导入页面、绑表、写记录、发布的脚本与 token 获取。**开始部署前先用 Skill 工具加载 library**，按它的 SKILL.md 取到运行环境（`CODEBUDDY_PLUGIN_ROOT`、token）。

## 一、首次部署

按顺序执行，每步失败即停并定位，不要跳步。

### 1. 取凭证

按 library SKILL.md 取 open platform token（客户端模式用 `connect_open_platform`；沙箱模式由 auth-proxy 注入）。token 30 分钟过期，NETWORK_ERROR 先换票。

### 2. 建 4 张表

读 `schema/tables.json`，对 `tables[]` 里每张表调用 library 的建表脚本，`--schema` 传对应 `schema` 对象的 JSON：

```bash
python3 "${CODEBUDDY_PLUGIN_ROOT}/skills/library/database/create_database.py" \
  --token-stdin --schema '<该表的 schema JSON>'
```

返回 `{"database_id": "...", ...}`，记录 4 个真实 ID 与占位符的映射：

| 占位符 | 表 | 真实 ID |
|---|---|---|
| `__FIT_DB_BODY__` | 身体记录 | （记录） |
| `__FIT_DB_WORKOUT__` | 训练计划 | （记录） |
| `__FIT_DB_MEAL__` | 饮食记录 | （记录） |
| `__FIT_DB_HABIT__` | 习惯打卡 | （记录） |

**字段名与类型必须与 tables.json 完全一致**，不要增删改。两张表的「日期」是 text（身体/训练），两张是 date（饮食/习惯），写错类型会静默写空值。

### 3. 把页面模板的表 ID 替换成真实 ID

用 library 的重映射脚本（纯本地，无 token），把占位符换成真实 ID：

```bash
python3 "${CODEBUDDY_PLUGIN_ROOT}/skills/library/page/remap_database_ids.py" \
  --html "<本 skill 路径>/page/fat-loss-tracker.html" \
  --mapping '{"__FIT_DB_BODY__":"<身体ID>","__FIT_DB_WORKOUT__":"<训练ID>","__FIT_DB_MEAL__":"<饮食ID>","__FIT_DB_HABIT__":"<习惯ID>"}'
```

脚本会校验替换后无占位符残留、每个新 ID 出现次数正确。成功后模板就地覆盖。

### 4. 导入页面

```bash
python3 "${CODEBUDDY_PLUGIN_ROOT}/skills/library/page/import_html.py" \
  --token-stdin "<本 skill 路径>/page/fat-loss-tracker.html" \
  --file-name "减脂健身工作台.html"
```

返回 `node_block_id`（页面节点 ID）与 `url`。

### 5. 绑定 4 张表到页面

对每张表执行（`--page-id` 用上一步的 node_block_id）：

```bash
python3 "${CODEBUDDY_PLUGIN_ROOT}/skills/library/page/page_database_relation.py" \
  --token-stdin --action link --page-id "<page_id>" --database-id "<db_id>"
```

### 6. 发布（用户要求才做）

```bash
python3 "${CODEBUDDY_PLUGIN_ROOT}/skills/library/page/publish_page.py" \
  --token-stdin --node-id "<page_id>"
```

完成后把页面短链呈现给用户，并提示用户在页面「设置」里填自己的身高/体重/年龄/目标体重，驱动缺口计算。

## 二、日常使用

用户在页面上手填，或把数据发到对话里让 agent 记。agent 记数据的标准流程：

1. **取凭证**（同部署 §1）。
2. **先查后写**：写入前先查该日期是否已有记录，页面会自动推送手填数据，不查会双写。查询必须用 `--start-cursor` 循环翻页到 `has_more:false`（服务端单页上限 50 条）。
3. **联网核对营养**：具体菜品/品牌先搜，家常菜按食材拆解 + 用油上浮，备注写依据与误差。见 `references/data-conventions.md` 与 `references/food-nutrition.md`。
4. **写入**：用 library 的 `batch_add_database_records.py`（新增）/ `batch_update_database_records.py`（改日期、补备注）。字段类型见 `references/data-conventions.md`。
5. **复核算账**：重新查询 → 按日汇总 kcal/蛋白/碳水/脂肪 → 算脂肪供能占比、蛋白达成率、当日缺口。
6. **给建议**：缺口 + 蛋白缺口两个数一起给；指出高钠/面食日/卤味等隐患（判定结论见 `references/data-conventions.md`）。
7. **写日志**：把当天记录与结论写入项目 `.workbuddy/memory/YYYY-MM-DD.md`。

记录前先读 `references/data-conventions.md`，里面的字段类型、归类口径、TDEE 公式、判定结论是硬约束，不要凭记忆写。

## 三、坑（必读）

- 两张 text 日期表 vs 两张 date 日期表，写错类型静默失败。
- 页面会主动推送手填记录 → 不查就写会双写。
- 查询单页上限 50 条，不翻页会误判「近一月无记录」。
- 宏量与热量必须自洽（P×4 + C×4 + F×9 ≈ kcal），差 >10% 回去查。
- 顺延/调整训练日期时先改后一条再改前一条，避免同一天两条。
