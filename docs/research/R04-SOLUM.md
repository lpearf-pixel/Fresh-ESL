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
