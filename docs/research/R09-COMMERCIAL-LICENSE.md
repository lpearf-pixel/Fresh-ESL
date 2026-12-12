# R09 商业许可与替代路径（2026-12-09）
DOC_COMPLETE：文档级许可门禁与路线比较；风险 R01/R04/R08 仍开放，G8 未通过。非法律意见，未取得任何新增授权。
## 证据（2026-12-09 查阅）
- https://github.com/OpenEPaperLink/OpenEPaperLink/blob/master/LICENSE ：CC BY-NC-SA 4.0，限制商业目的复制、分享及改编；专利商标不在授权内，另行许可可由权利人提供。master 可变，实际发布版本需固定。https://openepaperlink.de/ 亦明确非商业用途。免费试点、仅收服务费、独立进程或不分发源码均不能自动解除限制；商业导向内部测试也须评审。
- https://github.com/OpenEPaperLink/Tag_FW_EFR32xG22/blob/main/readme.md ：项目自有文件 CC BY-NC-SA 4.0，Silabs SDK 来源文件按各自头部许可（多为 Zlib），文档列 GSDK 4.4.1。混合固件不能因部分宽松许可而整体商用。
- https://github.com/OpenEPaperLink/Tag_FW_ZBS243 、https://github.com/OpenEPaperLink/Tag_FW_nRF52811 、https://github.com/OpenEPaperLink/Hardware ：本轮直接读取根 LICENSE 均返回404；不证明无许可或可自由使用，具体文件头、历史来源、共享库、治具设计作者待核验；不重复同路径请求。烧录器及第三方贡献也须单独核查。
- https://github.com/NordicPlayground/nrf-esl-bluetooth/blob/main/LICENSE （根文件实际读取，版权2022–2023，未固定提交）：允许有条件源/二进制使用与再分发，但仅限 Nordic IC，保留声明、不得未经授权背书，二进制有逆向限制。不是通用 Apache/MIT。https://github.com/NordicPlayground/nrf-esl-bluetooth README 明示实验项目、不推荐量产；https://nordicplayground.github.io/nrf-esl-bluetooth/esl_tag.html 列 nRF52832/833/840 等开发板，不含现有 nRF52811 SoluM 兼容证据。依赖及实际版本仍待审。
- https://www.bluetooth.com/develop-with-bluetooth/qualify/ ：自有品牌产品须完成适用资格流程，首次特定设计提交有费用；原品牌未改动转售应核验原资格。供应商资格不自动覆盖自有品牌改装产品。标准实现许可、资格、国内无线合规分开；费用未核实，不填报价。
## 路线决策（候选，不批准开发）
A 原厂合法 API + 原厂固件：商业优先调查，避免改装，核查本地离线、读回、批量、订阅/绑定限制、二手设备转移权及供应商退出机制；不假定接口已开放。
B OEPL 书面商业授权：保留低成本二手路线，须覆盖 AP、标签固件、烧录工具、共享库、治具及所有必要权利人；明确中国地域、销售/租赁/服务、修改、复制、再分发、OTA、客户使用、期限、费用、终止及存量维护。未获许可不得商业试点。
C 标准 Bluetooth ESL：Nordic 实验实现为候选，芯片限制及依赖审查、AP/Tag兼容、PAwR、图像传输、资格与认证成本独立验证；不假定旧标签可移植。Silabs 另行审查 SDK 和具体样例许可。
D 独立实现：仅依据合法公开标准/获授权资料，独立设计和来源记录，不复制 NC 实现、受限原厂固件或密钥；隔离接口与实现不自动消除侵权，专利/商标/协议权利仍需评审。研发、维护、认证成本待R12。
## 许可清单与验收
每个交付物记录组件/版本/提交/哈希、来源、作者、许可证文本及文件范围、依赖/生成物、目标芯片、使用方式、权利人授权凭证、通知义务、专利商标及资格、审查人和日期；未知标 HOLD。公开仓库只记录公开证据，不提交私有SDK或授权合同。软件物料清单与硬件设计清单分别维护。
验收场景：NC AP搭配宽松标签、免费商业试点、收费安装、租赁、OTA再分发、Nordic代码移植非Nordic芯片、无许可治具、原品牌转售与改装自有品牌、SDK仅允许内部调用但拟交付客户。任何权利不明均阻止相关商业路径，不阻止独立文档研究。大华/顶尖仍须明确调用、部署、再分发、设备数量、更新和售后权限；无正式SDK不关闭风险。
成本模型：授权固定费 F、每件费 p、合格交付 N，则每件增量 F/N+p；假设F=5000元、p=2元，100/500/5000件分别52/12/3元，纯敏感性非报价；另计资格、认证、续费、研发与售后，不重复摊销。R12比较原厂方案与改造完整TCO。
下一轮 R10 中国无线/计量/明码标价合规。无真实许可、型号、报价、资格及实测，不进入开发或商业部署。
