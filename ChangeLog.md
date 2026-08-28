# ChangeLog 更新日志

## version: 2.5.0

*2026-08*

RMVL 2.x 夏季更新已发布

### 更新内容

**主要功能**

[[images/rmvl-modules.png]]

- CMake 构建系统更新
  - 完善 `BUILD_WORLD` 编译选项 [#333](https://github.com/cv-rmvl/rmvl/pull/333)
  - RMVLConfig.cmake 将自动完成 C++ 版本的设置 [#353](https://github.com/cv-rmvl/rmvl/pull/353)
- 新增日志模块 `logger` [#385](https://github.com/cv-rmvl/rmvl/pull/385)
- 新增导航框架与系统 `nav`
  - 基础导航与坐标变换系统 [#388](https://github.com/cv-rmvl/rmvl/pull/388)
  - 接入无 ROS 视觉里程计与 SLAM 后端 [#393](https://github.com/cv-rmvl/rmvl/pull/393)
- `lpss` 模块更新
  - ISO 标准化
    - 语法标准化，减少由实现定义或未定义行为导致的潜在问题 [#337](https://github.com/cv-rmvl/rmvl/pull/337), [#358](https://github.com/cv-rmvl/rmvl/issues/358)
    - 修复未使用变量的编译警告 [#359](https://github.com/cv-rmvl/rmvl/issues/359)
  - 中间件更新
    - 增加异步版本的 Service/Client 支持 [#374](https://github.com/cv-rmvl/rmvl/pull/374), [#375](https://github.com/cv-rmvl/rmvl/pull/375), [#377](https://github.com/cv-rmvl/rmvl/pull/377), [#382](https://github.com/cv-rmvl/rmvl/pull/382)
  - 工具更新
    - 集成并适配 KDL 运动学库 [#331](https://github.com/cv-rmvl/rmvl/pull/331), [#332](https://github.com/cv-rmvl/rmvl/pull/332), [#346](https://github.com/cv-rmvl/rmvl/pull/346)
    - 提供 `lpss::now` 函数以获取当前时间戳 [#340](https://github.com/cv-rmvl/rmvl/pull/340)
    - 新增 RobotController 以提供组件化的控制功能 [#342](https://github.com/cv-rmvl/rmvl/pull/342)
    - 增加共享内存通道的支持 [#357](https://github.com/cv-rmvl/rmvl/pull/357)
  - MTP 协议更新
    - 更新至 MT02 但<u>**无法向下兼容**</u> [#356](https://github.com/cv-rmvl/rmvl/pull/356)
  - 其他
    - 增加 SIGTERM 信号处理 [#381](https://github.com/cv-rmvl/rmvl/pull/381)
- `core` 模块更新
  - 增加 YAML 数据读写功能 [#390](https://github.com/cv-rmvl/rmvl/pull/390)
- `algorithm` 模块更新
  - 约束非线性优化算法增加 SQP 功能 [#231](https://github.com/cv-rmvl/rmvl/issues/373)
  - 调整 math.hpp 中头文件包含顺序 [#344](https://github.com/cv-rmvl/rmvl/pull/344)
  - 增加 IEKF 紧耦合迭代扩展卡尔曼滤波器 [#348](https://github.com/cv-rmvl/rmvl/issues/348)
- `io` 模块更新
  - 修复 io 模块资源类所有权和异步 I/O 问题 [#352](https://github.com/cv-rmvl/rmvl/pull/352)
  - IPC 模块更新
    - 共享内存并发初始化竞态问题修复 [#378](https://github.com/cv-rmvl/rmvl/pull/378)
  - 传输层、网络层更新
    - Socket 增加 `multiwrite` 和 `multiread` 方法以支持多缓冲区的读写 [#349](https://github.com/cv-rmvl/rmvl/pull/349)
    - 增加 MTU 获取功能 [#354](https://github.com/cv-rmvl/rmvl/pull/354)
    - 增加 SSL/TLS 支持 [#277](https://github.com/cv-rmvl/rmvl/issues/277)
    - Webapp 功能更新 [#379](https://github.com/cv-rmvl/rmvl/pull/379), [#380](https://github.com/cv-rmvl/rmvl/pull/380)
  - 应用层更新
    - 增加 HTTP Server 可执行程序 [#364](https://github.com/cv-rmvl/rmvl/pull/364)
    - CORS 中间件增加 OPTIONS 请求过滤 [#368](https://github.com/cv-rmvl/rmvl/pull/368)
    - 对于 `statics` 中间件以及 `sendFile` 函数，增强文件处理（路由）功能 [#372](https://github.com/cv-rmvl/rmvl/pull/372)
- `ml` 模块更新
  - 修复分类网络返回值抛出 bad_any_cast 异常的错误 [#355](https://github.com/cv-rmvl/rmvl/pull/355)
  - ort 模块取消多态结构，改为纯继承关系 [#384](https://github.com/cv-rmvl/rmvl/pull/384)
- 第三方模块更新
  - 增加 `rapidyaml` 支持 [#387](https://github.com/cv-rmvl/rmvl/pull/387)
- 兼容性更新
  - 增加 OpenCV 5.x 系列支持 [#366](https://github.com/cv-rmvl/rmvl/pull/366)
- 文档更新 [#326](https://github.com/cv-rmvl/rmvl/pull/326), [#328](https://github.com/cv-rmvl/rmvl/issues/328), [#335](https://github.com/cv-rmvl/rmvl/pull/335), [#341](https://github.com/cv-rmvl/rmvl/pull/341), [#343](https://github.com/cv-rmvl/rmvl/pull/343), [#347](https://github.com/cv-rmvl/rmvl/pull/347), [#351](https://github.com/cv-rmvl/rmvl/pull/351), [#360](https://github.com/cv-rmvl/rmvl/pull/360), [#365](https://github.com/cv-rmvl/rmvl/pull/365), [#383](https://github.com/cv-rmvl/rmvl/pull/383), [#392](https://github.com/cv-rmvl/rmvl/pull/392)

**平台与 CI/CD 支持**

[[images/rmvl-platform.png]]

- Windows 平台支持
  - 支持 VS 2026 编译工具链 [#327](https://github.com/cv-rmvl/rmvl/issues/327), [#329](https://github.com/cv-rmvl/rmvl/pull/329)
  - 补充 MSVC 下游编译兼容选项 [#389](https://github.com/cv-rmvl/rmvl/pull/389)
- ARM 架构支持
  - 修复 htons 和 ntohs 为宏时，编译报错的问题 [#345](https://github.com/cv-rmvl/rmvl/pull/345)
- Github Actions
  - 增加 Ubuntu 26.04 CI/CD 支持
  - KDT 集成测试平台更新 [#376](https://github.com/cv-rmvl/rmvl/issues/376)
  - 非 Windows 平台开启 `CPACK_SET_DESTDIR` [#394](https://github.com/cv-rmvl/rmvl/pull/394)

**OPC UA 支持**

[[images/rmvl-opcua.png]]

- 所有功能增加 `ua` 命名空间 [#350](https://github.com/cv-rmvl/rmvl/pull/350)
- 适配 open62541-1.5.x [#361](https://github.com/cv-rmvl/rmvl/pull/361)

**语言及 IDL 支持**

[[images/rmvl-language.png]]

- `*.para` 更新
  - 增加 cv::Rect 支持 [#336](https://github.com/cv-rmvl/rmvl/pull/336)
  - YAML 加载改为使用 `rm::yaml`，取消 OpenCV 的强制依赖 [#391](https://github.com/cv-rmvl/rmvl/pull/391)
- `*.msg` 更新
  - 增加 JSON 序列化支持 [#338](https://github.com/cv-rmvl/rmvl/pull/338)
  - 重新设计 Time 接口 [#340](https://github.com/cv-rmvl/rmvl/pull/340)
  - 支持 duration 内置消息类型 [#386](https://github.com/cv-rmvl/rmvl/pull/386)
- Python 绑定更新
  - `opcua` 模块的 Python 绑定功能**_被移除_** [#350](https://github.com/cv-rmvl/rmvl/pull/350)
  - 降低 Pybind 生成耗时 [#371](https://github.com/cv-rmvl/rmvl/pull/371)

**硬件设备支持库**

[[images/rmvl-hardware.png]]

- `light` 模块更新
  - Hik 光源控制器所有方法改为 noexcept [#334](https://github.com/cv-rmvl/rmvl/pull/334)

### 贡献者

<details>
<summary>rmvl (3 contributors)</summary>

```
git shortlog --no-merges -ns 2.4.0..2.5.0
    69  zhaoxi
     7  Nq139
     1  Bella
```

</details>

## version: 1.5.3

*2026-08*

RMVL 1.x 夏季更新已发布，错误修复、优化和其他新功能已移植到 RMVL 2.5.0

## version: 2.4.0

*2026-03*

RMVL 2.x 春季更新已发布

### 更新内容

**主要功能**

[[images/rmvl-modules.png]]

- `io` 模块更新
  - IPC 增加共享内存支持 [#278](https://github.com/cv-rmvl/rmvl/issues/278)
  - 增加 `ip::Networkv4` 与 `ip::Networkv6` 类以支持获取网络接口信息 [#285](https://github.com/cv-rmvl/rmvl/pull/285)
  - 拆解 Socket 类，移除 Unix Domain Socket 支持，重新增设 StreamSocket 和 DgramSocket 类 [#276](https://github.com/cv-rmvl/rmvl/pull/276)
  - Socket 增加 setsockopt 类似的 `setOption` 功能 [#279](https://github.com/cv-rmvl/rmvl/issues/279), [#281](https://github.com/cv-rmvl/rmvl/pull/281)
  - Socket 增加同步非阻塞的构造接口 [#293](https://github.com/cv-rmvl/rmvl/issues/293)
  - Webapp HTTP 后端框架统一并增加 `statics` 中间件 [#268](https://github.com/cv-rmvl/rmvl/pull/268)
  - Webapp HTTP 后端框架增加路由支持 [#271](https://github.com/cv-rmvl/rmvl/pull/271)
  - 增加 Websocket 支持 [#303](https://github.com/cv-rmvl/rmvl/pull/303)
  - 一些错误修复 [#288](https://github.com/cv-rmvl/rmvl/issues/288), [#322](https://github.com/cv-rmvl/rmvl/pull/322), [#323](https://github.com/cv-rmvl/rmvl/pull/323)
- 新增轻量发布订阅服务 `lpss` 支持，LPSS 是参考 DDS/RTPS 的以数据为中心的基于 UDP 的发布订阅框架，内置自研 NDP、EDP 与 MTP 协议 [#296](https://github.com/cv-rmvl/rmvl/pull/296), [#299](https://github.com/cv-rmvl/rmvl/pull/299), [#304](https://github.com/cv-rmvl/rmvl/pull/304), [#309](https://github.com/cv-rmvl/rmvl/pull/309), [#310](https://github.com/cv-rmvl/rmvl/pull/310), [#311](https://github.com/cv-rmvl/rmvl/pull/311), [#314](https://github.com/cv-rmvl/rmvl/pull/314), [#318](https://github.com/cv-rmvl/rmvl/pull/318), [#321](https://github.com/cv-rmvl/rmvl/pull/321)
  - 内置 `std`、`geometry`、`sensor`、`viz` 和 `motion` 共 5 类分组的消息类型支持，并提供必要的转换函数 [#297](https://github.com/cv-rmvl/rmvl/pull/297), [#302](https://github.com/cv-rmvl/rmvl/pull/302), [#313](https://github.com/cv-rmvl/rmvl/pull/313), [#315](https://github.com/cv-rmvl/rmvl/pull/315), [#317](https://github.com/cv-rmvl/rmvl/pull/317), [#319](https://github.com/cv-rmvl/rmvl/pull/319)
  - 增加异步版本的 LPSS 功能，并增设异步版本专属的 `lpss::async::Timer` 类 [#301](https://github.com/cv-rmvl/rmvl/pull/301), [#316](https://github.com/cv-rmvl/rmvl/pull/316)
  - 过长的 MTP 报文载荷具备自动执行 UDP 数据分片的能力 [#306](https://github.com/cv-rmvl/rmvl/pull/306)
  - 初步增加机器人规划支持（目前仅支持正运动学解算） [#324](https://github.com/cv-rmvl/rmvl/pull/324)
- 第三方模块更新
  - 增加 `json` 支持 [#269](https://github.com/cv-rmvl/rmvl/pull/269), [#283](https://github.com/cv-rmvl/rmvl/pull/283)
  - 增加 `fmt` 支持 [#282](https://github.com/cv-rmvl/rmvl/issues/282)
  - 增加 `tinyxml2` 的 XML 解析支持 [#320](https://github.com/cv-rmvl/rmvl/pull/320)
- 文档更新 [#272](https://github.com/cv-rmvl/rmvl/pull/272), [#284](https://github.com/cv-rmvl/rmvl/pull/284), [#286](https://github.com/cv-rmvl/rmvl/pull/286), [#287](https://github.com/cv-rmvl/rmvl/pull/287), [#291](https://github.com/cv-rmvl/rmvl/issues/291), [#312](https://github.com/cv-rmvl/rmvl/pull/312), [#325](https://github.com/cv-rmvl/rmvl/pull/325)
- 其他错误修复 [#267](https://github.com/cv-rmvl/rmvl/pull/267)

**平台与 CI/CD 支持**

[[images/rmvl-platform.png]]

- `run_in` 更新
  - 增加 Tronlong T507 编译镜像的支持 **_（注意 Docker 镜像占用的存储空间较大）_** [#290](https://github.com/cv-rmvl/rmvl/pull/290)

**OPC UA 支持**

[[images/rmvl-opcua.png]]

- 重命名 Server 与 Client 以防止命名冲突 [#270](https://github.com/cv-rmvl/rmvl/pull/270)
- 移除 `TransportID` [#274](https://github.com/cv-rmvl/rmvl/pull/274)
- 增加支持路径搜索的方法调用 [#298](https://github.com/cv-rmvl/rmvl/pull/298)

**语言及 IDL 支持**

[[images/rmvl-language.png]]

- 增加 HTTP 应用层的 Python 支持 [#275](https://github.com/cv-rmvl/rmvl/pull/275)
- `*.para` 的相关自动生成文件将防止变量、文件名字冲突的情况 [#295](https://github.com/cv-rmvl/rmvl/pull/295)

**硬件设备支持库**

[[images/rmvl-hardware.png]]

- 相机参数设置方式修改为按类型重载的 `set` 以及触发事件的 `trigger` [#300](https://github.com/cv-rmvl/rmvl/pull/300)

**扩展功能**

[[images/rmvl-extra.png]]

- 功能模块
  - 取消所有虚函数和抽象类（同步更改 Python 绑定），每个类允许有各自独立的接口、返回值 [#305](https://github.com/cv-rmvl/rmvl/issues/305)（这会导致功能模块无法继续向下兼容，由于接口发生较大变动，使用前请务必查看相关文档和示例代码）

### 贡献者

<details>

<summary>rmvl (3 contributors)</summary>

```
git shortlog --no-merges -ns 2.3.0..2.4.0
    60  zhaoxi
     3  nq139
     1  Cccolt
```

</details>

## version: 2.3.0

*2025-09*

RMVL 2.x 秋季更新已发布

### 更新内容

**主要功能**

[[images/rmvl-modules.png]]

- 新增数据 IO 与通信模块 `io`，包含以下内容：[#240](https://github.com/cv-rmvl/rmvl/issues/240), [#265](https://github.com/cv-rmvl/rmvl/pull/265)
  - 新的基于 C++20 的异步协程框架，包含调度器、等待器、协程任务和异步定时器 [#258](https://github.com/cv-rmvl/rmvl/issues/258)
  - 完善的链路层设施：串口通信模块（支持同步阻塞、同步非阻塞、异步非阻塞）[#261](https://github.com/cv-rmvl/rmvl/issues/261)
  - 完善的 IPC 设施：管道、消息队列、UDS（支持同步阻塞、异步非阻塞）[#262](https://github.com/cv-rmvl/rmvl/issues/262)
  - 新的网络层设施：Socket、Acceptor、Connector（支持同步阻塞、异步非阻塞）[#259](https://github.com/cv-rmvl/rmvl/issues/259)
  - 新的应用层设施：requests 同步/异步请求工具，Webapp HTTP 异步后端框架 [#260](https://github.com/cv-rmvl/rmvl/issues/260)
- `core` 与其他核心功能更新
  - PIMPL 移除不完整类型删除器 [#233](https://github.com/cv-rmvl/rmvl/pull/233), [#246](https://github.com/cv-rmvl/rmvl/pull/246)
  - 调整 `rm::Exception` 异常抛出的输出内容 [#236](https://github.com/cv-rmvl/rmvl/pull/236)
- `algorithm` 算法模块
  - 数值计算模块错误修复 [#234](https://github.com/cv-rmvl/rmvl/pull/234)
  - 增加约束非线性函数的 Lagrange 乘子法求解方式 [#266](https://github.com/cv-rmvl/rmvl/pull/266)
- 第三方模块更新
  - `apriltag` 更新至 3.4.3 [#235](https://github.com/cv-rmvl/rmvl/pull/235)（详情见 [AprilRobotics/apriltag@v3.4.3](https://github.com/AprilRobotics/apriltag/releases/tag/v3.4.3)）
  - 修改 `Eigen3` 库的使用方式 [#250](https://github.com/cv-rmvl/rmvl/pull/250), [#251](https://github.com/cv-rmvl/rmvl/pull/251)
  - 在构建时会自动安装 ONNX-Runtime 对应的头文件与库文件 [#253](https://github.com/cv-rmvl/rmvl/pull/253)
- 构建系统更新
  - CMake 支持用户自定义不低于 17 的 C++ 版本 [#243](https://github.com/cv-rmvl/rmvl/pull/243)
  - 增加 `ENABLE_RUNIN` Option 变量，以支持 Run In 编译镜像功能 [#247](https://github.com/cv-rmvl/rmvl/pull/247)
  - 更直观的 CMake 构建信息提示 [#263](https://github.com/cv-rmvl/rmvl/pull/263)
- 文档更新 [#223](https://github.com/cv-rmvl/rmvl/pull/223), [#229](https://github.com/cv-rmvl/rmvl/pull/229), [#238](https://github.com/cv-rmvl/rmvl/pull/238), [#241](https://github.com/cv-rmvl/rmvl/pull/241), [#264](https://github.com/cv-rmvl/rmvl/pull/264)

**平台与 CI/CD 支持**

[[images/rmvl-platform.png]]

- Windows 平台支持
  - 修复 Windows 平台相机示例 `<chrono>` 头文件缺失的问题 [#249](https://github.com/cv-rmvl/rmvl/pull/249)
- Github Actions
  - 增加 ARM 的编译支持，增加全平台打包支持 [#239](https://github.com/cv-rmvl/rmvl/issues/239), [#244](https://github.com/cv-rmvl/rmvl/pull/244), [#245](https://github.com/cv-rmvl/rmvl/pull/245)
- 新增 Run In 编译镜像解析工具，并添加至构建系统中，目前支持 `u22` 和 `u24` 两个平台的全功能编译 [#247](https://github.com/cv-rmvl/rmvl/pull/247)

**OPC UA 支持**

[[images/rmvl-opcua.png]]

- 异步模型相关功能与简化
  - 事件监视功能错误修复与优化 [#224](https://github.com/cv-rmvl/rmvl/pull/224)
  - 客户端定时器回调函数简化，移除 `rm::ClientView` 的参数传入 [#226](https://github.com/cv-rmvl/rmvl/pull/226)
- 地址空间模型相关类
  - 统一变量节点的字符串字面量转换构造函数与 `std::string` 转换构造函数 [#228](https://github.com/cv-rmvl/rmvl/pull/228)
  - 变量（类型）节点新增初始化列表的转换构造函数 [#230](https://github.com/cv-rmvl/rmvl/pull/230)
  - 单一元素的 `std::vector` 不再会被推导为标量类型 [#242](https://github.com/cv-rmvl/rmvl/pull/242)

**语言及 IDL 支持**

[[images/rmvl-language.png]]

- 移除用户定义转换函数的 Python 绑定，相关功能由 `RMVL_W_SUBST` 宏替代 [#227](https://github.com/cv-rmvl/rmvl/pull/227)
- 参数模块
  - 移除废弃成员函数，读写函数保证线程安全，参数规范文件 `*.para` 的解析将保留注释中的空格 [#252](https://github.com/cv-rmvl/rmvl/pull/252)

**硬件设备支持库**

[[images/rmvl-hardware.png]]

- 构建 OPT 光源控制库后将自动安装对应 `libOPTLightControl.so` [#222](https://github.com/cv-rmvl/rmvl/pull/222)
- 相机模块增加从对应参数类设置相机参数的 `load` 方法 [#248](https://github.com/cv-rmvl/rmvl/issues/248), [#254](https://github.com/cv-rmvl/rmvl/pull/254)

**扩展功能**

[[images/rmvl-extra.png]]

- 数据组件
  - 移除大部分冗余的构造函数，强制保证使用标准的工厂函数 [#225](https://github.com/cv-rmvl/rmvl/pull/225)
  - `feature` 模块变更
    - `anchor` 模块矩形特征增加新的筛选条件 [#232](https://github.com/cv-rmvl/rmvl/pull/232)

### 贡献者

<details>

<summary>rmvl (2 contributors)</summary>

```
git shortlog --no-merges -ns 2.2.0..2.3.0
    41  zhaoxi
     2  liangsuiban888
```

</details>

## version: 1.5.2

*2025-09*

RMVL 1.x 秋季更新已发布，错误修复、优化和其他新功能已移植到 RMVL 2.3.0

## version: 2.2.0

*2025-02*

RMVL 2.x 春节更新，后续版本将每半年更新一次

### 更新内容

**主要功能**

[[images/rmvl-modules.png]]

- `core` 模块
  - 有关定时器模块的新休眠函数 [#217](https://github.com/cv-rmvl/rmvl/pull/217)

- `algorithm` 算法模块
  - 数值计算与优化算法的性能优化 [#207](https://github.com/cv-rmvl/rmvl/pull/207)
  - 新的 `rm::FuncNds` 函数 [#213](https://github.com/cv-rmvl/rmvl/issues/213), [#215](https://github.com/cv-rmvl/rmvl/pull/215)

**OPC UA 支持**

[[images/rmvl-opcua.png]]

- 异步模型相关功能与简化
  - 增加数据源变量类型，并同步相关类的支持 [#203](https://github.com/cv-rmvl/rmvl/pull/203), [#206](https://github.com/cv-rmvl/rmvl/pull/206)
  - 简化事件触发，事件发出者统一为 `rm::nodeServer` [#204](https://github.com/cv-rmvl/rmvl/pull/204)
  - 简化方法节点的回调函数 [#205](https://github.com/cv-rmvl/rmvl/pull/205), [#216](https://github.com/cv-rmvl/rmvl/pull/216)
- 地址空间模型相关类
  - 变量（类型）节点支持从字符串字面量的转换构造 [#218](https://github.com/cv-rmvl/rmvl/pull/218)

**平台与 CI/CD 支持**

[[images/rmvl-platform.png]]

- 库文件后缀仅在 MSVC 编译工具链下生效 [#219](https://github.com/cv-rmvl/rmvl/pull/219)

**扩展功能**

[[images/rmvl-extra.png]]

- 基于字符串的新的运行时状态类型系统 `StateInfo` ，用于替换原有的 `RMStatus` [#208](https://github.com/cv-rmvl/rmvl/issues/208), [#209](https://github.com/cv-rmvl/rmvl/pull/209), [#210](https://github.com/cv-rmvl/rmvl/pull/210), [#212](https://github.com/cv-rmvl/rmvl/pull/212)
- 数据组件相关
  - 简化 `rune` 模块的角点包含数据 [#211](https://github.com/cv-rmvl/rmvl/pull/211)
  - 为数据组件增加可供修改的获取运行时状态类型的方法 `state` [#214](https://github.com/cv-rmvl/rmvl/pull/214)
  - 增加支持圆形、矩形以及十字交叉特征的定位点模块 [#220](https://github.com/cv-rmvl/rmvl/issues/220), [#221](https://github.com/cv-rmvl/rmvl/pull/221)

### 贡献者

<details>
<summary>rmvl (3 contributors)</summary>

```
git shortlog --no-merges -ns 2.1.1..2.2.0
    18  zhaoxi
     1  Cccolt
     1  tp0108
```

</details>

## version: 1.5.1

*2025-02*

RMVL 1.x 春节更新，错误修复、优化和其他新功能已移植到 RMVL 2.2.0

## version: 2.1.1

*2024-12*

RMVL 2.x 平台兼容性更新已发布

### 更新内容

**主要功能**

[[images/rmvl-modules.png]]

- 数据 IO 与通信更新 `(core)`
  - 串口库支持直接的字符串 IO [#197](https://github.com/cv-rmvl/rmvl/pull/197)
- 增加 `BUILD_WORLD` 编译选项，以包装成单独的动态库、静态库 `rmvl_world.*` [#202](https://github.com/cv-rmvl/rmvl/pull/202)

**平台与 CI/CD 支持**

[[images/rmvl-platform.png]]

- 增加 CPack 相关配置，支持 Windows (\*.exe) 和 Debian 系 Linux 发行版 (\*.deb) 的安装包 [#200](https://github.com/cv-rmvl/rmvl/pull/200)
- 增加 Windows 执行器 [#201](https://github.com/cv-rmvl/rmvl/pull/201)

**硬件设备支持库**

[[images/rmvl-hardware.png]]

- 增加海康机器人 RS-232 光源控制库 [#198](https://github.com/cv-rmvl/rmvl/pull/198), [#200](https://github.com/cv-rmvl/rmvl/pull/200)

### 贡献者

<details>
<summary>rmvl (2 contributors)</summary>

```
git shortlog --no-merges -ns 2.1.0..2.1.1 
     8  zhaoxi
     3  Cccolt
```

</details>

## version: 2.1.0

*2024-11*

RMVL 2.x 秋季更新已发布

### 更新内容

**主要功能**

[[images/rmvl-modules.png]]

- `algorithm` 算法模块更新
  - 增加 Munkres 多目标匹配求解器 [#163](https://github.com/cv-rmvl/rmvl/pull/163)
  - 新增 Levenberg-Marquardt 最优化算法，并添加 Robust 核函数支持 [#167](https://github.com/cv-rmvl/rmvl/pull/167), [#169](https://github.com/cv-rmvl/rmvl/pull/169), [#189](https://github.com/cv-rmvl/rmvl/pull/189)
- 数据 IO 与通信更新 `(core)`
  - 进程间通信支持 [#168](https://github.com/cv-rmvl/rmvl/pull/168)
  - 串口库增加数据读取的阻塞与非阻塞模式，并增加不含头尾帧的数据 IO 接口 [#194](https://github.com/cv-rmvl/rmvl/pull/194)
- 单元测试、性能基准测试相关错误修复 [#166](https://github.com/cv-rmvl/rmvl/pull/166)
- 文档更新 [#170](https://github.com/cv-rmvl/rmvl/pull/170), [#190](https://github.com/cv-rmvl/rmvl/pull/190), [#196](https://github.com/cv-rmvl/rmvl/pull/196)

**语言及 IDL 支持**

[[images/rmvl-language.png]]

- 增加 pybind11 的自动依赖检测，现可直接从 Github 下载缺少的 pybind11 [#165](https://github.com/cv-rmvl/rmvl/pull/165)
- 与 Python 文档生成相关的部分错误修复 [#164](https://github.com/cv-rmvl/rmvl/pull/164)
- 增加对 Python 3.8 版本的支持 [#172](https://github.com/cv-rmvl/rmvl/pull/172)
- 扩展模块增加 Python 支持（包括 `feature`、`combo`、`tracker`、`group` 和 `detector`），尤其是多态相关的支持 [#192](https://github.com/cv-rmvl/rmvl/pull/192)

**OPC UA 支持**

[[images/rmvl-opcua.png]]

- 分别为客户端和服务端增加循环定时器 [#171](https://github.com/cv-rmvl/rmvl/pull/171)

**硬件设备支持库**

[[images/rmvl-hardware.png]]

- 增加大恒图像工业相机库 [#174](https://github.com/cv-rmvl/rmvl/pull/174), [#178](https://github.com/cv-rmvl/rmvl/pull/178), [#184](https://github.com/cv-rmvl/rmvl/pull/184)
- 海康工业相机库增加 GigE 相机支持 [#193](https://github.com/cv-rmvl/rmvl/pull/193)

### 贡献者

<details>
<summary>rmvl (2 contributors)</summary>

```
git shortlog --no-merges -ns 2.0.0..2.1.0
    41  zhaoxi
     1  drawal
```

</details>

## version: 1.5.0

*2024-11*

RMVL 1.x 秋季更新已发布，下文提到的错误修复、优化和其他新功能已移植到 RMVL 2.1.0

这是 RMVL 1.x 系列的最后一个小版本，我们将在未来减少对 RMVL 1.x 的更新，后续基于此版本的改进将以补丁的形式发布。

### 更新内容

**主要功能**

[[images/rmvl-modules.png]]

- 算法相关内容更新
  - 并查集接口简化 [#183](https://github.com/cv-rmvl/rmvl/pull/183)
  - 单通道图二值化错误修复 [#186](https://github.com/cv-rmvl/rmvl/pull/186)
- 修复串口库数据读取的类型错误 [#194](https://github.com/cv-rmvl/rmvl/pull/194)
- 文档更新 [#191](https://github.com/cv-rmvl/rmvl/pull/191)

**OPC UA 支持**

[[images/rmvl-opcua.png]]

- 简化 OPC UA 模块变量节点的构造 [#156](https://github.com/cv-rmvl/rmvl/issues/156)
- 方法、监视等内容支持参数、返回值类型固定的任意可调用对象，包括 `std::function`、Lambda 表达式、函数指针、自定义函数对象，而非原来单一的函数指针 [#157](https://github.com/cv-rmvl/rmvl/issues/157)

**扩展功能**

[[images/rmvl-extra.png]]

- 数据组件相关
  - 简化数据组件成员函数名 [#177](https://github.com/cv-rmvl/rmvl/pull/177), [#180](https://github.com/cv-rmvl/rmvl/pull/180), [#188](https://github.com/cv-rmvl/rmvl/pull/188)
  - `tracker` 模块增加 `invalid` 虚拟函数接口 [#187](https://github.com/cv-rmvl/rmvl/pull/187)
- 识别模块图像传入接口改为 `const`，并同步所有派生识别模块 [#182](https://github.com/cv-rmvl/rmvl/pull/182)

### 贡献者

<details>
<summary>rmvl (1 contributor)</summary>

```
git shortlog --no-merges -ns 1.4.0..1.5.0
    13  zhaoxi
```

</details>

## version: 2.0.0

*2024-08*

多语言、跨平台、低耦合、高兼容的新一代 RMVL 于暑期正式发布，此版本为 RMVL 2.x 系列的首个版本。

### 发布要点

#### 常规更新

- RMVL 增加了对 Windows 平台的支持，包括但不限于 MSVC 编译器下的编译、安装、测试等功能；
- 增加了对 Python (>=3.8) 的支持，使用 C++ 到 Python 的生成器制作了 RMVL 的 Python 接口；
- 以开箱即用的目标继续完善 CMake 构建系统，后续版本会推出有关 CPack 的支持.

#### 架构调整

- RMVL 2.x 与 OpenCV 完全解耦，这也催生出 `algorithm` 模块，将原先 `core` 表示算法的内容迁移至此处

### 更新内容

**主要功能**

[[images/rmvl-modules.png]]

- `core` 模块与 OpenCV 解耦 [#36](https://github.com/cv-rmvl/rmvl/issues/36)
- CMake 功能更新
  - 修改第三方模块 find_package 在 RMVLConfig.cmake 文件中的使用 [#118](https://github.com/cv-rmvl/rmvl/pull/118)
- 增设 `algorithm` 模块，将原先 `core` 模块中可能依赖 OpenCV 的部分迁移至此处，但也同样设置为非强制依赖 OpenCV [#134](https://github.com/cv-rmvl/rmvl/pull/134), [#143](https://github.com/cv-rmvl/rmvl/pull/143)
  - 增加数字信号处理支持 [#83](https://github.com/cv-rmvl/rmvl/issues/83)

- 文档更新 [#145](https://github.com/cv-rmvl/rmvl/pull/145), [#150](https://github.com/cv-rmvl/rmvl/pull/150), [#153](https://github.com/cv-rmvl/rmvl/pull/153)

**平台与 CI/CD 支持**

[[images/rmvl-platform.png]]

- Windows 支持更新 [#115](https://github.com/cv-rmvl/rmvl/pull/115)
- 安装目录对 `MSVC` 特化 [#116](https://github.com/cv-rmvl/rmvl/pull/116)

**语言及 IDL 支持**

[[images/rmvl-language.png]]

- RMVL Paramters 接口定义相关
  - 取消对 OpenCV 的强依赖，并添加无依赖情况下的参数类头文件以及对应安装规则 [#128](https://github.com/cv-rmvl/rmvl/pull/128)
- 增加 Python 支持
  - `core`、`algorithm`、`light` 模块 [#141](https://github.com/cv-rmvl/rmvl/issues/141), [#144](https://github.com/cv-rmvl/rmvl/pull/144), [#146](https://github.com/cv-rmvl/rmvl/pull/146), [#147](https://github.com/cv-rmvl/rmvl/pull/147)
  - `camera` 模块以及参数模块 [#149](https://github.com/cv-rmvl/rmvl/pull/149), [#151](https://github.com/cv-rmvl/rmvl/pull/151)

**OPC UA 支持**

[[images/rmvl-opcua.png]]

- 调整元数据字段创建方式 [#152](https://github.com/cv-rmvl/rmvl/pull/152)

### 贡献者

<details>
<summary>rmvl (2 contributors)</summary>

```
git shortlog --no-merges -ns 1.4.0..2.0.0
    23  zhaoxi
     5  Cccolt
```

</details>

## version: 1.4.0

*2024-08*

RMVL 1.x 暑期更新已发布

### 更新内容

**主要功能**

[[images/rmvl-modules.png]]

- CMake 功能更新
  - 安装时自动包含相关的宏与函数 [#130](https://github.com/cv-rmvl/rmvl/pull/130)
  - 统一添加模块和测试的添加第三方依赖的标志 `EXTERNAL` [#137](https://github.com/cv-rmvl/rmvl/pull/137)
- 数值计算优化与新功能
  - 添加有约束多维最优化、非线性最小二乘求解 [#90](https://github.com/cv-rmvl/rmvl/issues/90)
- 支持 CUDA、TensorRT 和 OpenVINO 选择的新 ort 多态部署库 [#96](https://github.com/cv-rmvl/rmvl/pull/96)
- 文档更新 [#103](https://github.com/cv-rmvl/rmvl/pull/103), [#148](https://github.com/cv-rmvl/rmvl/pull/148)
- 移动熵权法求解器的位置 [#135](https://github.com/cv-rmvl/rmvl/pull/135)

**语言及 IDL 支持**

[[images/rmvl-language.png]]

- RMVL Paramters 接口定义相关
  - `*.para` 支持自定义枚举类型 [#99](https://github.com/cv-rmvl/rmvl/pull/99)
  - 新的成员函数支持与更名 [#139](https://github.com/cv-rmvl/rmvl/pull/139)

**OPC UA 支持**

[[images/rmvl-opcua.png]]

- 简化使用相关
  - 地址空间模型相关类优化 [#91](https://github.com/cv-rmvl/rmvl/pull/91), [#101](https://github.com/cv-rmvl/rmvl/pull/101)
  - 服务器对象释放资源时会停止并自动阻塞线程 [#98](https://github.com/cv-rmvl/rmvl/pull/98)
  - `rm::Argument` 设计为聚合类 [#100](https://github.com/cv-rmvl/rmvl/issues/100)
- 新的包装、地址空间抽象
  - 提供 `UA_NodeId` 的进一步包装 `rm::NodeId` [#92](https://github.com/cv-rmvl/rmvl/pull/92)
  - 提供 `UA_TYPES_<xxx>` 的抽象，即 `rm::DataType` [#132](https://github.com/cv-rmvl/rmvl/pull/132)
- 支持自定义日志等级输出 [#95](https://github.com/cv-rmvl/rmvl/pull/95), [#113](https://github.com/cv-rmvl/rmvl/pull/113)
- 添加不占有所有权的 ServerView 和 ClientView [#102](https://github.com/cv-rmvl/rmvl/pull/102), [#124](https://github.com/cv-rmvl/rmvl/pull/124)
- 客户端支持移除监视项 [#127](https://github.com/cv-rmvl/rmvl/pull/127) 

**扩展功能**

[[images/rmvl-extra.png]]

- 修复 gyro_compensator 模块中子弹飞行时间错误的 Bug [#97](https://github.com/cv-rmvl/rmvl/pull/97)
- 移除 types 的位域 [#129](https://github.com/cv-rmvl/rmvl/pull/129)
- 完善原型模式 [#142](https://github.com/cv-rmvl/rmvl/pull/142)

### 贡献者

<details>
<summary>rmvl (3 contributors)</summary>

```
git shortlog --no-merges -ns 1.3.0..1.4.0
    29  zhaoxi
     3  Cccolt
     1  flynn
```

</details>

## version: 1.3.0

*2024-05*

RMVL 1.x 五一假期更新已发布

### 更新内容

**主要功能**

[[images/rmvl-modules.png]]

- 移除 para 的命名空间别名 [#63](https://github.com/cv-rmvl/rmvl/pull/63)
- CMake 功能更新
  - 导出功能优化 [#64](https://github.com/cv-rmvl/rmvl/pull/64), [#78](https://github.com/cv-rmvl/rmvl/pull/78)
  - 开发中提示相关内容优化 [#74](https://github.com/cv-rmvl/rmvl/pull/74), [#86](https://github.com/cv-rmvl/rmvl/pull/86)
- 增加扩展卡尔曼滤波模块 [#80](https://github.com/cv-rmvl/rmvl/issues/80)
- 数值计算优化与新功能
  - 修改曲线拟合构建法方程的错误写法 [#66](https://github.com/cv-rmvl/rmvl/pull/66)
  - 添加最优化工具库 [#84](https://github.com/cv-rmvl/rmvl/issues/84)
- 合并 `core` 和 `rmath` 模块 [#82](https://github.com/cv-rmvl/rmvl/issues/82)
- 文档更新 [#65](https://github.com/cv-rmvl/rmvl/pull/65), [#69](https://github.com/cv-rmvl/rmvl/pull/69), [#71](https://github.com/cv-rmvl/rmvl/pull/71), [#76](https://github.com/cv-rmvl/rmvl/pull/76), [#77](https://github.com/cv-rmvl/rmvl/pull/77)

**OPC UA 支持**

[[images/rmvl-opcua.png]]

- 服务器支持修改名称，并完善例程 [#67](https://github.com/cv-rmvl/rmvl/pull/67)
- 添加自定义命名空间 [#72](https://github.com/cv-rmvl/rmvl/pull/72)
- 兼容 v1.4.0 的 open62541 [#87](https://github.com/cv-rmvl/rmvl/pull/87)

**扩展功能**

[[images/rmvl-extra.png]]

- 数据组件
  - 为 tracker 模块设计新的 update 接口 [#68](https://github.com/cv-rmvl/rmvl/pull/68)
  - 移除 PlanarTracker 距离滤波的队列，使用单观测量 [#70](https://github.com/cv-rmvl/rmvl/pull/70)
  - 修改所有卡尔曼滤波器中初始化的误差协方差矩阵 [#73](https://github.com/cv-rmvl/rmvl/pull/73)
  - 移除 GyroTracker 不必要的滤波 [#75](https://github.com/cv-rmvl/rmvl/pull/75)
  - 增加原型设计模式，即增加 `clone` 方法 [#10](https://github.com/cv-rmvl/rmvl/issues/10)

### 贡献者

<details>
<summary>rmvl (1 contributor)</summary>

```
git shortlog --no-merges -ns 1.2.1..1.3.0
    30  zhaoxi
```

</details>

## version: 1.2.1

*2024-03*

RMVL 1.x 3月稳定性更新已发布

### 更新内容

**主要功能**

[[images/rmvl-modules.png]]

- 完善 CMake 阶段的语言特性测试 [#59](https://github.com/cv-rmvl/rmvl/pull/59)
- 以 GCC 7 作为 RMVL 支持的最低标准 [#60](https://github.com/cv-rmvl/rmvl/pull/60)

**OPC UA 支持**

[[images/rmvl-opcua.png]]

- 解决 `C/S` 以及 `Pub/Sub` 的所有内存泄漏问题，缩短因初始化配置导致的通信延迟 [#56](https://github.com/cv-rmvl/rmvl/pull/56)
- 添加服务器与客户端的例程 [#61](https://github.com/cv-rmvl/rmvl/pull/61)

**硬件设备支持库**

[[images/rmvl-hardware.png]]

- HikCamera 修复触发功能 [#57](https://github.com/cv-rmvl/rmvl/pull/57)

**扩展功能**

[[images/rmvl-extra.png]]

- RoboMaster 自瞄
  - 重力补偿模块考虑空气阻力 [#55](https://github.com/cv-rmvl/rmvl/pull/55)

以及其他更新

### 贡献者

<details>
<summary>rmvl (1 contributor)</summary>

```
git shortlog --no-merges -ns 1.2.0..1.2.1
    13  zhaoxi
```

</details>

## version: 1.2.0

*2024-02*

RMVL 1.x 春节更新已发布

### 更新内容

**主要功能**

[[images/rmvl-modules.png]]

- `GyroData` 的数据导出导入改为文本文件 [#38](https://github.com/cv-rmvl/rmvl/issues/38)
- 新增数值计算模块，包括但不限于函数插值、函数拟合、常微分方程数值解…… [#48](https://github.com/cv-rmvl/rmvl/pull/48), [#54](https://github.com/cv-rmvl/rmvl/pull/54)
- 解决 SerialPort 的 Bug [#51](https://github.com/cv-rmvl/rmvl/issues/51)
- 文档更新 [#43](https://github.com/cv-rmvl/rmvl/pull/43)

**硬件设备支持库**

[[images/rmvl-hardware.png]]

- 重构相机模块，改为 pImpl 管理 [#46](https://github.com/cv-rmvl/rmvl/pull/46), [#50](https://github.com/cv-rmvl/rmvl/pull/50)
- 新增 OPT 相机设备二次开发库 [#47](https://github.com/cv-rmvl/rmvl/pull/47)

**OPC UA 支持**

[[images/rmvl-opcua.png]]

- opcua-2.0，增加视图节点以及无代理的 PubSub，并同步文档 [#37](https://github.com/cv-rmvl/rmvl/issues/37)

### 贡献者

<details>
<summary>rmvl (2 contributors)</summary>

```
git shortlog --no-merges -ns 1.1.1..1.2.0
    40  zhaoxi
     1  zkkkk1
```

</details>

## version: 1.1.1

*2023-11*

RMVL 1.x 秋季稳定性更新已发布

### 更新内容

**主要功能**

[[images/rmvl-modules.png]]

- 删除 `modules/para` 部分，调整参数读取机制 [#34](https://github.com/cv-rmvl/rmvl/pull/34)

**OPC UA 支持**

[[images/rmvl-opcua.png]]

- 修复 `ObjectType` 的非法访问，并完善单元测试 [#33](https://github.com/cv-rmvl/rmvl/pull/33)
- 添加 opcua 库的使用说明文档 [#39](https://github.com/cv-rmvl/rmvl/pull/39)

### 贡献者

<details>
<summary>rmvl (1 contributor)</summary>

```
git shortlog --no-merges -ns 1.1.0..1.1.1
    11  zhaoxi
```

</details>

## version: 1.1.0

*2023-11*

RMVL 1.x 秋季更新已发布

### 更新内容

**主要功能**

[[images/rmvl-modules.png]]

- 架构更新
  - `autoaim` 重命名为 `extra` [#12](https://github.com/cv-rmvl/rmvl/pull/12)

- 文档更新 [#2](https://github.com/cv-rmvl/rmvl/pull/2), [#4](https://github.com/cv-rmvl/rmvl/pull/4), [#15](https://github.com/cv-rmvl/rmvl/pull/15), [#16](https://github.com/cv-rmvl/rmvl/pull/16), [#17](https://github.com/cv-rmvl/rmvl/pull/17), [#22](https://github.com/cv-rmvl/rmvl/pull/22)

- 新版定时模块 `Timer` [#23](https://github.com/cv-rmvl/rmvl/pull/23)
- 删除不被使用的文件 [#31](https://github.com/cv-rmvl/rmvl/pull/31)

**硬件设备支持库**

[[images/rmvl-hardware.png]]

- 新增光源控制器二次开发库 `light` [#18](https://github.com/cv-rmvl/rmvl/pull/18)

**OPC UA 支持**

[[images/rmvl-opcua.png]]

- 基于 open62541 的 OPC UA 支持库 [#27](https://github.com/cv-rmvl/rmvl/pull/27), [#30](https://github.com/cv-rmvl/rmvl/pull/30)

**扩展功能**

[[images/rmvl-extra.png]]

- 为数据组件添加指向常量的共享指针别名 [#9](https://github.com/cv-rmvl/rmvl/pull/9)
- 增加视觉标签 `AprilTag` 识别模块 [#11](https://github.com/cv-rmvl/rmvl/pull/11), [#19](https://github.com/cv-rmvl/rmvl/pull/19)

以及其他更新

### 贡献者

<details>
<summary>rmvl (1 contributor)</summary>

```
git shortlog --no-merges -ns 1.0.0..1.1.0
     58  zhaoxi
```

</details>

## version: 1.0.0

*2023-08*

RMVL 1.x 夏季更新已发布，2023 赛季 RMUC 部分功能汇总

### 贡献者

<details>
<summary>rmvl (1 contributor)</summary>

```
git shortlog --no-merges -ns 1.0.0
     2  zhaoxi
```

</details>

<details>
<summary>srvl (23 contributors)</summary>

统计数据来自 SRVL 1.0.0 至 3.6.0

```
git shortlog --no-merges -ns
   269  zhaoxi
   163  Cccolt
   150  zhq_zhq
    88  hyj
    86  enemy1205
    76  lynn
    28  22-视觉-黄裕炯
    25  LvLv79
    25  NieveFeng
    15  23-vision-lrp
    12  alexlai2860
    12  fwy
     9  HKCLynn
     7  Faraday
     7  sunflower-knight
     7  杨工
     6  alex
     5  23-Vision-lrp
     5  杨泽霖
     4  Rosen
     4  infantry
     4  范文宇
     4  黄裕炯
```

</details>
