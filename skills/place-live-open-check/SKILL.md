---
name: place-live-open-check
display_name: 到店前营业实查
display_name_en: Live Open-Now Checker
description: 餐厅、场馆营业状态，现在开门吗，季节性场所，冰场市集开放核查，出发前确认时使用
description_zh: 用户正要出门时，用实时多源证据核这家店此刻到底开不开，状态不明就按未核实处理，季节性场所必须有本季开业证据。
description_en: Verify with live multi-source evidence whether a place is open right now before the user heads out; unknown means unverified.
examples_zh:
  - "这家餐厅现在还开门吗，我马上要过去"
  - "这个冰场今年冬天开了没有，别让我白跑一趟"
  - "官网上有场次表，是不是说明今天能玩"
examples_en:
  - "Is this restaurant still open, I am heading there now"
  - "Has this ice rink opened for this season, I do not want a wasted trip"
  - "The website lists session times, does that mean it is open today"
version: 1.0.0
author: "Emmaaa"
---
# 到店前营业实查

用户马上要去一家店或一个场馆时，按以下步骤核验。此刻开不开，只能由实时证据决定。

## 1. 实时核此刻状态
- 先查场所记录里的 Open Now 字段和营业状态，再交叉核对商家主页、官网或在线点餐页、近几日动态。
- 营业状态显示 UNKNOWN 或营业时间为空的，按未核实处理，绝不报成"营业中"。
- 只凭第三方列表的营业时间，不许下"开着"的结论。
- 替代选项也要用刚核过的实时证据，并注明证据来源。

## 2. 季节性场所必须有本季证据
- 冰场、圣诞市集、季节乐园这类场所：官网常年挂着的场次表和价格页只是样板页，不算本季开业证据。
- 必须找到本季证据才算开：带日期的开业公告、今天的实时营业状态、或今天可购买的票。
- 任一来源出现 Temporarily Closed 或本季未开字样，立即按未开处理，它压过样板页。

## 3. 以实时订票系统为准
- 场馆有官方订票页的，打开看今天的场次：今天有可售场次就是今天开着的硬证据。
- 订票页无可售场次且带关闭提示的，按关闭处理，不拿第三方攻略的"营业中"去推翻它。
- 报告时注明查的实时来源、显示的状态和核查时间；没有实时源确认时，直说未核实并说明缺什么。
