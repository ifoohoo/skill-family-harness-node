# 变更日志

<!-- release-skill:changelog:start version=0.39.5 locale=zh-CN baseline=sha256:0e923b601bd8af614145d2a0cff58ec73a3d43ce66aec25ef917c48da4692041 -->
## [0.39.5] - 2026-12-13

随 Foundation 0.39.5 锁步前移发布：同步 FOUNDATION_PACKAGE_VERSION 至 0.39.5，保持全部路径收容、原子写、有界子进程监督与持久状态账本接口兼容。

### 变更

- 锁步前移 FOUNDATION_PACKAGE_VERSION 至 0.39.5（无运行时接口变更）。

### 升级说明

请与 skill-family-contracts@0.39.5 与 skill-family-engineering-kit@0.39.5 锁步升级。
<!-- release-skill:changelog:end version=0.39.5 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.39.4 locale=zh-CN baseline=sha256:9c5ef50727511751f10c10fd3e1cf60e3ca319bb25ec0282a76ec1843e7c5834 -->
## [0.39.4] - 2026-11-30

随 Foundation 0.39.4 锁步前移发布：同步 FOUNDATION_PACKAGE_VERSION 至 0.39.4，保持全部路径收容、原子写、有界子进程监督与持久状态账本接口兼容。

### 变更

- 锁步前移 FOUNDATION_PACKAGE_VERSION 至 0.39.4（无运行时接口变更）。

### 升级说明

请与 skill-family-contracts@0.39.4 与 skill-family-engineering-kit@0.39.4 锁步升级。
<!-- release-skill:changelog:end version=0.39.4 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.39.3 locale=zh-CN baseline=sha256:3d122b2989e2500477ff3db6d1d2ec8f6b5802198fe3b9398a5023abb04d1e3f -->
## [0.39.3] - 2026-11-29

随 Foundation 0.39.3 锁步补丁发布，优化中文说明表达，保持全部路径收容、原子写、有界子进程监督与持久状态账本接口兼容。

### 变更

- 锁步前移 FOUNDATION_PACKAGE_VERSION 至 0.39.3 并优化中文文档可读性（无运行时接口变更）。

### 升级说明

请与 skill-family-contracts@0.39.3 与 skill-family-engineering-kit@0.39.3 锁步升级。
<!-- release-skill:changelog:end version=0.39.3 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.39.2 locale=zh-CN baseline=sha256:1f9250ee510807c7c66954024577f41ea3346b0cd4dc6f874593a510ba6b8a81 -->
## [0.39.2] - 2026-11-26

随 Foundation 0.39.2 锁步版本前移，保持全部既有安全运行时、进程监督、文件树观察与持久状态账本接口兼容。

### 变更

- 锁步前移 FOUNDATION_PACKAGE_VERSION 至 0.39.2，对齐 Contracts 1.23.0 契约底座。

### 升级说明

请与 skill-family-contracts@0.39.2 与 skill-family-engineering-kit@0.39.2 锁步升级。
<!-- release-skill:changelog:end version=0.39.2 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.39.1 locale=zh-CN baseline=sha256:d10ab10fbf3405ebf4bae5d32b241d5a986722d2af64e3bc1c8b7d9272a76a7f -->
## [0.39.1] - 2026-11-25

随 Foundation 0.39.1 锁步补丁发布：运行时机制与算法边界保持不变，同步更新版本常量至 0.39.1，并将包主页与双语 README 在线文档入口统一切换至独立公开文档站 ifoohoo/skill-family-foundation-site。

### 变更

- 锁步更新版本坐标至 0.39.1，包主页与双语 README 在线文档入口统一切换至 https://ifoohoo.github.io/skill-family-foundation-site/。

### 升级说明

五个发布单元同步采用 0.39.1；升级时须与 skill-family-contracts 及 skill-family-engineering-kit 保持完全相同的精确版本，既有 27 项 Harness 机制保持兼容。
<!-- release-skill:changelog:end version=0.39.1 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.39.0 locale=zh-CN baseline=sha256:c3846f0c4749ff56a1c831a0433a4859e072f6c73b11c34f96711f9f5b5abdd9 -->
## [0.39.0] - 2026-11-06

Contracts 和 Harness 本轮未引入新能力或算法变更，随 Engineering Kit 及独立 Plugin 一同采用 0.39.0 版本。四个发行单元版本必须保持一致，Contracts 规格版本仍作为独立协议坐标。在使用新功能前，需核对精确已发布包中的实际入口，确保调用正确。

### 变更

- Contracts 和 Harness 本轮未引入新能力或算法变更，随 Engineering Kit 及独立 Plugin 一同采用 0.39.0 版本。四个发行单元版本必须保持一致，Contracts 规格版本仍作为独立协议坐标。在使用新功能前，需核对精确已发布包中的实际入口，确保调用正确。

### 升级说明

四个发行单元同步采用0.39.0。新入口须核实精确正式包；旧默认登记、MIT及Apache路径保持兼容。
<!-- release-skill:changelog:end version=0.39.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.38.0 locale=zh-CN baseline=sha256:4f20cbac30135f444b514e219a154d8d2ec16b0015c407f6a18037b72014cf5f -->
## [0.38.0] - 2026-11-06

沿用现有严格读取、路径收容与资源闭包机制，包版本同步至0.38.0。无新增能力或算法，四单元同步采用0.38.0，旧调用无需迁移。

### 变更

- 沿用现有严格读取、路径收容与资源闭包机制，包版本同步至0.38.0。无新增能力或算法，四单元同步采用0.38.0，旧调用无需迁移。

### 升级说明

四单元同步采用0.38.0版本，旧调用保持不变，无需接口或配置变更。机制稳定性与行为一致性不受影响。
<!-- release-skill:changelog:end version=0.38.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.37.0 locale=zh-CN baseline=sha256:6c657d3d0f05fdb12659c2bf681e9538f0474385ae5f269816dff77e68009306 -->
## [0.37.0] - 2026-11-05

skill-family-harness-node 0.37.0 版本中，四单元保持锁步，无新增能力、接口、协议或算法变更。四单元必须同版本采用，旧调用不强制迁移。源码验证仅限获准范围，正式消费须基于实际精确已发布的载荷与API入口；源候选、本地测试、静态退出结果均不能作为正式渠道、安装加载或业务可用性的证明。

### 变更

