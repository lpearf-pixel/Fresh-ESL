# R03 Linux SDK/CLI 接入门禁（2026-12-04）
状态：文档级新增证据，未取得正式安装包或授权，未运行 SDK，未连接秤。研究编号 R03 与风险编号 R03 不同。
## 新证据及边界
- https://www.scribd.com/document/835641327/Aclas-Sync-SDK-V2-0-EN （V2.0 第三方转载，2026-12-04 查阅搜索可见正文）：明确列 LH51、LS M3、TS 系列，Windows/Linux 动态库与 CLI；Linux AclasSDKConsole 依赖配套动态库。PLU 的 Down 与 Up 操作分别对应下发与从设备上传，存在文件输出和返回码。这是自动读回的文档线索，不是实测；LS6X 不在该段明确型号列表，不能直接外推。未确认大小写、文件编码、单条读取或当前版本参数。
- https://github.com/caoxiemeihao/AclasSDK_Demo_cs （2026-12-04 查阅公开文件列表）：另有 C# 示例、中文 V2.0 PDF、PLU 文件和子进程/HTTP 测试入口；没有明确可见许可证文件，不能复制或分发 SDK。https://github.com/caoxiemeihao/node-addon-aclas README 记录回调崩溃及输出文件错误；仅参考隔离策略。
- https://www.aclas.com/user/download/qd_detail.aspx?id=189 （2026-12-04 实际打开）：重定向登录页，未登录、未注册；正式 SDK、授权、CPU 架构仍未知。两轮已确认登录门禁，停止无新证据重复访问，待厂商提供资料。热线 0592-5710085。
- https://www.penztargepcentrum.hu/files/let%C3%B6lthet%C5%91%20dokumentumok/m%C3%A9rlegek/Aclas-LS-2-LINK-65-kezeloi-szoftver-leiras-angol.pdf#page=32 历史 LINK65 手册区分设备上传与下发，辅助验证方向。
- https://ftpserver.etim.ru/Aclas/Doc/Scale%20Load%20Server%20user%20guide.eng.pdf#page=12 历史 SLS 手册区分全量覆盖文件与增量更新文件；全量可能清除旧 PLU，未证实与 V2.0 CLI 同义。默认禁用全量清空、广播及未知删除语义。
## 部署决策
优先独立 CLI 工作进程，避免原生库崩溃拖垮核心；其次独立 Python FFI 工作进程（须官方头文件及 ABI）；Windows 网关和人工文件交换兜底。Linux x86_64、i386、ARM32、ARM64 均 UNKNOWN，不能从 Linux 字样推断。若仅 x86 支持，优先复用 x86 Linux 网关，不把容器或模拟器当作原生兼容证据。正式包到手后记录来源、版本、SHA256、许可、ELF class/machine、解释器、NEEDED、glibc 符号版本；静态使用 file/readelf，不对不可信文件使用 ldd 或执行。授权后才隔离运行，限制设备地址、权限、资源和外网。
## 独立读回契约
每次 Up 使用新任务目录和不存在的输出路径；记录设备身份、绑定版本、目标版本、开始结束时间、退出码、输出哈希；拒绝旧文件、空文件、重复 PLU、缺字段、解析异常、错误单位及不完整批次。成功退出仅表示操作报告成功；按设备实际返回的 PLU/价格/单位比对，不能用下发文件回填。若读回不匹配或超时，状态 UNKNOWN/MISMATCH，先核实再重试。全量上传只在明确容量与时限后使用；不得自动删除未知商品。现场显示及打印独立核验。设备不能返回价格版本时，版本由中心关联，不伪造设备版本。
## 无硬件验收设计（未执行）
| 用例 | 预期 |
|---|---|
| 写入返回成功但读回旧价 | MISMATCH，不完成 |
| 退出成功但无新输出文件 | UNKNOWN |
| 输出重复 PLU 或单位不明 | 拒绝确认 |
| 读回 7元/kg 与目标3.50元/500g | 仅在设备单位明确且精确等价时匹配 |
| 任务超时但设备实际已写入 | 先独立读回，避免盲目重发 |
| 旧任务晚返回、绑定已改变 | 不覆盖最新状态 |
| CLI 崩溃或输出部分批次 | 隔离故障，逐条确认或 UNKNOWN |
| 文件名含路径穿越、设备地址越权 | 拒绝，参数白名单，不经 shell |
模拟仅验证契约，不能证明设备兼容。实际测试须取得授权、正式包、型号固件、采购批准。G0/G3 不通过。
## 下一步
厂商书面确认 Linux 架构、支持发行版、型号、读回字段、全量/增量语义、商业使用及再分发费用；未联系厂商。R03 文档设计完成、外部依赖阻塞；下一轮转 R04 SoluM 型号识别及固件兼容矩阵，保留 R03 待新证据重启。
