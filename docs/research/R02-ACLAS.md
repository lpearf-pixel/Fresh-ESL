# R02 顶尖 Aclas 条码秤接口研究
2026-12-03；公开文档研究部分完成，未下载或执行 SDK，未实测，未取得许可。
## 证据
1. https://www.aclas.com/cheng/dianzicheng/LS6X.html 厂商产品页：以太网、RS232、USB、可选 Wi-Fi；单品独立计价单位和条码格式，LINK69 支持多设备下发、上传、备份、流水及文件/数据库/FTP 集成；云秤另有 Web69。功能声明不等于 API 或各固件均支持。官方驱动入口 https://www.aclas.com/user/download/qd_detail.aspx?id=189 跳转登录；未注册或下载。
2. https://ftpserver.etim.ru/Aclas/Aclas.LS6X/Link65%20PC%20Management%20Software%20User%20Manual-01.pdf PDF 第5页（印刷页2）截图核验：历史安装器列 Win32、Win64、Linux、SDK 组件。Linux 架构、依赖、当前可用版本、许可均未知。
3. https://www.scribd.com/document/835641327/Aclas-Sync-SDK-V2-0-EN 第三方转载的 SDK 手册搜索摘要提到 Linux CLI；仅线索，需官方原版。
4. https://lemeng.dochelp.cn/d/1889235122504425473.html 第三方集成：商品回收、热键、定时下发、新 AclasSDK.dll 支持会员价且依赖固件。
5. https://service.sixun.com.cn/KB/OnlineDocReading.aspx?ID=79 第三方记录 AclasSDK.dll、AclasSDKConsole.exe；固件差异影响功能。
6. https://help-jsh.paidui.com/2a2b/6abc 2026-08-20：老 LS2XX 用 LINK65，新 LS 系列用 LINK69；测试商品下发后现场核验。
7. https://eshop-doc.sissyun.com.cn/docs/syzx/dingjian 第三方记录标签编辑器 M3/LH51 差异、单位转换及外部组件异常。不能推广到全系列。
8. https://github.com/caoxiemeihao/node-addon-aclas 公共仓库 README、文件列表：Windows DLL 原生扩展、错误码、线程崩溃经验。未见明确许可文件，不复制代码或运行二进制，不假设支持 ARM64。
## 候选优先级
LS6X 通用联网版优先询价（厂商功能证据较强）；LS2X/LS2M3 低成本备选；LS3-M3 备选；云/AI 型号暂缓，断网能力未知。具体后缀、固件、网口、秤量、检定、退货与回收演示需核实。未取得可核验二手报价；沿用待批准500元实验预算目标，不作为市场价。
## 方案取舍
A Linux CLI/SDK 优先索取，先静态识别 ELF 架构和依赖、校验来源与许可，再隔离测试 x86_64 / ARM64；历史安装器不证明当前 Ubuntu 兼容。B Windows 网关作为兜底；C LINK69 文件交换/官方回收作为过渡，未经自动读回验证不宣称无人值守。厂商支持电话 0592-5710085（官网）。询问 SDK 正版下载、授权、再分发、架构、接口签名、错误码、独立读回、批量/删除、离线启动、型号矩阵及费用。
## 对比大华
两家均有第三方 PLU 下发/回收证据，均无实测自动读回或许可；顶尖新增历史 Linux 组件直接文档证据、命令行与第三方文件集成线索，因此仅上调接口调查优先级，不确定采购胜者。采用共同 ScaleAdapter 契约，不绑定 SDK。不得修改计量固件、运行未知 DLL 或上传受限资料。
## 验收
先合法取得 SDK；记录版本/哈希/授权/架构；模拟与实测分离；单商品新增/价格修改/独立读回/删除/热键；计价单位、普通价/会员价、条码格式、保质期、中文、精度、10/100条批量；外网断开冷启动、进程崩溃、部分失败、旧版本防护；现场显示和打印核验。不同固件不得沿用假定能力；缺少独立读回标记人工确认，不能通过 G3 自动闭环。采购及实测另需用户批准。
## 商用方案启示
LINK69 的集中管理、批量上传与流水对账、数据导入、促销排程值得借鉴。统一中心仍为价格权威源；设备端促销/会员价或手工改价可能绕过版本，需检测差异并按授权政策处理，不自动覆盖。FTP 仅隔离网内经批准使用，不暴露公网；优先安全文件交换。G0 未通过。

## [旧秤复用与双码 X213–X217](../contracts/M08-RETROFIT.md)

2026-12-18 复核 LS6 与 LS6R 自定义条码和流水上传。逐票键、导出时延和重印语义待验证。