- skill-family-harness-node 0.37.0 版本中，四单元保持锁步，无新增能力、接口、协议或算法变更。四单元必须同版本采用，旧调用不强制迁移。源码验证仅限获准范围，正式消费须基于实际精确已发布的载荷与API入口；源候选、本地测试、静态退出结果均不能作为正式渠道、安装加载或业务可用性的证明。

### 升级说明

四单元需同步升级至 0.37.0 版本，不强制迁移旧调用。源码验证仅限获准范围，正式消费须基于实际精确已发布的载荷与API入口；源候选、本地测试、静态退出结果均不能证明正式渠道、安装加载或业务可用性。
<!-- release-skill:changelog:end version=0.37.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.36.0 locale=zh-CN baseline=sha256:253c563c13674684fea99d968a7e8721ff3f216e01b539d560f799c27809565d -->
## [0.36.0] - 2026-11-03

Harness在0.36.0版本中保持四单元锁步，无新增能力、接口、协议或算法变更。四单元必须同版采用；不强制旧调用迁移。源候选、本地测试、静态退出均不能证明正式渠道、安装加载或业务可用性。

### 变更

- Harness在0.36.0版本中保持四单元锁步，无新增能力、接口、协议或算法变更。四单元必须同版采用；不强制旧调用迁移。源候选、本地测试、静态退出均不能证明正式渠道、安装加载或业务可用性。

### 升级说明

四单元需锁步采用0.36.0，旧调用不强制迁移。源候选、本地测试、静态退出均不能证明正式渠道、安装加载或业务可用性。正式0.35.0不包含新入口。
<!-- release-skill:changelog:end version=0.36.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.35.0 locale=zh-CN baseline=sha256:4606ecd1287afd2dd2bce38c99ada9b4b0c4aa01f10d60af42111d958b57d192 -->
## [0.35.0] - 2026-11-02

本版仅锁步版本和必要派生，无新增机制、协议或算法行为。

### 变更

- 本版仅锁步版本和必要派生，无新增机制、协议或算法行为。

### 升级说明

四单元同时采用 0.35.0；需要新比较选择时显式提供 `nodeType`，旧调用不强制改写。候选、本地测试与静态退出 0 均不等于正式发布、安装、加载或业务通过；正式发布仍按四单元原发布合同核收。
<!-- release-skill:changelog:end version=0.35.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.34.0 locale=zh-CN baseline=sha256:10da5f9140e88a9743cf1688d6e7c2db65545b2a99f9bad7528c11b7537bab47 -->
## [0.34.0] - 2026-11-02

本版本没有新增行为，仅同步四单元锁步版本与必要派生；既有机制算法和兼容合同保持不变。

### 变更

- 本版本没有新增行为，仅同步四单元锁步版本与必要派生；既有机制算法和兼容合同保持不变。

### 升级说明

Contracts与Harness在本版无新增机制行为，仅进行锁步版本同步与必要派生，既有协议与算法保持不变。升级需同时满足Kit与Plugin均升级至0.34.0版本。旧有入口保持兼容，不强制旧消费者迁移。

0.33.0版本仅为未发布源码候选，不具备正式发布效力；0.34.0为首次合并交付，统一包含两项公共能力。本地候选状态不构成远端发布或授权证明，四单元正式验证通过后，方可认定整体发布。
<!-- release-skill:changelog:end version=0.34.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.33.0 locale=zh-CN baseline=sha256:13c96c9464eac21f26cdb882b2fde0cfa1026bdd1e35e50ea55e05dedf3cb696 -->
## [0.33.0] - 2026-11-01

本版本没有新增行为，仅同步四单元锁步版本与必要派生；既有机制算法和兼容合同保持不变。

### 变更

- 本版本没有新增行为，仅同步四单元锁步版本与必要派生；既有机制算法和兼容合同保持不变。

### 升级说明

使用新入口需 Engineering Kit 0.33.0，新 Skill 范围需 `foundation-adoption-review` 0.33.0；旧消费者不强制迁移，原入口与兼容合同保留。Contracts 与 Harness 本版本无新增行为，仅同步锁步版本与必要派生。本地候选不证明远端发布完成，最终四单元载荷与外部动作仍按原流程核准。
<!-- release-skill:changelog:end version=0.33.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.32.0 locale=zh-CN baseline=sha256:44d8f93e3aaf221acd6473d04e84c35bbc3ca967c7770e3782234c8dd219e2be -->
## [0.32.0] - 2026-11-01

Contracts 与 Harness 随四单元同步发布至 0.32.0 版本，仅更新发行版本，未引入任何机制变更、顶层合同对象、公共机制、路径读取逻辑、摘要生成、闭包算法或平台资格。Contracts 独立规格坐标不随包版本调整。

### 变更

- Contracts 与 Harness 随四单元同步发布至 0.32.0 版本，仅更新发行版本，未引入任何机制变更、顶层合同对象、公共机制、路径读取逻辑、摘要生成、闭包算法或平台资格。

### 升级说明

本次四单元发行版本实现锁步同步，仅更新发行版本号，不强制所有消费者升级。旧版本能力继续按兼容合同运行。
<!-- release-skill:changelog:end version=0.32.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.31.0 locale=zh-CN baseline=sha256:7de4161ac0472177bed887916b21fc0848d07486bd59a949b71a24acbc63ff17 -->
## [0.31.0] - 2026-11-01

本次发布仅执行0.31.0版本锁步，路径处理、文件读取、摘要计算及闭包生成机制均无变更。Kit直接复用readFileStrict与computeResourceClosure。平台资格范围不变。

### 变更

- 路径、读取、摘要、闭包机制未改动。Kit直接使用readFileStrict与computeResourceClosure。

### 升级说明

四单元必须精确升级至0.31.0。本轮不扩大平台资格范围，既存平台范围保持不变。
<!-- release-skill:changelog:end version=0.31.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.30.0 locale=zh-CN baseline=sha256:12515d850ea4e50688e8ab2ee167ae1e298a46b1f37b08e1f4ff69eff0b8ff62 -->
## [0.30.0] - 2026-10-31

仅随其他单元版本锁步，未新增或修改路径解析、文件读取或闭包机制。

### 变更

- 新检查直接复用现有 resolveContained、readFileStrict、computeResourceClosure 接口。

### 升级说明

四个发布单元须精确锁步采用 0.30.0。既有平台资格边界不变，不宣称本轮重新验证所有平台。
<!-- release-skill:changelog:end version=0.30.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.29.0 locale=zh-CN baseline=sha256:aae86328e6ee4d80558474aa2c65d3f41620df0f8b2ca48cd213e11cba29b571 -->
## [0.29.0] - 2026-10-26

