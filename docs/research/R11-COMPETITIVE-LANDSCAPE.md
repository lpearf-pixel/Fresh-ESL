# R11 竞品与差异化（2026-12-12）
DOC_COMPLETE：公开功能证据及对照验收设计；非实测、非报价、非市场独占性证明。关联风险 R01/R04/R05/R07/R09（风险编号独立）。
## 证据矩阵（2026-12-12 检索）
- Hanshow ESL https://www.hanshow.com/en/solutions/category/electronic-shelf-labels ：集中价格更新、拣货提示；https://www.hanshow.com/en/blog/how-electronic-shelf-labels-support-fresh-food-markdown-workflows （2026年秋季文章，具体发布日期未核实）描述库存/规则/审批/发布/确认流程，定价决策与标签执行分离。不能将临期促销或手机改价视为独有差异。PriSmart 具体版本、API、秤读回及离线能力未核实。
- Vusion https://www.vusion.com/technologies/electronic-shelf-labels ：云端零售集成、LED拣货、NFC/QR、VusionOX BLE 标准化方向；不证明任意旧标签互通、接口免费或本地断网能力。
- Pricer Plaza https://www.pricer.com/products/platforms/pricer-plaza ：云端资产监控、模板规则、手机操作、ERP集成，厂商称旧 Pricer 标签可迁移至 Plaza；https://www.pricer.com/products/electronic-shelf-labels 描述近红外双向通信及确认。确认不等于独立物理显示验证；不将厂商速度/续航宣传作为同工况测试。2026-01-11 https://www.pricer.com/press-release/pricer-launches-commercially-ready-pricer-avenue-at-nrf-redefining-the-shelf-edge-for-high-value-ret ：供电导轨 Avenue 商用发布，适合固定货架的候选，不默认适合流动摊位。
- SoluM AIMS：既有 REFERENCES 候选，本轮未取得足够官方功能/API证据，保持 UNKNOWN，不以其他厂商能力代替。
- ERPNext https://github.com/frappe/erpnext （仓库页面 GPL-3.0，未固定发布版本）；https://docs.frappe.io/erpnext/item-price 支持商品、计量单位、买卖价表；https://docs.frappe.io/erpnext/pos-profile 支持 POS 价表关联。借鉴数据概念，不直接复制 GPL 代码或引入完整 ERP；离线、称重接口、许可依赖须独立验证。
- OEPL、Nordic Bluetooth ESL：沿用 R07/R09 版本及许可证据，非免费商用底座。其他 REFERENCES 仓库保持候选，未核实许可不复用。
上述在线产品页无固定软件版本，证据仅为厂商功能描述；未取得 API 合同、实际型号报价或运行数据。
## 产品取舍
P0：独立商户手机/CSV 改价、元/kg 与元/500g 精确转换、PLU/POS/SKU/标签独立映射、目标价与营业价分离、独立读回/人工显示核验、异常暂停、局域网运行、数据导出及设备替换。不是声称竞品缺失，而是针对农贸市场验证这些组合的成本与可用性。
P1：市场方设备档案、检定提醒、异常监督（不替商户定价）、库存损耗与有成交证据的促销；P2：语音、AI、LED拣货、定位、复杂ERP与云集群，待需求证明。保留原厂合法接口优先调查；二手改装需 R09/R10 门禁。
## 对照验收（拟定，未执行）
同一 100/500 标签、相同屏型/更新内容、同一合法秤及 POS、同一网络与故障场景；记录产品版本、型号、合同范围、人工步骤、成功分母、端到端延迟及证据等级。无法取得同等条件标 UNKNOWN，不打零分。
| 场景 | 候选通过条件 |
|---|---|
| 首次接入20 SKU | 记录安装、映射、培训分钟及错误；目标商户独立完成一次改价 |
| 0.75kg 商品涨降价、旧金额码 | 按 R06 核验实际结算及显示，未知 HOLD |
| 外网断开30分钟 | 已确认商品继续营业；局域网故障及未决更新按 R06 隔离 |
| 两商户同 PLU 不同价格 | 无跨租户写入，市场管理员无默认改价权 |
| 标签/AP更换及退出 | 导出商品、绑定、价格历史、任务和审计；恢复后对账；不承诺跨厂商无线互通 |
| 100/500批量及故障 | 沿用 R07 指标，不以厂商 ACK 替代显示证据 |
| 三年成本 | 同口径硬件、授权、网关、安装、换电、上门、迁移、税费及退出成本；真实报价待 R12 |
## 商业验证
先比较现有秤/POS复用与原厂合法标签接入；小商户按单摊、市场按共享基础设施分别核算，不预设低价优势。拟定访谈问题：每天改价次数、错误结算频率、现有设备型号、可接受停机/服务费、谁负责维护。未联系商户或厂商。下一轮 R12 完整 TCO、利润、现金流及服务成本；R01–R03 外部阻塞继续开放，G0/G8 未通过。
