# M07 刷新控制和实际屏显确认

[模块](../modules/M07.md) · [数字同步与 A0/A1 对照](M07-PRICE-SYNC.md) · [C07 契约](README.md) · 2026-12-16。G0 固定提交源码复核与纸面推演，未执行设备测试。以下针对 OEPL 常规即时图像链路与 M3 2.9 BWR 0x15 候选组合。预载、轮播、段码及 BLE 单列，不沿用即时绘制结论。

## 1. 从策略到波形

LUT 是控制电子纸像素驱动波形的查找表。AP 选择请求，标签依据本地状态决定执行。记录配置、最终发包参数和实测结果三列，任何一列缺失均写未知。

| AP 配置 taginfo.lut | 普通图像候选请求 | 适用条件 |
|---|---|---|
| 0 或普通默认分支 | 1，NO_REPEATS | 短波形获准且未触发完整刷新策略 |
| 1 | 0，DEFAULT | 明确要求默认刷新 |
| 2 | 2，FAST_NO_REDS | 仍受完整刷新策略覆盖 |
| 3 | 3，FAST | 仅限残影对照，暂不纳入营业候选 |

[AP 选型与周期判断](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ESP32_AP-Flasher/src/contentmanager.cpp#L303-L311) 在禁用短波形、上次记录早于周期边界或配置为 1 时选 0。边界按时间戳日界加三小时计算，不能假定为商户本地凌晨三点定时刷屏。记录在选择阶段就更新，不能作为实际完整刷新时间。[特定黑白短刷策略](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ESP32_AP-Flasher/src/contentmanager.cpp#L389-L391) 在有红色且候选为 1 时可再改为 0。[预载参数另选](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ESP32_AP-Flasher/src/contentmanager.cpp#L414-L422)。[模式定义](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/oepl-definitions.h#L179-L183) 及[两位图像参数](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/oepl-proto.h#L199-L210) 说明应检查最终参数，不直接透传配置号。

[标签绘制入口](https://github.com/OpenEPaperLink/Shared_Tag_CPP_Libraries/blob/e2ccf5b7df979917f8e39a0743d9655cb09c5bec/drawing.cpp#L218-L236) 和 [0x15 驱动](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/blob/0f2452f90173524b6bb94d4c06f09bc7971e174b/tag_fw/src/epd_driver/unissd.cpp#L199-L265) 会检查旧画面、槽位、控制器及波形条件。[红层变化等失败分支](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/blob/0f2452f90173524b6bb94d4c06f09bc7971e174b/tag_fw/src/epd_driver/unissd.cpp#L455-L483) 可退回整刷。基站侧“图里有红色”与标签侧“红色像素发生变化”是两个不同条件。A1 应同时保留请求快刷次数、实际快刷、实际整刷、未绘制和未知次数。

## 2. 同图修复的两个断点

1. [AP 文件下发](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ESP32_AP-Flasher/src/newproto.cpp#L283-L303) 遇到内容摘要前八字节与当前记录一致时可返回成功并跳过排队。即使[重发入口](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ESP32_AP-Flasher/src/contentmanager.cpp#L197-L210)设置重发标记，也须检查摘要和真实入队结果。切换 LUT 本身不会自动改变图像内容版本。
2. [标签同版本分支](https://github.com/OpenEPaperLink/Shared_Tag_CPP_Libraries/blob/e2ccf5b7df979917f8e39a0743d9655cb09c5bec/oepl-protocol.cpp#L897-L910) 可以直接回复 XFC 而不绘制；[缓存命中和下载路径](https://github.com/OpenEPaperLink/Shared_Tag_CPP_Libraries/blob/e2ccf5b7df979917f8e39a0743d9655cb09c5bec/oepl-protocol.cpp#L912-L962) 均可先回复后绘制。[XFC 帧](https://github.com/OpenEPaperLink/Shared_Tag_CPP_Libraries/blob/e2ccf5b7df979917f8e39a0743d9655cb09c5bec/oepl-protocol.cpp#L345-L364) 未携带本次价格版本、实际波形或光学结果。[AP 本地匹配](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ESP32_AP-Flasher/src/newproto.cpp#L568-L581) 可保护已替换的排队内容，不能补齐这些缺失字段。

因此 X26 不能连续把完全相同文件发给同一签后，直接比较两次回执时差。各组先恢复并核验同一个 12.3 起点，再下发同一个 12.4 目标，交替实验顺序。每轮确认实际入队、标签执行与屏幕状态。基线恢复电荷单列，日耗模型按真实发生次数计入。若屏幕错显而摘要相同，保持隔离，核查旧写及设备是否有可证实的重绘能力；无此能力时更换已核验价签或人工标价，不循环重发、不改动真实价格制造差异。

## 3. 分开确认“发生刷新”和“现在显示正确”

| 观察 | 可记录结论 | 缺口或退出条件 |
|---|---|---|
| AP 决策、入队、下发 | 记录选中、去重跳过、已排队、已发各阶段 | API 返回成功不能填为已发 |
| 收到 XFC | 该来源发回协议完成信号 | 未确认具体尝试时只记诊断。不得据此断定新下载、已绘制或据此复售 |
| 设备端驱动记录、BUSY 变化 | 授权台架下区分未启动、正常返回、超时、实际回退 | [M3 等待实现](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/blob/0f2452f90173524b6bb94d4c06f09bc7971e174b/tag_fw/hal/Newton_M3_nRF52811/epd_spi.cpp#L112-L147) 有超时退出路径，函数返回或定时结束无法证明成功 |
| 版本摘要回报 | 部分 [BLE 扩展广播](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/oepl-proto.h#L87-L99) 和 [AP 检查](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ESP32_AP-Flasher/src/newproto.cpp#L846-L888) 可发现版本不符 | CRC 来源为版本，不是实际像素。空值相等不采信；不推定普通射频 M3 具备该字段 |
| 人工或获准的光学观察 | 证实观察时点的实体标签、商品、价格、单位、促销条件及可读性 | 单帧不能证明本次确实重刷。旧写未清、错位、遮挡、反光、残影或证据过期仍隔离 |

当前试点设计采用人工逐签核验。核验人从实物定位标签及摊位，独立读入价格和单位后再与目标比对，记录绑定代次、批次、观察时间和签收人。对双签分别核验；只检查变化数字会漏掉小数点和邻位。可选光学方案由外部相机拍摄屏幕稳定后的两帧，裁剪价签区域，对照实体标识和完整字段。新旧图相同且需证明发生重绘时还需设备执行证据；图像识别未验证前只作筛查。证据与最后一次可能改变显示的动作顺序不明则重新核验。换绑、重启、迟到写、现场改动使相关证据失效。M10 在完整三端条件满足后决定复售。

## 4. 功耗、延迟和误传

- M06 按已知签到周期安排预渲染；正常时不为查状态反复唤醒。若存在可信设备执行报告，可在下次自然签到捎带，不能假定现有固件支持。临近截止时并行安排现场核验，不能把未收到报告转为成功。
- 用同一可核对时基记录批准、就绪、签到、传输信号、屏幕稳定、现场核验、复售。分别报告批准至稳定、批准至核验及停售时长 P50/P95，单列缺测、超期和失败。固定周期 60 秒、随机均匀到达、无漏签时，单等签到平均 30 秒、P95 约 57 秒。各段 P95 不直接相加。按完整成功样本与全部失败电荷核算每次成功耗电，另报每日空签到、回退和修复成本。
- 每个物理目标同一时刻仅一个未决写。C04 绑定商户、设备、槽位、代次、版本、动作及尝试。C07 明示来自设备、AP 推断、台架或现场，缺少可靠关联时不拼接。校验和不能证明发送者身份。未证实端侧认证及拒旧时关闭自动增量与自动接管。AP 自带纠偏也要纳入 M04 预算；无法观察或约束时停止并行自动补发。
- 控制权回退前核清在途与旧缓存，禁用快速候选，按已验证路径恢复并复核。无可靠回退能力时保持人工模式。

## 5. 追加联合验收

| 编号 | 注入与对照 | 通过条件 |
|---|---|---|
| X30 | 配置 0/1/2/3，分别跨周期边界、加入固定红标与变化红标 | 配置、最终参数、实际执行分别记录；未知模式不算快刷 |
| X31 | 同图改 LUT，分别命中 AP 去重与标签同版分支 | 两种跳过均不计新刷；从确定的异图基线重做可观察到真实变化 |
| X32 | XFC 后断电、BUSY 超时、正常完成三组 | 前两组不得凭回执或等待结束放行，正常组核全后可复售 |
| X33 | 普通射频无摘要、BLE 空摘要、同版残影 | 不跨协议推断；摘要一致仍须核对屏幕 |
| X34 | 同价异摊、旧照片、单位遮挡、小数点残影、迟到写 | 全部拒绝过期或不完整证据；清除问题后重新核验可恢复 |
| X35 | 漏签、旧 XFC 迟到、AP 自纠与中心补发同时触发 | 无重复写、无错误放行，健康标签继续；分别报告漏签和额外电荷 |