0.29.0仅锁步版本，无新增能力或API，27项能力保持不变。

### 变更

- 0.29.0仅锁步版本，无新增能力或API，27项能力保持不变。

### 升级说明

四个发布单元须锁步采用0.29.0。无功能变更，仅版本锁步，不影响现有能力调用。
<!-- release-skill:changelog:end version=0.29.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.28.0 locale=zh-CN baseline=sha256:0af38ec0a1d78874752abb7141a7ffd2ae190d4783b048554069529e348705be -->
## [0.28.0] - 2026-10-24

Harness 0.28.0 为普通用户下的 Windows 11 x64、本地 NTFS 接通原生后端，覆盖绑定读取、文件集合恢复及 Job 管理进程。

### 新增

- 新增 candidate API publishFixedSetGeneration 与 resolveFixedSetGeneration，用于发布不可变世代并固定完整读取闭包。

### 变更

- Windows 操作核对真实句柄、文件身份及受保护的 owner/DACL 权限观察。进程监督以 Job 管理后代终止、有界输出及清理错误传播；既有 POSIX 行为保留。

### 升级说明

Windows 上更新既有非空集合应采用世代发布，旧双目录交换仍不支持。旧世代须在读取者结束后由调用方显式决定清理。四单元保持 0.28.0；本地安装须导入独立文件，例如 pnpm --package-import-method=copy，受保护输入仍拒绝硬链接。
<!-- release-skill:changelog:end version=0.28.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.27.1 locale=zh-CN baseline=sha256:2484ca823af98802716481c72390f15bfa9c4b15d93143ecac24ef16799a7fe5 -->
## [0.27.1] - 2026-10-21

skill-family-harness-node 0.27.1 与其他三个发布单元锁步前移，不新增 Harness 机制。已发布的 0.27.0 不改写。

### 变更

- 没有新增能力。本单元按 0.27.1 重新发布，使四个发布单元保持同一版本坐标。

### 升级说明

本包须与其他 Foundation 单元精确锁定 0.27.1。本说明不替代发布后验证。
<!-- release-skill:changelog:end version=0.27.1 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.27.0 locale=zh-CN baseline=sha256:fb4440b8e7bcaa0d89520c445f4b03c7d7988591b506a6b137ea8aa8a496476c -->
## [0.27.0] - 2026-10-21

Harness Node 0.27.0 仅随四发布单元锁步更新，未引入新能力、API、Schema、协议或机制。

### 变更

- 仅更新包版本及受管版本派生，保持既有受收容读取与排他发布等机制不变，不重做 0.26.0 已发布功能。

### 升级说明

三个 Foundation npm 包及独立 Plugin 须精确同版为 0.27.0。Contracts 规格保持 1.20.0，与包版本独立管理。消费方应使用实际正式发布的公共接口与来源；本说明不替代发布后验证，也不宣称发布或消费者验收已经完成。
<!-- release-skill:changelog:end version=0.27.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.26.0 locale=zh-CN baseline=sha256:2a00977e349e6dacab128f17c8af95e18950bd2e8ed88102abb3778349536c91 -->
## [0.26.0] - 2026-10-17

Harness Node 0.26.0 仅随四发布单元锁步更新，未引入新能力、API、Schema、协议或机制。

### 变更

- 仅更新包版本及受管版本派生，保持既有受收容读取等机制不变，不重做 0.25.0 已发布功能。

### 升级说明

三个 Foundation npm 包及独立 Plugin 须精确同版为 0.26.0。Contracts 规格保持 1.20.0，与包版本独立管理。消费方应使用实际正式发布的公共接口与来源；本说明不替代发布后验证，也不宣称发布或消费者验收已经完成。
<!-- release-skill:changelog:end version=0.26.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.25.0 locale=zh-CN baseline=sha256:b34e49b41878955d8fc41c7bc884634644e4cf27539cdc51a5afc73b43b7ed01 -->
## [0.25.0] - 2026-10-15

Harness 0.25.0 仅随既有四单元合同锁步前移，没有新增能力、API、Schema、协议或机制。

### 变更

- 仅更新包版本和相应受管版本派生；现有能力、参数与失败边界保持不变。不重做 0.24.1 已发布功能。

### 升级说明

三个 Foundation npm 包须精确锁定 0.25.0，独立插件与三包保持相同发布版本。Contracts 规格仍为 1.20.0，与 npm 包版本分别处理。消费以实际发布版本的公开接口和源码为准。本说明不替代发布后验证。
<!-- release-skill:changelog:end version=0.25.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.24.1 locale=zh-CN baseline=sha256:43e94c26881b3941cc831c9212b4b7fe91ecbaed2cfdaf70c6b0b4dc28f08d35 -->
## [0.24.1] - 2026-10-12

Harness 0.24.1 仅随 Foundation 文档补丁按既有四单元合同锁步前移，没有新增能力、API、Schema、协议或机制。

### 变更

- 仅更新包版本和相应受管版本派生；现有能力、参数与失败边界保持不变。

### 升级说明

三个 Foundation npm 包须精确锁定同版，独立插件与三包保持相同发布版本。Contracts 规格仍为 1.20.0，与 npm 包版本分别处理；消费以实际发布版本的公开接口和来源为准，本说明不替代发布后验证。
<!-- release-skill:changelog:end version=0.24.1 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.24.0 locale=zh-CN baseline=sha256:9634be5d79a5781addb5c49401b382415afbff049b8976e6b79cfa3c27c78ebb -->
## [0.24.0] - 2026-10-07

Harness 0.24.0 随本轮 Foundation 四单元锁步前移包坐标，未新增运行时机制。本说明记录本地锁步候选，不证明远端发布或真实宿主验收已完成。

### 变更

- 包身份与受管 `FOUNDATION_PACKAGE_VERSION` 对齐至 0.24.0；既有文件集合的应用、恢复与材料清理导出，以及状态底座的有界锁观察和锁恢复扩展职责保持不变。
- 不新增包根导出、锁算法、目录操作或平台资格。原 0.23.1 候选修复按实际源码范围承接，不构成新运行时能力，也不宣称已逐字节复核公开载荷。

### 升级说明

三个 Foundation npm 包须精确锁定至 0.24.0，独立 Plugin 与三包同版交付。Contracts 规格继续为 1.20.0。0.24.0 仍为本地候选，四单元发布与发布后验证尚未完成。
<!-- release-skill:changelog:end version=0.24.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.23.0 locale=zh-CN baseline=sha256:4cfe7a3090bb5589fdbfec555506c0f6a6c668aa872c85c627153e7efa8a6371 -->
## [0.23.0] - 2026-09-26

