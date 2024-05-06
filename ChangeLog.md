# ChangeLog

## version: 1.3.0

*2024-05*

RMVL master 五一假期更新

### 更新内容

**核心功能变更**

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

[[images/opcua.png]]

- 服务器支持修改名称，并完善例程 [#67](https://github.com/cv-rmvl/rmvl/pull/67)
- 添加自定义命名空间 [#72](https://github.com/cv-rmvl/rmvl/pull/72)
- 兼容 v1.14.0 的 open62541 [#87](https://github.com/cv-rmvl/rmvl/pull/87)

**扩展功能变更**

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

RMVL master 3月稳定性更新

### 更新内容

**核心功能变更**

[[images/rmvl-modules.png]]

- 完善 CMake 阶段的语言特性测试 [#59](https://github.com/cv-rmvl/rmvl/pull/59)
- 以 GCC 7 作为 RMVL 支持的最低标准 [#60](https://github.com/cv-rmvl/rmvl/pull/60)

**OPC UA 支持**

[[images/opcua.png]]

- 解决 `C/S` 以及 `Pub/Sub` 的所有内存泄漏问题，缩短因初始化配置导致的通信延迟 [#56](https://github.com/cv-rmvl/rmvl/pull/56)
- 添加服务器与客户端的例程 [#61](https://github.com/cv-rmvl/rmvl/pull/61)

**硬件设备**

[[images/toolbox.png]]

- HikCamera 修复触发功能 [#57](https://github.com/cv-rmvl/rmvl/pull/57)

**扩展功能变更**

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

RMVL master 春节更新

### 更新内容

**核心功能变更**

[[images/rmvl-modules.png]]

- `GyroData` 的数据导出导入改为文本文件 [#38](https://github.com/cv-rmvl/rmvl/issues/38)
- 新增数值计算模块，包括但不限于函数插值、函数拟合、常微分方程数值解…… [#48](https://github.com/cv-rmvl/rmvl/pull/48), [#54](https://github.com/cv-rmvl/rmvl/pull/54)
- 解决 SerialPort 的 Bug [#51](https://github.com/cv-rmvl/rmvl/issues/51)
- 文档更新 [#43](https://github.com/cv-rmvl/rmvl/pull/43)

**硬件设备**

[[images/toolbox.png]]

- 重构相机模块，改为 pImpl 管理 [#46](https://github.com/cv-rmvl/rmvl/pull/46), [#50](https://github.com/cv-rmvl/rmvl/pull/50)
- 新增 OPT 相机设备二次开发库 [#47](https://github.com/cv-rmvl/rmvl/pull/47)

**OPC UA 支持**

[[images/opcua.png]]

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

稳定性更新

### 更新内容

**核心功能变更**

[[images/rmvl-modules.png]]

- 删除 `modules/para` 部分，调整参数读取机制 [#34](https://github.com/cv-rmvl/rmvl/pull/34)

**OPC UA 支持**

[[images/opcua.png]]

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

RMVL master 秋季更新

### 更新内容

**核心功能变更**

[[images/rmvl-modules.png]]

- 架构更新
  - `autoaim` / `extra` 重命名 [#12](https://github.com/cv-rmvl/rmvl/pull/12)

- 文档更新 [#2](https://github.com/cv-rmvl/rmvl/pull/2) [#4](https://github.com/cv-rmvl/rmvl/pull/4) [#15](https://github.com/cv-rmvl/rmvl/pull/15) [#16](https://github.com/cv-rmvl/rmvl/pull/16) [#17](https://github.com/cv-rmvl/rmvl/pull/17) [#22](https://github.com/cv-rmvl/rmvl/pull/22)
- 为数据组件添加指向常量的共享指针别名 [#9](https://github.com/cv-rmvl/rmvl/pull/9)
- 增加视觉标签 `AprilTag` 识别模块 [#11](https://github.com/cv-rmvl/rmvl/pull/11) [#19](https://github.com/cv-rmvl/rmvl/pull/19)
- 新版定时模块 `Timer` [#23](https://github.com/cv-rmvl/rmvl/pull/23)
- 删除不被使用的文件 [#31](https://github.com/cv-rmvl/rmvl/pull/31)

**硬件设备**

[[images/toolbox.png]]

- 新增光源控制器二次开发库 `light` [#18](https://github.com/cv-rmvl/rmvl/pull/18)

**OPC UA 支持**

[[images/opcua.png]]

- 基于 open62541 的 OPC UA 支持库 [#27](https://github.com/cv-rmvl/rmvl/pull/27) [#30](https://github.com/cv-rmvl/rmvl/pull/30)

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

RMVL master 2023赛季RMUC

### 贡献者

<details>
<summary>rmvl (1 contributor)</summary>

```
git shortlog --no-merges -ns 1.0.0
     2  zhaoxi
```

</details>