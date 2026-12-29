# R04 SoluM 二手价签兼容性研究
2026-12-05 查阅；仅公开文档证据，未操作设备、未采购、未验证具体用户样品。研究 R04 对应风险 R03（非电子秤风险 R04）。
## 证据矩阵
| 家族 | 证据 | 边界 |
|---|---|---|
| ZBS243/SEM9110 | https://github.com/OpenEPaperLink/Tag_FW_ZBS243 独立固件仓库；历史 https://github.com/jpluimers/jjwbruijn.OpenEPaperLink README 列 SoluM/Samsung ZBS243 及 2.9 UC8151/SSD1619 两种屏驱 | 不证明任意 M2 或同尺寸设备兼容，具体 PCB 和屏驱待确认 |
| nRF52811 | https://github.com/OpenEPaperLink/Tag_FW_nRF52811 README 0026 通用 M3 固件依赖出厂 UICR，作者提示未检查所有类型；0027 增加 2.6/2.7/5.85 英寸及低温变体 | 一次一台验证；AP 版本及方向、颜色、功耗待测 |
| EFR32BG22 | https://github.com/OpenEPaperLink/Tag_FW_EFR32xG22/blob/main/readme.md 明确 M3 自动识别依赖 UserData，首次需要 bootloader+应用，后续 OTA；原厂调试锁解除会擦除原固件 | 未经授权不解除锁，不承诺恢复原厂固件；无法保留必要配置或确认所有权则停止 |
| 新型四色 M3 | https://github.com/OpenEPaperLink/Tag_FW_EFR32xG22/issues/11 和 /issues/15 社区个案涉及 Newton BWRY | 个案非型号普遍支持；暂缓量产 |
## 工具与治具
https://github.com/OpenEPaperLink/OpenEPaperLink/blob/master/Tag_Flasher/README.md ：S2-Mini 方案支持 ZBS243/nRF52811，S2 版本 ZBS autoflash 未实现；该 flasher 不支持 EFR32。EFR32 单独评估厂商支持的调试工具与合法操作条件。https://github.com/OpenEPaperLink/Hardware 有 1.54/2.9/4.2 夹具及 Solum Jigs，机械参考，不假定通用或许可已获。https://github.com/OpenEPaperLink/OpenEPaperLink/blob/master/oepl-definitions.h 与 tag_types.h 是设备类型/协议线索，不等于采购型号表。https://github.com/OpenEPaperLink/OpenEPaperLink/releases 按实际发行版核验 AP 与固件及类型定义。
## 入库识别卡（设计）
记录批次、铭牌完整型号、PCB 修订、SoC 丝印、屏 FPC 编号、控制器、分辨率、颜色、低温变体、供电电池规格、触点布局、配置数据状态、设备身份、合法来源、拟用固件/AP 精确版本和哈希、证据链接、检测结果。未知项标 UNKNOWN。MAC/序列号及原厂配置仅存授权本地台账，不提交公开仓库。铭牌/外壳/尺寸不能单独决定固件；实物与资料不符则隔离。
## 优先顺序
优先调查同批次、已识别的 ZBS243 M2 2.9 英寸黑白/黑白红（具体控制器确认后）；nRF52811 M3 并行候选；EFR32 M3 因不可逆风险暂缓，四色及低温型号单独评估。不是采购推荐或已通过兼容证明。
## 样品门禁与验收（未执行）
1. 仅在用户授权后接触自有合法样品，先非破坏识别、外观/电池/屏幕检查；确认板型、供电及固件对应关系，未知不通电或写入。
2. 先核查合法备份与恢复路径、设备身份及配置保存条件；无法恢复原厂时须独立批准不可逆改造；不绕过保护读取原厂受限固件。
3. 先单台，再同批次3–5台；记录固件及AP版本、启动、入网、唯一身份、屏幕方向/分辨率/各色测试、不同图案重复刷新、传输确认与人工显示核验、断电恢复、睡眠与刷新电流、低电量及异常。OTA 仅在初始稳定且批准后试验；失败隔离，不自动擦除或盲重试。
4. 统计全部入库样品（含坏屏/未知/烧录失败），合格率=完成全部验收数量/入库数量；分别记录单台拆装、检测、烧录、刷新、返工耗时及损耗。无实测不承诺量产良率。
## 商业门禁
核心 LICENSE https://github.com/OpenEPaperLink/OpenEPaperLink/blob/master/LICENSE 为非商业条款；EFR32 README 明确项目自有文件 CC BY-NC-SA 4.0，Silabs SDK 衍生文件另有许可。逐仓库、版本、依赖及治具审查；不推断 Nordic/ZBS 许可，不复制代码、固件或受限配置。取得合法商用授权或替代方案、无线及安全审核之前不收费部署。
## 结论
R04 文档级兼容分类和验收设计完成；实际标签型号、固件版本组合、恢复路径及电池数据未确认，G0 未通过。下一轮 R05 研究现有治具、低成本单工位与多工位调度、非破坏检测和质量追溯，不操作硬件或开发代码。

## M07 板型与存储复核 · 2026-12-16

[数字改价方案](../contracts/M07-PRICE-SYNC.md) · [M07](../modules/M07.md)。以下是上游源码证据及设计预算，样品身份未知，未对用户设备刷写或测量。

