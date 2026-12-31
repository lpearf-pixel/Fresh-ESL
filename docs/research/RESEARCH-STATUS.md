# R01–R12 总研究验收清单
当前优先级见[路线图](../ROADMAP.md)。研究编号独立于 RISKS 风险编号。NOT_STARTED 未专项研究；IN_PROGRESS 部分研究；DOC_COMPLETE 文档方案及验收设计完成；BLOCKED 外部依赖阻塞；VERIFIED 实际证据满足全部完成条件。DOC_COMPLETE 不等于 G0/G8 通过；所有硬件均未实测。
| 研究 | 状态 | 完成条件 | 证据/依赖/下一步 |
|---|---|---|---|
| R01 大华 | BLOCKED | 合法SDK、型号、写入/独立读回、报价与台架 | [R01](R01-DAHUA.md)；厂商授权及样品，核[TM-F6（8）订单号生成时点](../contracts/M08-TAKEOVER.md) |
| R02 顶尖 | BLOCKED | 同上，型号与固件矩阵 | [R02](R02-ACLAS.md)；正式包及授权，核[LINK69 重读及原票映射](../contracts/M08-TAKEOVER.md) |
| R03 Linux | BLOCKED | CPU/ABI、合法CLI、独立读回实测 | [R03](R03-LINUX-SDK.md)、[终端分流](../contracts/M08-COLLECTOR.md)；正式包，不重复登录门禁 |
| R04 SoluM | DOC_COMPLETE | 具体板型、屏驱、固件/AP及样品验收 | [R04](R04-SOLUM.md)；[2026-12-17 逐签拒旧和屏显](../contracts/M07-TAG-COMMIT.md)，[M3 签到与存储](../contracts/M07-TAG-REPORT.md)，[双路线复用](../contracts/M07-RADIO.md)、[维护核屏](../contracts/M07-MAINTENANCE-VERIFY.md)、[板号与价格核验](../contracts/M07-SOLUM-PRICE-CHECK.md)、[电极感测](../contracts/M07-PIXEL-SENSE.md)、[分段试片](../contracts/M07-SEGMENT-MUX.md)，板型、授权及实测待核 |
| R05 工位 | DOC_COMPLETE | 工位设计、成本、故障矩阵及试产验证 | [R05](R05-FLASH-STATION.md)；节拍/良率/许可待测 |
| R06 一致性 | DOC_COMPLETE | 版本、补偿、断网、结算安全及失败注入 | [R06](R06-PRICE-CONSISTENCY.md)；[核验调度](../contracts/M10-QUEUE.md)、[秤端实价与离线结算](../contracts/M08-SETTLEMENT.md)、[在途称重票](../contracts/M09-TICKET.md)、[固定站定时调价](../contracts/M07-STORE-SCHEDULE.md)，模拟及真实设备待批准 |
| R07 批量 | DOC_COMPLETE | 100/500设备容量、延迟、确认率与恢复 | [R07](R07-BATCH-RELIABILITY.md)；[单主控](../contracts/M07-C6-POE.md)及[中配恢复](../contracts/M07-STANDARD.md)、[选主与追赶](../contracts/M07-COORDINATION.md)、[门店自治](../contracts/M07-LOCAL.md)及[2026-12-17 批量认领](../contracts/M07-ONBOARD.md)及[营业中扩容](../contracts/M07-ADMISSION.md)、[换站恢复](../contracts/M07-RETIRE.md)、[分区接管](../contracts/M07-FAILOVER.md)、[百签挑战](../contracts/M07-FAST-FAILOVER.md)、[营业中接管](../contracts/M07-CUTOVER-500.md)、[备用站旁听](../contracts/M07-STANDBY-RX.md)、[货位覆盖](../contracts/M07-WIRED-GUARD.md)、[整店恢复](../contracts/M07-STORE-RECOVERY.md)、[长断电冷启动](../contracts/M07-COLD-START.md)、[手机批量广播](../contracts/M07-PHONE-BROADCAST.md)，待授权实测 |
| R08 功耗 | DOC_COMPLETE | 电池负载、刷新/休眠、环境与寿命模型 | [R08](R08-POWER-LIFETIME.md)；[M3 唤醒](../contracts/M07-WAKE.md)及[2026-12-17 同步监听](../contracts/M07-PAWR.md)、[轮换电荷](../contracts/M07-FAILOVER.md)、[备用监听](../contracts/M07-FAST-FAILOVER.md)、[2026-12-18 漂移预算](../contracts/M07-RENDEZVOUS.md)、[轮值电荷](../contracts/M07-UPLINK.md)、[逐签覆盖](../contracts/M07-COVERAGE.md)、[寿命门槛](../contracts/M07-POWER-POLICY.md)、[末位更新](../contracts/M07-DIGIT-ENERGY.md)、[500 签校时](../contracts/M07-STORE-SCHEDULE.md)，样品及电流数据待授权实测 |
| R09 许可 | DOC_COMPLETE | 逐版本组件许可及合法商用路径 | [R09](R09-COMMERCIAL-LICENSE.md)；[2026-12-17 自研替换矩阵](../REPLACEMENTS.md)，书面授权、版本及独立替换待核 |
| R10 合规 | DOC_COMPLETE | 中国无线/计量/明码标价适用性及门禁 | [R10](R10-CHINA-COMPLIANCE.md)；2026-12-11核心门禁完成，具体型号、地方及其他义务待核验 |
| R11 竞品 | DOC_COMPLETE | 官方功能证据、开源许可及差异化 | [R11](R11-COMPETITIVE-LANDSCAPE.md)；[2026-12-17 三档与商用功能对照](../contracts/M07-TIERS.md)，授权接口、报价及实测待核验 |
| R12 商业 | DOC_COMPLETE | 真实报价、TCO、利润敏感性及服务成本 | [R12](R12-BUSINESS-TCO.md)、[旧秤改造](../contracts/M08-RETROFIT.md)、[多签核屏](../COST.md)；2026-12-13模型与验收设计完成，真实报价、回款及服务数据待办 |

每轮更新日期、证据及状态；阻塞不停止独立研究；未获用户批准不采购、不开发、不实测。


## 历史复核

2026-12-14 复核：R10新增一般过渡期与冀浙闽试点证据，状态DOC_COMPLETE不变；R01/R02/R03仍BLOCKED（正式SDK、许可、型号证书、读回及架构），下一步查新规型号与合法接口；R12复用秤成本假设需按型号重算，仍DOC_COMPLETE。其余状态不变，9/12文档完成、0/12 VERIFIED。