Harness 0.23.0 与 Foundation 0.23.0 对齐包坐标，不增加运行时机制。本说明只记录本地锁步候选，不表示已经远端发布，也不表示真实宿主已经接受。

### 变更

- 包身份和 `FOUNDATION_PACKAGE_VERSION` 与 Foundation 0.23.0 锁步坐标对齐。0.22.0 已发布的文件集合应用、恢复和材料清理导出，以及状态底座上有界的锁观察与锁恢复扩展，保持不变。
- 不新增包根导出、锁算法、目录操作或平台资格。

### 升级说明

三个 Foundation 包须一起精确锁定到 0.23.0。调用方继续使用 0.22.0 的 Harness 机制。Contracts 规格仍是 1.20.0。远端发布和真实宿主验证不在本说明范围内。
<!-- release-skill:changelog:end version=0.23.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.22.0 locale=zh-CN baseline=sha256:c06c001717b465cbff9ff239961fc3c873a2c0d39e09594ed885b84323da5bb5 -->
## [0.22.0] - 2026-09-18

Harness 0.22.0 通过三个包根导出增加多路径普通文件的应用、恢复与材料清理机制，并给持久状态底座增加有界的锁观察与锁恢复扩展。

### 新增

- 增加 `applyFileSet`、`recoverFileSet`、`pruneFileSetRecovery` 三个 `skill-family-harness-node` 包根导出，组合既有的严格单文件原语、绑定读取和持久状态底座。
- 增加 `inspectStateStoreLock` 与 `recoverStateStoreLock`，调用方可以观察锁状态并修复被中断的状态底座操作，而不清理其内部文件。

### 变更

- 记录整组前检、逆操作、严格同步和逐路径未知事实，同时保持调用方持有的领域验证只读。

### 升级说明

三个 Foundation 包须一起精确锁定到 0.22.0。恢复前调用方必须停止旧参与者并建立外部排他维护区间；领域判定、业务计划和清理授权仍由调用方负责。本机制不新增第二套日志或锁算法、不扩大为目录操作，也不在 darwin/arm64 APFS 之外承诺平台资格。
<!-- release-skill:changelog:end version=0.22.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.21.0 locale=zh-CN baseline=sha256:9e19e64d15bb9c04d91b66876cf2e7666e4af8ad909bdddfefe88852669ef147 -->
## [0.21.0] - 2026-09-11

Harness 0.21.0 与 Foundation 0.21.0 对齐，复用既有绑定、受收容发布、绑定读取、摘要和进程监督机制，不增加运行时机制。

### 变更

- 包身份和公开投影与 Foundation 0.21.0 锁步版本对齐，Harness 能力面保持不变。

### 升级说明

三个 Foundation 包须一起精确锁定到 0.21.0。宿主验证调用准备仍由 Engineering Kit 组合既有 Harness 机制完成。
<!-- release-skill:changelog:end version=0.21.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.20.0 locale=zh-CN baseline=sha256:b02138525f60fd7aed125a9f0712090cf3d918e109b7e86361b86e6d044330cf -->
## [0.20.0] - 2026-09-10

Harness 0.20.0 与 Contracts 1.18.0 和 Foundation 0.20.0 对齐，不增加新的运行时机制。

### 变更

- 包身份和公开投影与 Foundation 0.20.0 锁步版本对齐。
- Engineering Kit 的 Cursor 驱动继续复用既有进程监督、绑定、快照和私有输出机制。

### 升级说明

三个 Foundation 包须一起精确锁定到 0.20.0。Harness 不增加 Cursor 专属运行层，也不增加自动信任行为。
<!-- release-skill:changelog:end version=0.20.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.19.3 locale=zh-CN baseline=sha256:bd93b40eb86b9acf3deb13b5f8f905f6c26ae4aa36da17a2045c3d51dac2f7c3 -->
## [0.19.3] - 2026-09-08

Harness 0.19.3 将包版本和发布文档与 Foundation Adoption Review 的 Qoder 分发补丁对齐。既有机制和运行时行为保持不变。

### 变更

- 包版本、发布文档和经验证的公开 package.json 投影与 Foundation 0.19.3 数值对齐；Harness 实现和 driver 行为不变。

### 升级说明

三个 Foundation 包须一起精确锁定到 0.19.3。本补丁不增加 Harness 能力，不改变宿主 descriptor、driver、since 字段或成熟度。
<!-- release-skill:changelog:end version=0.19.3 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.19.2 locale=zh-CN baseline=sha256:aef79e7341fbe6581d798fd5d7371315c023b4a0c1733b094b13ce4166bfbcf3 -->
## [0.19.2] - 2026-09-08

Harness 0.19.2 将包版本与 Foundation Adoption Review 分发补丁对齐。既有机制和运行时行为保持不变。

### 变更

- 包版本和发布说明与 Foundation 0.19.2 数值对齐；Harness 实现和 driver 行为不变。

### 升级说明

三个 Foundation 包须一起精确锁定到 0.19.2。本补丁不增加 Harness 能力，不改变宿主 descriptor、driver、since 字段或成熟度。
<!-- release-skill:changelog:end version=0.19.2 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.19.1 locale=zh-CN baseline=sha256:398aacf147e429237ff5b72fa1d22652afb76eb49da388eeb333d073bbd0a032 -->
## [0.19.1] - 2026-09-08

Harness 0.19.1 让候选机制批量入口等待本次传输真正完成或失败，同时保留程序化入口中调用方对流的所有权。

### 修复

- 等待本次写入回调，处理输入与输出提前关闭，并且只移除批量辅助函数自己安装的监听器。
- 输入超限后停止库辅助函数自己的读取并释放缓存，不销毁调用方拥有的流。
- 超限错误写出后释放 CLI 自己拥有的标准输入，使上游管道保持打开时进程仍能自行退出 2。

### 升级说明

三个 Foundation 包须一起精确锁定到 0.19.1。批量操作、容量政策、逐项顺序和旧单请求 CLI 保持不变。该入口仍是候选能力，升级后须重新验证。
<!-- release-skill:changelog:end version=0.19.1 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.19.0 locale=zh-CN baseline=sha256:e0a716c69bbc9033af79ab9b1d1b607ba997b5324bb8301dfc8e0b7f4072dab2 -->
## [0.19.0] - 2026-09-07

