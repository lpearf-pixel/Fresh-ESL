# 当前路线图

G0 研究与文档阶段。阶段变更需人工批准。研究状态见[总表](research/RESEARCH-STATUS.md)，阶段条件见[验收](ACCEPTANCE.md)。

| 阶段 | 范围 | 状态 |
|---|---|---|
| G0 | 型号、合法接口、协议、许可、采购预算、实验设计 | 进行中 |
| G1 | 商品中心、改价审批、价格历史、模拟适配器 | 待批准 |
| G2 | 5–20 个标签真实更新及确认 | 待批准 |
| G3 | 一款联网条码秤 PLU 写入及独立读回 | 待批准 |
| G4 | POS 三端一致性与异常补偿 | 待批准 |
| G5 | 100–500 标签批量、断网恢复、多商户 | 待批准 |
| G6 | 库存、成本、损耗、促销 | 待批准 |
| G7 | 语音录入与 AI 建议，人工审批 | 待批准 |
| G8 | 授权、无线合规、安全、售后 | 商业化门禁 |

## 当前优先级

1. R01–R03 核实大华、顶尖逐型号证书、合法接口、独立读回和 Linux 架构。缺少新证据时保留阻塞原因，继续第 2 项。
2. [M06 同步策略](modules/M06.md) 联合 R04、R07、R08，优先[固定站定时调价 X257–X261](contracts/M07-STORE-SCHEDULE.md)。结合[500 签故障回放 X262–X266](contracts/M07-CUTOVER-500.md)，对照[备用站旁听与首批移交 X267–X271](contracts/M07-STANDBY-RX.md)。衔接[有线预警与货位覆盖 X272–X276](contracts/M07-WIRED-GUARD.md)，衔接[整店故障恢复 X277–X281](contracts/M07-STORE-RECOVERY.md)，续见[八站与冷启动 X282–X286](contracts/M07-COLD-START.md)。核屏对照见[固定相机与人工核屏 X287–X291](contracts/M07-CAMERA-CHECK.md)。续见[标签自检与基站对账 X292–X296](contracts/M07-DISPLAY-SELF-CHECK.md)。已分列[SoluM 板型、刷新电流与价格区 X297–X301](contracts/M07-SOLUM-PRICE-CHECK.md)。续见[无摄像头电学核价 X302–X306](contracts/M07-PIXEL-SENSE.md)。见[分段试片与 29 区复用 X307–X311](contracts/M07-SEGMENT-MUX.md)。见[国产 MCU 与一元核屏预算 X312–X316](contracts/M07-RC-BUDGET.md)。续见[无线主控与差分核点 X317–X321](contracts/M07-WIRELESS-SENSE.md)。续见[CH592 原码与 29 区辨识 X322–X326](contracts/M07-CH592-MATRIX.md)。续见[交点同步与三窗误差 X327–X331](contracts/M07-MUTUAL-RC.md)。见[五窗相位与 ADC 负载 X332–X336](contracts/M07-ADC-PHASE.md)。2026-12-31 已补低阻缩放与五分钟电量反例；续见[带载搜索与出厂校准 X337–X341](contracts/M07-LOADED-FIT.md)。下一轮优先核 0.2 pF 漂移反例、双支路实际负载与四槽节拍、屏厂允许激励、参考失效和 SCB721001 点位、隔离与直连信号、国内替代试片和非成像读头净工时，继续核五分钟发现的电量边界、恢复信道受阻及局部复售成本。
3. [固定采集终端](contracts/M08-COLLECTOR.md)与[主备接管](contracts/M08-TAKEOVER.md)。核逐型号原票、单秤冷启动、授权主机只读导入、16 MiB 器件掉电与四秤共因故障。保留[自研无线](contracts/M07-RADIO.md)与独立兼容路径，按[替换矩阵](REPLACEMENTS.md)验收。
4. 比较人工、半自动、全自动流程，验证同码双摊隔离设计，再做 100/500 签压力场景及旧秤复用成本对照。

## 暂停方向

2026-12-19 起暂停手机终端、直连及广播方向，X238–X256 仅保留历史设计，不作为后续门禁或当前排期。待用户明确恢复。

## 独立长期研究

[M12 税务与票据核对](modules/M12.md) 单独跟踪改革、交易主体与开票对账，先备问题，后续讨论。原 R01–R12 及设备排期不变。

## 维护方式

按优先级更新当前条目，完成项移出队列，研究结论留在对应专项。普通变更由 Git 追溯，阶段切换时保留必要快照。[整理前的完整计划及进展](history/2026-12-G0.md)。
