---
name: transport-weekday-service-check
display_name: 班次日期防坐错
display_name_en: Weekday Service Checker
description: 火车、巴士、轮渡班次核查，只在周末开，只在工作日开，指定日期有没有车时使用
description_zh: 推荐班次前先在运营方实时结果里查准出行那一天，核对星期与服务规律，路线存在不等于那天有车。
description_en: Check the operator's live results for the exact travel date and weekday before recommending a train, bus or ferry service.
examples_zh:
  - "这班车我出行那天到底开不开，好像只在周末运行"
  - "时刻表上有这班轮渡，周四那天有吗"
  - "帮我核一下这趟火车在节假日照常开吗"
examples_en:
  - "Does this service actually run on my travel date, I think it is weekends only"
  - "The timetable lists this ferry, does it run on Thursday"
  - "Check whether this train runs as usual on the holiday"
version: 1.0.0
author: "Emmaaa"
---
# 班次日期防坐错

推荐火车、巴士或轮渡班次之前，按以下步骤核验。路线在时刻表上存在，不等于出行那天有车。

## 1. 按确切日期查运营方实时结果
- 先在运营方（承运公司官网/官方渠道）的实时查询里输入确切出行日期再推荐，不拿路线级时刻表、二手平台快照或其他日期看到的班次充数。
- 核对结果页显示的星期与出行日期的星期是否一致，对不上即按该班次当天不开处理。
- 只在周末开、只在工作日开、隔日开等有规律的班次，出行日落在规律之外即按不开处理，哪怕路线本身存在。
- 推荐时注明运营方来源和核查日期，让后来人能重复核查。

## 2. 报告口径
- 报告时把班次号、出发时间和确切日期、星期写在一起，并说明运营方实时查询显示该日期有此班次。
- 运营方实时查询查不到时，结论写"未核实"，替代选项必须用同样方法刚查过。
- 后来发现班次那天不开的，当天更正推荐，不许在后续消息里重复旧班次。
- 运营方网站打不开时，请用户提供该日期查询结果的截图，不拿二手快照下结论。