Harness 0.19.0 在既有固定机制 CLI 上新增 runMechanismCliBatch 与显式 --batch 模式，提供有界、有序、同操作批量传输，首批操作 canonical-json。

### 新增

- 新增 runMechanismCliBatch({input, output, error})：读入一个批量请求，逐项返回 inputIndex、exitCode 与原单请求响应。
- 官方 Bundle 投影的 mechanisms-cli.mjs 新增显式 --batch 模式。不带 --batch 时旧单请求路径不变。

### 变更

- 批量结构与容量拒绝使用 TypeError，error.details.kind 封闭为 batch-structure-invalid、batch-item-limit、batch-input-limit、batch-output-limit。
- 单项机制失败写入该项结果位置，其余项继续执行；任一机制项失败时整批退出码为 2。

### 升级说明

三个 Foundation 包须一起精确锁定到 0.19.0。固定容量政策为 256 项、16 MiB 输入字节、32 MiB 输出字节；相互独立请求的分组与超限切分由消费者负责。该入口为候选能力，升级后须重新验证。旧单请求 CLI 合同保持不变。
<!-- release-skill:changelog:end version=0.19.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.18.0 locale=zh-CN baseline=sha256:ba40c3c901c8f717b18d131344fe94a470c149ddb1d0f96e5611d38bf1c70d3d -->
## [0.18.0] - 2026-09-05

Harness 0.18.0 新增稳定的 replaceFixedSetAtomic，用一个完整暂存目录替换一个既有固定集合目录。

### 新增

- 包根与 fixed-set-publication 子路径新增 replaceFixedSetAtomic。源目录和目标目录必须是同一规范父目录下的真实兄弟目录。
- 提交只执行一次 Darwin RENAME_SWAP 或 Linux RENAME_EXCHANGE。成功后，新集合完整位于目标路径，被置换的旧目标留在 sourceRoot。

### 变更

- 替换无法返回已验证成功时，沿用 SFC2004 机制错误表面，报告提交前后、发布、验证、提交和持久化状态。

### 升级说明

三个 Foundation 包须一起精确锁定到 0.18.0。replaceFixedSetAtomic 不是幂等操作：相同路径再次调用会把两个目录交换回去。成功后，或收到提交后及不确定错误时，均不得盲目重试。调用方只在确认成功后负责清理被置换的旧目标。
<!-- release-skill:changelog:end version=0.18.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.17.0 locale=zh-CN baseline=sha256:fc1c5f48463b2d62363952f566011600a8a84b11456519507c8dc03bf58756d5 -->
## [0.17.0] - 2026-09-01

Harness 0.17.0 随 Foundation 锁步升版，不新增机制，不修改原生源码或公共 API。

### 变更

- 包版本与 Contracts、Engineering Kit 一同升至 0.17.0，既有 Harness 能力和原生预构建表面保持不变。

### 升级说明

三个 Foundation 包须一起精确锁定到 0.17.0。工程基线校验与结构比较分别归 Contracts 和 Engineering Kit 负责，无需迁移 Harness API。
<!-- release-skill:changelog:end version=0.17.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.16.0 locale=zh-CN baseline=sha256:31d28348db231171b1ea5754c514d7fe3cc336c1063026af8763d92553d225de -->
## [0.16.0] - 2026-08-31

Harness 0.16.0 澄清现有 rawSink 边界，将输出脱敏留在 Foundation 之外。

### 变更

- 明确 rawSink 只适用于在 fresh canonical 临时根中以 0600 保存 stdout/stderr 原始文件的场景，不是脱敏接口。
- 明确拒绝为单一消费者脱敏需求新增 rawStreamSink、transform sink、通用 sanitizer、第二个 runner 或新的 stdout 回调。

### 升级说明

需要硬性保证文件系统中不出现明文的消费者，应自行定义威胁模型并实现；本版本不增加脱敏或零明文保证。
<!-- release-skill:changelog:end version=0.16.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.15.0 locale=zh-CN baseline=sha256:945e9d06ed1cc8178ac13f3ec27ee753ec129d2f54ae59b59c6d8f4ec137d821 -->
## [0.15.0] - 2026-08-29

Harness 0.15.0 增加可执行文件身份观察与 Node 树 best-effort 记录模式。

### 新增

- 在稳定隔离树上记录 symlink 自身与原始 target bytes，不跟随链接。
- 观察解释器后重查原脚本，并按 Unicode code point 排序路径。

### 变更

- 省略或 reject symlinkPolicy 时继续使用 0.14 native 路径。

### 升级说明

record 模式仍为 candidate best-effort，不提供事务快照或恶意并发写者安全保证。
<!-- release-skill:changelog:end version=0.15.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.14.0 locale=zh-CN baseline=sha256:11857b4e61d5111fab3dbc5eb1afcf99fd8fd6fd41f190bad5a5e16c09633e25 -->
## [0.14.0] - 2026-08-28

Harness 0.14.0 增加消费者契约测试用正式 atomic-write 测试替身（`fake`）、同步公开包版本导出，并让临时工作区根目录返回 canonical realpath。

### 新增

- 新增 `createAtomicWriteFake({ vector })`，提供确定性的写入、替换和观察事实且不触碰文件系统。
- 公开 `FOUNDATION_PACKAGE_VERSION`，供锁步消费者使用。
- `TemporaryWorkspace.create()` 与 `fromBaseline()` 返回 canonical realpath。`create()` 返回的根目录在保持 fresh 且为空时，可以直接传给 `superviseProcess` 的 `rawSink`。物化后的非空 baseline 根目录会被 `rawSink` 的 freshness 校验拒绝。

### 变更

- 明确测试替身用于验证适配器接线，不代表领域保证或真实宿主资格。

### 升级说明

Contracts、Harness 与 Engineering Kit 须一起精确锁定到 0.14.0。用正式测试替身配合 Contracts 向量；生产保证仍须由真实文件系统和领域测试覆盖。临时工作区根目录已经 canonical。`create()` 返回的根目录在保持 fresh 且为空时，可以直接传给 `superviseProcess` 的 `rawSink`。物化后的非空 baseline 根目录会被 `rawSink` 的 freshness 校验拒绝。
<!-- release-skill:changelog:end version=0.14.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.13.0 locale=zh-CN baseline=sha256:1356b2ecff87da4a8bbe5bc04980b125ddf181873ff2b536be87a2e246b59609 -->
## [0.13.0] - 2026-08-26

Harness 0.13.0 源码候选增加完整绑定树观察与可选子进程输出上限。

### 新增