| 候选组合 | 已发现的能力 | 缺口和建议 |
|---|---|---|
| SoluM M3 2.9 英寸 BWR，nRF52811，控制器 0x15 | [板型记录](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/blob/0f2452f90173524b6bb94d4c06f09bc7971e174b/tag_fw/hal/Newton_M3_nRF52811/tagtype_db.cpp#L46-L48) 与[驱动条件](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/blob/0f2452f90173524b6bb94d4c06f09bc7971e174b/tag_fw/src/epd_driver/unissd.cpp#L199-L215) 有黑白变化快速刷新路径 | 优先比较同一整图下载下的默认与快速波形。还须核实实物、固件构建、波形布局与基站设置 |
| M3 2.9 UC8151 等其他屏驱 | 同一尺寸有不同控制器。[界面](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/blob/0f2452f90173524b6bb94d4c06f09bc7971e174b/tag_fw/src/userinterface.cpp#L62-L104) 有本地字体绘制 | 不能沿用 0x15 结论，未证实价格字段解码或单字符协议 |
| ZBS243 系列 UC 2.9 驱动 | [窗口寻址](https://github.com/OpenEPaperLink/Tag_FW_ZBS243/blob/5c7c1b10b8d14a8b4b6e299bf24b1fbd0bb5e0e8/zbs243_shared/board/uc-var-29.c#L361-L374) 与[文字写入](https://github.com/OpenEPaperLink/Tag_FW_ZBS243/blob/5c7c1b10b8d14a8b4b6e299bf24b1fbd0bb5e0e8/zbs243_shared/board/uc-var-29.c#L640-L661) 有窗口定位和字节对齐 | 控制器写入区域不能证明只驱动该区域像素，实际刷新电荷待测 |
| ZBS243 SSD 变体 | [驱动字形处理](https://github.com/OpenEPaperLink/Tag_FW_ZBS243/blob/5c7c1b10b8d14a8b4b6e299bf24b1fbd0bb5e0e8/zbs243_shared/board/ssd-var.c#L545-L575) 有本地字形及倍宽路径 | 字形尺寸、字距和缺字需核验，不能据此推断兼容 M3 波形 |

### 存储预算

- nRF52811 的[构建配置](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/blob/0f2452f90173524b6bb94d4c06f09bc7971e174b/tag_fw/platformio.ini#L19-L27)及[链接脚本](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/blob/0f2452f90173524b6bb94d4c06f09bc7971e174b/tag_fw/nrf52811_bootloader.ld#L8-L10)划出应用 Flash 176 KiB、RAM 24 KiB。不得把 CODE_RAM 再加一次，也不能把链接区当剩余空间。
- ZBS243 [构建配置](https://github.com/OpenEPaperLink/Tag_FW_ZBS243/blob/5c7c1b10b8d14a8b4b6e299bf24b1fbd0bb5e0e8/tag_fw/Makefile#L21-L24) 指定 XRAM 区 7424 字节。以 296×128 单色原始帧为例，两帧共 9472 字节，已超出该区 2048 字节，因此不采用双整帧常驻 XRAM 的假设。
- 32×48、1 bit 等宽数字 10 个加小数点和空格，按整格存储共 2304 字节，只含字形。优先考虑只读存储，单位和中文保留在静态模板。实际余量须以后续获准构建的映射表、最坏栈堆峰值和掉电记录占用核实。
- [M3 逐行比较](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/blob/0f2452f90173524b6bb94d4c06f09bc7971e174b/tag_fw/src/epd_driver/unissd.cpp#L232-L265) 的一块临时缓冲为有效行宽字节数的四倍。若行宽 128 像素即 64 字节，另有波形、图像解压、通信、栈等占用。此值不能代表固件峰值。

### 样品准入表

每个组合单独记录背标型号、板号、芯片、屏幕排线与控制器识别依据、颜色、固件构建、AP 版本、当前模板及实际波形。缺关键证据时仅保留原有已验证显示路径。外观、尺寸或同样使用 CR2450 均不能唯一识别控制器。现有样品未匹配，旧 AP 排空、拒旧能力与真实显示确认仍开放。

## [安卓专机与无公网门店 X242–X246](../contracts/M08-STORE-PHONE.md)

2026-12-18 核 FCC ID 2AFWN-EL022F5C4C、2AFWN-EL013HXW4D 的 BLE 物理层及专有协议。不能外推至未知样品，手机直刷仍缺型号与正式协议证据。

## [手机直连与基站交接 X247–X251](../contracts/M07-PHONE-BLE.md)

M3 板型复用与原厂手机直写分别评估。未识别用户样品，未证实普通 BLE 写屏接口。

## [SoluM 板型、刷新电流与价格区 X297–X301](../contracts/M07-SOLUM-PRICE-CHECK.md)

按 ST-GM29XXF、EL029H3WRA Rev 07 和 Rev 11 分开登记。公开样板仅作线索，用户样品、原厂接口及真实波形仍待核。

## [无摄像头电学核价 X302–X306](../contracts/M07-PIXEL-SENSE.md)

候选板暂无逐像素感测接口证据。原厂诊断与定制分段试片分别评估。

## [分段试片与 29 区复用 X307–X311](../contracts/M07-SEGMENT-MUX.md)

SCB721001 属独立试片路线，不将分段端口套用到 SoluM 点阵旧签。
