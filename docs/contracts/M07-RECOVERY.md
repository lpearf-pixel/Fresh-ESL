# M07 同图修复、取消和自动补发

[返回 M07](../modules/M07.md) · [刷新证据](M07-REFRESH-EVIDENCE.md) · [接口契约](README.md)

2026-12-16 · G0。固定 OEPL 提交的源码复核与异常推演，未连接硬件。以普通点阵价签即时图像为主，BLE 与外部 AP 分开取证。

## 操作的实际边界

| 入口 | 已核实的行为 | 不能据此判定 |
|---|---|---|
| [refresh 与 clear](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ESP32_AP-Flasher/src/web.cpp#L513-L519) | [refresh 路径](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ESP32_AP-Flasher/src/newproto.cpp#L962-L971) 清理标签记录、清零 AP 摘要并将内容安排为到期。[记录清理](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ESP32_AP-Flasher/src/tag_db.cpp#L366-L370) 释放关联数据 | 不能证明无线槽已清、任务已发或标签已重画。同版标签仍可只回 XFC |
| [按地址取消](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ESP32_AP-Flasher/src/newproto.cpp#L137-L153) | 调用无线取消后没有检查返回值。找到标签记录时仍清理本地队列并重算待发数。[串行分派](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ESP32_AP-Flasher/src/serialap.cpp#L174-L179) 在普通无线离线时可返回失败，无无线模块或 BLE 目标可直接返回成功 | 本地待发为零不能证明空口任务已撤销。分派层成功也不等于收到外设确认 |
| [V2 请求](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ESP32_AP-Flasher/src/v2transport.cpp#L387-L394) 与 [C6 处理](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ARM_Tag_FW/OpenEPaperLink_esp32_C6_AP/main/main.c#L540-L543) | 按 MAC 取消，[C6 扫描匹配槽位](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ARM_Tag_FW/OpenEPaperLink_esp32_C6_AP/main/main.c#L286-L295)，未按价格版本筛选。[旧串行路径](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ESP32_AP-Flasher/src/legacytransport.cpp#L222-L239) 最多尝试五次 | 新任务过早入队可能被迟到取消波及。串行尝试次数不能直接计作标签唤醒次数 |
| [首次启动及看门狗重启](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ESP32_AP-Flasher/src/newproto.cpp#L816-L838) | 提前安排内容检查。[原图不存在的处理](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ESP32_AP-Flasher/src/contentmanager.cpp#L367-L373) 可尝试重发上次图像 | 上次图片可能已过促销期或绑定已变，需对照中心当前有效目标 |
| [BLE 自纠](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ESP32_AP-Flasher/src/newproto.cpp#L862-L891) | 有扩展摘要且出现差异等条件时，内容模式非零、待发数为零、距更新时间超过[180 秒门槛](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/613ea9f2994f13afffab574cc8f8871237db68bb/ESP32_AP-Flasher/src/newproto.cpp#L699-L706)才进入该纠偏分支，清摘要并调度更新 | 180 秒只约束这个分支，不能作为无线排空证明、通用重试周期或安全放行时间 |

## 12.4 元修复期间又改成 12.5 元

假设旧屏仍为 12.3，AP 记录为 12.4。现场要求修图，中心此时收到 12.5 新目标。若新版先排队、旧取消后生效，整签取消可清掉新版；若无线取消失败，本地却显示空队列，旧图仍可能迟到。以下顺序适用于同一物理标签，其他无冲突设备继续运行。

1. **冻结并登记。** M04 按物理签串行处理，M10 保留停售原因。冻结期间可以接收新目标，但不得下发；保留已承诺价格及不可合并动作。登记原商户、绑定代次、各 AP 会话、当前及在途内容摘要，核查该签其他业务命令。禁止先清后取证。
2. **选定唯一补发方。** AP 能证明已安排当前合法目标时，中心观察并计入同一预算，不另派修复。若中心接管，先确认 AP 自纠、外部 AP 和旧写入方不能再提交。无法约束任一入口时停用自动接管并现场隔离，中心锁不能约束离线基站。
3. **逐层核对。** 记录主机队列、每个可能投递的无线模块、已开始传输、标签已收待应用四层状态及来源。每层为已排除、仍有可能、未知或经证实不适用。取消发出、取消结束及无线槽核清分别记录。还需排除迟到的取消本身。超时、AP 重启、记录消失均不能把未知改为已排除。BLE 另查连接与传输，不用串行返回值代替。
4. **重新读目标。** 旧路径核清或有经验证的端侧拒旧保障，并排除迟到取消后，复核授权、现时有效价格、单位、模板与绑定。目标变到 12.5 时终止旧修复，按新任务重新审批。若仍是 12.4 且现场正确，只补证；若错显且无可验证强制重绘路径，移除错误展示、改用已核验替代签或人工标价。不得制造临时假价、重复重启或无限清空重发。
5. **有限修复与恢复。** 具备可靠重绘能力时，沿用 M04 的一次完整修复额度，优先在自然签到执行。尝试超时标未知，重启不重置额度。现场逐签核对商品、完整价格和单位，再由 M10 核对其他证据与未清停售原因。人工替代时登记旧签已撤出展示、替代位置和签收人；旧签保持隔离，禁止直接重新绑定。后续恢复自动路径需重新建立基线。

## 联合验收

| 编号 | 注入顺序 | 必须观察到的结果 |
|---|---|---|
| X36 | 主机在线、无线模块离线，清队列后待发为零 | 保持无线未知；恢复连接并核清旧写后才允许新发 |
| X37 | 新版 12.5 到达后旧取消迟到，另有同签命令 | 新任务尚未投递，核清取消终态后重取清单；其他命令不静默丢失 |
| X38 | AP 摘要已清、标签仍判为同版，仅回 XFC | 不标重画，不重复唤醒；现场正确可补证，错显则转替代方案 |
| X39 | 标签重启且源图丢失，AP 仅保存上期促销图 | 禁止自动采用历史价；无法阻止 AP 时撤出展示，核清后只恢复有效目标 |
| X40 | BLE 摘要异常遇中心超时，分别在门槛前后及待发非零时推演 | 区分自纠候选与实际派发；同一目标不得出现两个并行发送者 |
| X41 | 旧 AP 离线、新 AP 为空，之后旧 AP 回归 | 未证实时不自动接管；已隔离旧签不能重新进入展示；健康商品可继续 |

每例同时记录 AP 调度次数、串行尝试、实际无线传输、额外签到、真实刷屏次数、电荷、故障发现至安全替代和至自动恢复的各段时间。缺测记未知，人工替代不计自动修复成功。通过条件包括错误放行、错发以及未核清并行写均为零，故障解除且证据齐全后能恢复。仍缺按型号验证的取消终态、强制重绘和自主补发控制能力。