- 新增公开候选入口 observeFilesystemTree({ root, rootBinding })，每次读取私有树事实，包含文件字节与 POSIX 模式观察。

### 变更

- 为 superviseProcess 增加 stdout/stderr 独立字节上限，复用既有终止路径；等于上限允许，未设置上限保持旧行为。

### 升级说明

Contracts 与 Harness 须精确锁步。树观察不执行载荷接受政策，也不承诺事务快照。候选准备不代表发布完成。
<!-- release-skill:changelog:end version=0.13.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.12.0 locale=zh-CN baseline=sha256:2e7db41a08c30d9e0bdc16b4cd27853104ef79dc02f7e9925a1383a6546f5111 -->
## [0.12.0] - 2026-08-26

Harness 0.12.0 随 Foundation 三包锁步升级，既有进程与文件系统机制保持不变。

### 变更

- 将 skill-family-contracts 精确依赖更新为 0.12.0，支持 Engineering Kit 的五平台验证扩展。

### 升级说明

本版本不新增 Harness API，也不改变运行行为。进程监督、原始字节输出、绑定读取和摘要继续复用既有机制；宿主专属的协议规则由 Engineering Kit 实现。
<!-- release-skill:changelog:end version=0.12.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.11.0 locale=zh-CN baseline=sha256:51776685eead52118cc98ee47b8ac8990650a493d60567002133ff74e1c779c6 -->
## [0.11.0] - 2026-08-25

Harness 0.11.0 增加原始字节子进程输出 sink，并暴露真实宿主验证所需的受保护根身份。

### 新增

- 为 superviseProcess 增加独占、禁止跟随符号链接的 stdout/stderr 原始字节 sink，并等待流关闭、排队写入、fsync 与 close。
- 继续把既有 bound-read 机制作为唯一根目录与成员读取权威。

### 变更

- 把此前准备好的宿主 Profile 闭包并入 0.11.0 三包锁步交付。

### 升级说明

原始 sink 只提供机制，不建立第二个进程 runner、收据状态机或宿主专属策略。调用方必须在整个调用期间独占 sink 命名空间；句柄保护不证明 pathname 或根目录身份始终不变。
<!-- release-skill:changelog:end version=0.11.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.10.0 locale=zh-CN baseline=sha256:d8e27cce0c3e97b7d10b6f88fad4df66c8d527d3d6a2fb165f8c909612ff9f19 -->
## [0.10.0] - 2026-08-24

Harness 0.10.0 增加规范入口，复用既有宿主机制，并从真实目录提供同级适配器只读验证。

### 新增

- 新增 skill-family-harness-node/quickstart-profile 与 skill-family-harness-node/rename-directory-no-replace 规范导出。
- 复用 filesystem-root binding、严格不替换发布、原子替换和既有构建摘要，支持 Kit 的本地宿主 install/update。
- 新增 `verifyPeerAdapterDirectories`，重新枚举 peer 根目录，验证共同闭包、逐字节摘要、标准 manifest 和完整 logicalMappings，不写入目录。

### 变更

- 历史 candidate 导出继续作为同源迁移别名，机制登记表不变。
- validate-many-by-schema-id 及错误语义不变；受管 Bundle 让历史与规范 Schema ID 共用同一 validator。

### 升级说明

消费者应把三个包的精确 pin 更新到 0.10.0，并把历史 candidate 导入和 Schema ID 一次迁移到规范身份。低层不替换原语仍不同于稳定 fixed-set-publication API，消费者按所需合同选择。
<!-- release-skill:changelog:end version=0.10.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.9.0 locale=zh-CN baseline=sha256:7f3ff503831b8fb52f20293a4af4003ff116b7f9d820a0c2da1bd34a0b261248 -->
## [0.9.0] - 2026-08-24

Harness 0.9.0 新增稳定身份绑定读取与固定集合不替换发布，并携带固定四平台原生闭包。

### 新增

- 新增 createFilesystemRootBinding 与 readFileBound，使用句柄相对不跟随符号链接获取，并支持可选字节摘要保护。
- 新增稳定 fixed-set-publication 子路径，使用原生不替换发布并保留终态 indeterminate 回执。
- 在既有 Quickstart dispatcher 中增加 validate-many-by-schema-id candidate 机制。

### 变更

- 身份保护删除继续排除，既有 21 项能力登记保持不变。

### 升级说明

三个 Foundation 包必须精确锁定 0.9.0。批量校验与 Quickstart Bundle 仍为 candidate；文件系统绑定与固定集合发布为 stable。
<!-- release-skill:changelog:end version=0.9.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.8.4 locale=zh-CN baseline=sha256:e8d7be87a26ef296ee4ae27e2325ac8ff1dc33fc69e5f4a65520656f9860bb91 -->
## [0.8.4] - 2026-08-24

随 Foundation 0.8.4 锁步升版；Harness 不新增机制或公共 API。

### 变更

- 包版本与 Contracts、Engineering Kit 一同升至 0.8.4。
- 21 项 Harness 能力与公共导出保持不变；source-authority receipt 校验归 Contracts。

### 升级说明

消费者必须把三个 Foundation 包精确锁定到 0.8.4；Harness API 无需迁移。
<!-- release-skill:changelog:end version=0.8.4 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.8.3 locale=zh-CN baseline=sha256:b84695a286aca7c1a9f90844f8682cde07d32276cebc11583568bc5ef11753fc -->
## [0.8.3] - 2026-08-23

路径收容现在可处理一次精确的锚点并发删除，同时保持越界检查失败关闭。

### 变更

- 第二次 ENOENT 与所有非 ENOENT 错误仍失败关闭；符号链接替换、根目录外目标和既有收容检查仍全部拒绝。
- 测试钩子只留在 paths 模块的测试表面，不新增公共导出、通用重试策略、锁层、账本或 runner。
- 包版本与 Contracts、Engineering Kit 一同升至 0.8.3。

### 修复

- 当另一进程删除已选锚点，导致该锚点的 realpath 返回 ENOENT 时，resolveContained 仅重新计算一次最深既存祖先。

### 升级说明

消费者必须把三个 Foundation 包精确锁定到 0.8.3。并发获取锁时，即使当前持有者删除已选锁文件锚点，也能完成一次安全重求；Harness API 无需迁移。
<!-- release-skill:changelog:end version=0.8.3 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.8.2 locale=zh-CN baseline=sha256:748d79d51dcabe6193332e60ec69a6eb26fd914ad3555f6e924b78db71016192 -->
## [0.8.2] - 2026-08-23

固定的候选机制桥接新增 read-file-strict，直接公开既有严格读取机制。

