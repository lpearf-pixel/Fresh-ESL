# M07 SoluM 候选固件的本地数字、断电记录与结果回传

2026-12-17 · G0 固定源码复核与纸面预算。[M07](../modules/M07.md) · [型号证据](../research/R04-SOLUM.md) · [拒旧及屏显](M07-TAG-COMMIT.md) · [日耗](../research/R08-POWER-LIFETIME.md)

仅讨论 OEPL Newton M3 nRF52811、共享标签库和 C6/S3 候选路径。各仓库提交独立，尚未证实同一构建、原厂固件兼容或用户样品型号。不得把源码分支视为已启用能力。

## 数字字库与屏驱

[共享字库读取](https://github.com/OpenEPaperLink/Shared_Tag_CPP_Libraries/blob/e2ccf5b7df979917f8e39a0743d9655cb09c5bec/drawing.cpp#L877-L924) 支持从字体、字形索引和位图取得字宽，字符超范围可返回零。不能据此认定 0–9、小数点或固定字距齐全。M05 先对每个字形检查存在性、字距、边界、颜色及文件摘要，对 90 种不同数字间的有向替换逐一与整图比较。小数点、单位、价格框外区域单独比对。缺字或字库升级导致基线变化时停止局部替换，不能静默跳过字符。

优先验证 B 完整定点价格与静态单位模板，字库正确也需独立证明金额解码、身份和拒旧。D 只作同帧对照。[M3 构建目标](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/blob/0f2452f90173524b6bb94d4c06f09bc7971e174b/tag_fw/platformio.ini#L19-L27) 的名称不能替代屏驱识别。仅 R04 已列 0x15 候选按 A1 试验，红层变化、覆盖图标、复位后基线不可信时回到已验证整刷。其他屏驱需重新核准。

## 为什么下一次醒来未必能报告结果

[标签请求](https://github.com/OpenEPaperLink/Shared_Tag_CPP_Libraries/blob/e2ccf5b7df979917f8e39a0743d9655cb09c5bec/oepl-protocol.cpp#L133-L173) 区分短请求和完整请求。[C6 接收](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ARM_Tag_FW/OpenEPaperLink_esp32_C6_AP/main/main.c#L973-L1008) 对完整请求判断长度 28 或 40，对短请求判断 18 并补零。这是该接收路径的长度值，不是可自由填充的字节数。[请求定义](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/oepl-proto.h#L74-L98) 的尾部另有 BLE 主机用途，[V2 结构](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/oepl-radio-v2.h#L208-L220) 固定了请求字段长度。禁止直接加长旧包、把补零解释成刷新成功或借用保留位。

[计数条件](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/blob/0f2452f90173524b6bb94d4c06f09bc7971e174b/tag_fw/src/main.cpp#L120-L130) 配合[参数](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/blob/0f2452f90173524b6bb94d4c06f09bc7971e174b/tag_fw/include/powermgt.h#L51-L63) 使用严格大于 300 的条件，另有唤醒原因等例外。[成功完整请求后清零](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/blob/0f2452f90173524b6bb94d4c06f09bc7971e174b/tag_fw/src/main.cpp#L179-L205)，再按[本地估计值累加，实际睡眠可由 AP 覆盖](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/blob/0f2452f90173524b6bb94d4c06f09bc7971e174b/tag_fw/src/main.cpp#L209-L260)。AP 值高位为 1 时低 15 位按秒，否则按分钟，零值可走本地算法；传输失败也可能恢复本地算法。

假设成功完整签到后本地估值持续 30 秒，AP 每轮指定睡眠 120 秒，无其他触发或失败。计数至 300 仍不满足，330 才满足，约 11 次睡眠即 1320 秒（22 分钟）后才再次完整签到。若实际每轮睡 30 秒则约 330 秒。均未计运行时间。此例用于复现计数差异，不代表现场周期。M06 按实际观测估计下次可报告机会；临近开市提前一个可达窗口下调睡眠，未确认切换时仍用原周期估计。闭店延长前检查未决动作和促销截止。

## 回传路径与证据丢失

| 路径 | 适用条件和成本 |
|---|---|
| 兼容路径 | 保持原签到，XFC 仅记协议观察，无端侧结果时独立核验。无需改固件 |
| 同一次唤醒内增加回传帧 | [示例分支](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/blob/0f2452f90173524b6bb94d4c06f09bc7971e174b/tag_fw/src/main.cpp#L194-L204) 在短请求前有条件调用回传。只证明有示例入口，未证实构建启用、端到端送达或回传刷屏结果。额外收发和等 ACK 都耗电 |
| 协商新签到格式 | 仅当标签、C6、S3 和中心完整支持时试验。按需在下一个正常唤醒报告，旧端继续旧格式。统计省下的额外帧和增加的包长、丢包与重试 |
| 同轮刷后立即报告 | 仅作紧时限对照，计入重新开无线电、等待和失败成本。无可靠报告能力或赶不上截止时保持暂停并现场核验 |

**条件反例。** [C6 先发无线 ACK 后通知上层](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ARM_Tag_FW/OpenEPaperLink_esp32_C6_AP/main/main.c#L767-L785)，[转发前仅比较最近一个 dataVer](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ARM_Tag_FW/OpenEPaperLink_esp32_C6_AP/main/main.c#L601-L619)，[维护循环会清零](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ARM_Tag_FW/OpenEPaperLink_esp32_C6_AP/main/main.c#L1069-L1079)。若 A、B 两签把同一图像版本连续用作返回版本且中间没有清零，B 可能收到无线 ACK 但事件未上送。若同一签两个阶段用同版本也有同类风险。不能断言现有标签生成相同返回值。反过来，清零后重复事件可能再次上送。另见 [S3 转交](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ESP32_AP-Flasher/src/v2transport.cpp#L640-L653) 与[条件解析](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ESP32_AP-Flasher/src/newproto.cpp#L933-L950)，不能由收到无线 ACK 推定业务持久化。

设计候选按物理签、绑定代次、授权动作、报告阶段、事件号去重。内容版本不作唯一键。保留原始启动代次，重启补报仍引用原事件。分片另记片号，整合后再确认。C07 标明实际驱动模式、结果或超时、复位原因和关联可信度。M04 持久接收后才返回关联业务确认，确认丢失时按原号在后续正常窗口有限补报，不触发第二次绘制。无法传递该确认的旧端不承诺可靠补报。现场屏显仍由 M10 独立核验。

## 断电拒旧及存储预算

[M3 宏定义](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/blob/0f2452f90173524b6bb94d4c06f09bc7971e174b/tag_fw/include/syncedproto.h#L1-L8) 中 PERSISTENTVAR 为空，[共享状态](https://github.com/OpenEPaperLink/Shared_Tag_CPP_Libraries/blob/e2ccf5b7df979917f8e39a0743d9655cb09c5bec/oepl-protocol.cpp#L1-L13) 中的当前版本不能凭变量名认定掉电可恢复。[设置保存](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/blob/0f2452f90173524b6bb94d4c06f09bc7971e174b/tag_fw/src/settings.cpp#L64-L91) 有先擦除、写标志、再写正文的路径，[存储驱动](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/blob/0f2452f90173524b6bb94d4c06f09bc7971e174b/tag_fw/src/eeprom.cpp#L327-L360) 有 4 KiB 擦除分支。未查实芯片、余量和耐久前，不把逐价记录写入设置扇区。

候选用两个独立擦除区轮换追加。先写受理记录正文、校验并最后提交，读回通过才允许启动驱动。驱动终态另记，已受理未终结按画面未知处理。切区先在新区完整保留最高受理序号、绑定、撤销、未决及未确认报告，校验提交后再回收旧区。无法证明最新序号时禁写，不能直接退到旧价。区域不足转人工核查。普通空签到不写，重复事件不逐次擦除。

示例按每区 4096 字节、预留 256 字节、每条 64 字节估算，每区 60 条。若每天 20 次改价、每次两条，全年 14600 条，双区均摊约 122 次擦除/区/年。若另记每次业务确认则约 183 次。未含迁移、撤销、异常和写放大，记录实际尺寸、对齐、擦除单位及寿命均待验证。不能据此承诺使用年限。

## 联测与退出

| 用例 | 复现 | 验收 |
|---|---|---|
| X110 G2 | 90 种换字、缺小数点、零字宽、换字体、不同控制器 | 与完整目标一致，异常拒绝局刷，不能沿用其他屏驱能力 |
| X111 G2 | 短签到补零、两种完整长度、未协商扩展、AP 秒与分钟切换 | 无字段记未知，旧端不误解。记录请求种类、实睡和可回传时刻 |
| X112 G2 | A、B 同版本连续上报、同签分阶段、清零后重复、ACK 后 S3 断电 | 两签分别入账或明确缺证，阶段不吞并，重报不重绘、不重复结算 |
| X113 G2 | 正文、提交标记、驱动、终态、换区各处断电，恢复后旧任务重放 | 受理上界不回退，不确定禁写，未决不报成功，恢复无需空签到写盘 |
| X114 G4 | 促销到期早于下次完整签到、驱动成功但现场错显 | 不按计划签到时间补证，不凭驱动成功复售，记录人工介入和暂停时长 |
| X115 G5 | 同板同温同信号、相同改价轨迹，对照四条回传路径及 30/120 秒策略 | 分列每日电荷、每次报告额外帧和唤醒、擦除次数、批准至可见及至核验 P95/P99、超期与缺证率 |

先排除错价、串签、假确认，再在相同时限和核验标准下比较电耗。无法通过逐签去重或可靠恢复的组合退回兼容路径，暂停实验能力。以上均未执行。

## 2026-12-17 存储边界与构建复核

[M3 配置](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/blob/0f2452f90173524b6bb94d4c06f09bc7971e174b/tag_fw/src/syncedproto.cpp#L16-L34) 将图像起点与固件暂存起点均设为 0，设置预留 4096 字节。[设置地址](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/blob/0f2452f90173524b6bb94d4c06f09bc7971e174b/tag_fw/src/settings.cpp#L24-L26) 在末扇区，[扇区大小](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/blob/0f2452f90173524b6bb94d4c06f09bc7971e174b/tag_fw/include/eeprom.h#L7-L8) 为 4096 字节。[共享库槽数计算](https://github.com/OpenEPaperLink/Shared_Tag_CPP_Libraries/blob/e2ccf5b7df979917f8e39a0743d9655cb09c5bec/oepl-protocol.cpp#L413-L433) 从容量中扣除设置预留后计算图像槽。[旧芯片识别分支](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/blob/0f2452f90173524b6bb94d4c06f09bc7971e174b/tag_fw/src/eeprom.cpp#L175-L191) 有 64 KiB 和 512 KiB 两种容量示例，未确认实物。

上文双区合计 8 KiB 不能直接使用末尾两个扇区。若新增独立双区并保留现有设置，仅这三项共占 12 KiB，两个示例分别最多剩 52 和 500 KiB，未扣升级暂存、元数据及对齐。需复核升级时写入和擦除范围，覆盖全部活跃路径，无法隔离则禁用本地持久拒旧承诺。X113 增测末图槽满写及升级中断后记录完整性。

[子模块声明](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/blob/0f2452f90173524b6bb94d4c06f09bc7971e174b/.gitmodules) 指向独立协议定义及共享库。[当前 M3 入口](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/blob/0f2452f90173524b6bb94d4c06f09bc7971e174b/tag_fw/src/main.cpp#L194-L204) 仅见条件示例调用，本次未定位其返回版本生成实现。上文跨签漏报仍为条件反例，须从实际构建锁定子模块提交、开关和生成方式后再判定。[休眠及窗口复核](M07-WAKE.md)。