### 新增

- invokeFoundationMechanism 新增 read-file-strict；参数闭合为 root、path、encoding 和 expectedSha256。
- UTF-8 内容返回字符串，二进制内容返回标准的 JSON 安全 Buffer 形态。

### 变更

- 路径收容、文件读取、摘要复验和失败分类全部转发给 readFileStrict，不新增第二套读取算法。
- 包版本与 Contracts、Engineering Kit 一同升至 0.8.2。

### 升级说明

候选消费者必须把三个 Foundation 包精确锁定到 0.8.2，再重建受管 Bundle。直接调用继续返回 SFC2004 与 details.kind；JSON CLI 只承诺成功退出码 0 和拒绝退出码 2。
<!-- release-skill:changelog:end version=0.8.2 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.8.1 locale=zh-CN baseline=sha256:904de77446dbc69ef7e70cdda0020fd98632a6e704754f6ed57e136764e3112e -->
## [0.8.1] - 2026-08-22

宿主把 Harness 打包进单文件适配器后，报告渲染器仍能保留 Harness 自身的包版本。

### 变更

- 包版本与 Contracts、Engineering Kit 一同升至 0.8.1。
- Harness 的 21 项能力、报告合同和公共导出均保持不变。

### 修复

- 用静态 JSON import 替换报告渲染器运行时基于 import.meta.url 的包清单查找，使 esbuild 内联 Harness 版本，不再读取宿主适配器的包元数据。
- 为 REPORT_RENDERER_VERSION 新增源码运行与第三方单文件 bundle 回归测试。

### 升级说明

把报告渲染器打包进宿主适配器的消费者必须精确锁定 Harness 0.8.1；报告 API 与渲染器身份保持不变，从 0.8.0 升级不需要迁移 API。
<!-- release-skill:changelog:end version=0.8.1 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.8.0 locale=zh-CN baseline=sha256:83f13f0b9f624ee26865c5d1bb0295ecd8cbaa64c581f066b53012eadf1dc040 -->
## [0.8.0] - 2026-08-21

随 Foundation 0.8.0 线锁步升版；Harness 机制表面不变。

### 变更

- Contracts 1.7.0 新增 Project Profile 合同，但 Harness 能力和导出机制均不变。

### 升级说明

消费者保持 Harness 机制锁定；Project Profile 校验归 Engineering Kit/Profile SPI 负责，不新增 Harness 机制。
<!-- release-skill:changelog:end version=0.8.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.7.0 locale=zh-CN baseline=sha256:b3c207e2dd4134b75e5219842ee64a43c6da964763a86f7e360f0d0b60667516 -->
## [0.7.0] - 2026-08-21

随 Foundation 0.7.0 线锁步升版；薄机制运行时不变。

### 变更

- 能力无变更——HARNESS_CAPABILITIES 保持 21 项，全部导出机制（原子受收容写、路径收容、严格权威读取、资源闭包、摘要、有界子进程监督、URL 凭证脱敏）保持 0.6.0 合同；包版本随 Foundation 线锁步，因为三个叶子包共用同一公开版本坐标。

### 升级说明

0.7.0 不携带任何 harness 表面变更。消费者保持既有锁定；harness computeResourceClosure 的资源闭包与 engineering-kit 0.7.0 引入的 Kit 计划闭包仍然形状不同、用途不同，二者不能互换。
<!-- release-skill:changelog:end version=0.7.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.6.0 locale=zh-CN baseline=sha256:6a4a94f692909faf2090445638988b27841a8bca67a85fd7812864d656299175 -->
## [0.6.0] - 2026-08-21

本版新增有界子进程监督（FND-ADR-012），补齐 Foundation 严格权威读取路径与受收容嵌套目录准备（FG-1），新增落盘前 URL 凭证脱敏（FG-2），HARNESS_CAPABILITIES 从 18 项增至 21 项。

### 新增

- 新增 superviseProcess 与 validateTimeoutPolicy、WATCHDOG_REASONS、TERMINATION_REASONS、PROCESS_STATUSES、ENVELOPE_GUARANTEES（FND-ADR-012）：单次有界 spawn、显式事件判活、消费者提供的超时策略、对进程组 SIGTERM→宽限→SIGKILL、单一闭集枚举终止信封；机制从不重启被监督进程，也从不持有超时数值。
- 新增 readFileStrict（FG-1）：严格写入路径的读取孪生体——先收容、拒绝符号链接（O_NOFOLLOW）、在已打开句柄上复核常规文件身份（dev/ino），并返回所读精确字节的 sha256 摘要回执；可选 expectedSha256 内容守卫在任何交付前失败关闭。
- publishFileExclusive 新增 createParents 选项（FG-1）：父目录链缺失部分在收容层内准备为真实目录，每个中间条目都复核为真实目录；符号链接组件仍被拒绝，任何条目都不被替换。
- 新增 redactUrlCredentials 与 REDACTED_URL_PLACEHOLDER（FG-2）：任何 URL 的 userinfo 部分在数值到达磁盘或日志前剥离；不可解析输入退化为不透明占位符，绝不泄漏到输出。
- 在 estimateTokens 旁转导出 contracts 拥有的 token 估算消费合同（consumeTokenEstimate、consumeTokenEstimateStrict 及伴生常量），并承载权威词元估算器 estimateTokens 与 skill-family-token-estimate CLI（审计整改 C1）。

### 变更

- HARNESS_CAPABILITIES 从 18 项增至 21 项（新增 supervise-process、strict-read、url-credential-redaction）；严格写入路径的不替换、字节验证回执语义保持不变。
- 业务语义、重试/重启策略、预算阈值与「哪些值是 URL」的判定继续归消费者所有；harness 只拥有机制。

### 升级说明

0.6.0 是 Foundation 能力补齐线。publishFileExclusive 的 createParents 选项是按 2026-08-19 纪律的 Foundation 侧 profile 行为变更；需要受收容嵌套发布的消费者必须精确锁定 0.6.0。
<!-- release-skill:changelog:end version=0.6.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.5.0 locale=zh-CN baseline=sha256:003472359596147fe26ad2ba53a82303a217c28cb89a6afacdaa955793001f71 -->
## [0.5.0] - 2026-08-16

本版在稳定 Harness 面上新增声明读取表面断言（FND-ADR-010）与结构化表面扫描器（FND-ADR-011），HARNESS_CAPABILITIES 从 16 项增至 18 项，并引入三个经依赖评审的运行时库。

### 新增

- 新增 assertDeclaredReadSurface（FND-ADR-010）：不执行、仅语法面的断言，声明模块集内的每个 node:fs 具名导入必须落在消费者声明的读取表面内，违规词汇表为闭集，返回冻结的 declared-read-surface-result 信封。
- 新增 scanSurfaceStructured（FND-ADR-011）：scanSurface 的结构化兄弟。IP 形候选统一进入单一标准解析入口（ipaddr.js），按消费者声明的 CIDR 批准，不可解析即失败关闭；坐标（scoped 与非 scoped）、注册表与主机均需消费者声明批准；格式适配器（pnpm-lockfile 经 @pnpm/lockfile.fs + yaml AST 注释区域，tree-json 经 JSON.parse）结构化解析且无位置级豁免；二进制与符号链接策略失败关闭。闭集九规则词汇表经 structured-scan-violation 机制错误的 details.rule 承载。
- 为结构化扫描器引入三个经依赖评审的运行时库，评审按 FND-ADR-006 第 4 节类比执行（依赖闭包预审，执行者自审，独立复核另行安排）：ipaddr.js 2.5.0（MIT，零依赖）、yaml 2.9.0（ISC）、@pnpm/lockfile.fs 1001.1.35（MIT，18 个传递依赖全部在批准公共坐标内）。
- HARNESS_CAPABILITIES 从 16 项增至 18 项，覆盖两个新机制。

### 变更

- 显式说明两个策略文档与工作区私有 leak 策略的关系：工作区私有的 leak-policy.json 实例文档既不是 surface-scan-policy 或 structured-scan-policy schema 的子集、也不同构、更不是迁移目标——两类文档按设计共享规则词汇与失败关闭语义，但字节级形状相互独立，不得比较兼容性。scanSurface 是执行内核通用化投影：同一机制族的公开、消费者参数化形态，自身不解释任何私有身份、路径或批准清单。
- 如实记录依赖评审决策的成本：harness tarball 随 @pnpm/lockfile.fs 闭包扩大；薄运行时属性从零第三方运行时依赖变为三个经评审依赖；pnpm-lockfile 适配器会在 OS 临时目录写一份临时锁文件副本（用后即删）。engineering-kit 的离线消费者验证门随之把第三方闭包推导从单包闭包机械扩展为三个 Foundation 包的完整生产闭包（真实身份去重、npm: 别名感知、range-scoped override selector），使评审决策持续对着真实安装字节被验证。
- 保持机制纯度：不执行被扫描文件、无模型调用、无网络；永不跟随符号链接。

### 升级说明

0.5.0 是 FND-ADR-010/011 harness 线。机制导入使用 HARNESS_CAPABILITIES 公布的稳定能力名；structured-scan 策略必须通过契约规格 1.5.0 的 structured-scan-policy 契约校验。
<!-- release-skill:changelog:end version=0.5.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.4.0 locale=zh-CN baseline=sha256:dafaa1100bf6163a28d53fc982a30e8325d8bd3cab43bbb6daf2e6002befa2c1 -->
## [0.4.0] - 2026-08-16

本版在稳定 Harness 面上新增五项有限封闭语义机制与 token-lock 原语（FND-ADR-009），HARNESS_CAPABILITIES 从 9 项增至 16 项，并随附 rename-directory-no-replace 原生预编译候选。

### 新增

- 新增五项有限封闭语义机制（FND-ADR-009）：冻结基线物化 + contentGuard、通用只读 chokepoint、策略化表面扫描、确定性 token 上界估算与通用上限守卫。
- 新增 token-lock 原语：独占 token 文件发布与摘要复验。
- HARNESS_CAPABILITIES 从 9 项增至 16 项，覆盖上述新机制。
- 新增 rename-directory-no-replace 候选：覆盖 darwin-arm64、darwin-x64、linux-arm64-gnu、linux-x64-gnu 的原生预编译 no-replace 目录改名 addon，附带发布 receipt 与 SBOM。

### 变更

- 保持 0.3.0 交付的 Quickstart Profile v2 Task/Result 交换校验：path-backed output 与 evidence 重算真实字节、拒绝重复 Resource id、evidence 精确绑定逐项复验。
- 方法选择、重试策略与领域结果解释继续归消费者所有。

### 升级说明

0.4.0 已发布到 npm 与 public 镜像仓。candidate 子路径必须精确锁定 0.4.0；机制导入使用 HARNESS_CAPABILITIES 公布的稳定能力名。
<!-- release-skill:changelog:end version=0.4.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.3.0 locale=zh-CN baseline=sha256:b635e4170d3f7ac634e59f612939683ab04727f87101790d9a9f5613ea38fcfe -->
## [0.3.0] - 2026-08-12

本源码候选版把 Quickstart Profile Harness 更新为 v2 Task/Result 交换校验，同时不接管消费者语义。

### 新增

- 对 path-backed output 与 evidence 重算真实字节摘要，并拒绝 observation、output、evidence 之间重复的 Resource id。
- 逐项复验 operation 身份、Task digest、run/stage/attempt 字段和 evidence 精确绑定集合。

### 变更

- 替换与 0.2.1 不兼容的 candidate 面；仍依赖 v1 的消费者必须继续精确锁定 0.2.1。
- 方法选择、重试策略与领域结果解释继续归消费者所有。

### 升级说明

0.3.0 当前只是本地、未发布的源码候选。candidate 子路径必须精确锁定包版本，采用前需更新 v1 交换生产方。
<!-- release-skill:changelog:end version=0.3.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.2.1 locale=zh-CN baseline=sha256:2f2c74ab9dcf0f1a84872743bf203eb43d15c5e722e823e670e8d81ca5f7de65 -->
## [0.2.1] - 2026-08-10

本版新增 Quickstart Profile 候选交换辅助函数，并为包发布文档提供完整英文版与简体中文版。

### 新增

- 新增候选辅助函数，用于创建并复验 observation Resource、构造 Task、封装 Result，并在 Result 未精确绑定 Task 与关联字段时失败关闭。
- 新增完整的英文与简体中文包文档，并补充智能体快速参考章节。

### 变更

- 使用同一份双语版本化说明源管理当前 README 与 CHANGELOG 的发布区域。
- 项目 NOTICE 与 Apache-2.0 LICENSE 分开分发。

### 升级说明

候选辅助函数不改变稳定 Harness API，也不引入生命周期、重试、编排、模型调用、网络或 Git 写入语义。
<!-- release-skill:changelog:end version=0.2.1 locale=zh-CN -->
