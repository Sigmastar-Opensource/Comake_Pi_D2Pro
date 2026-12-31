# Comake Pi D2Pro 快速上手指南

## 1. 平台简介

### 1.1 Comake

[Comake](https://www.comake.online) 是一站式端边侧 AI 开发服务平台，提供从选型到量产的全链路支持。"Comake Pi" 是 Comake 自研的物理 AI 开发板系列，覆盖从轻智能 AIoT（1T 算力）到视频边缘计算（8T 算力）的场景需求。

### 1.2 Git Web

[Git Web](https://git.sigmastar.com.cn:9090/user/login) 是 Sigmastar 对外提供的代码托管平台。

**平台定位**：

- **代码分发**：对外发布 SDK、示例代码、工具等，供用户下载使用
- **议题反馈**：用户可通过议题功能提交问题、建议或技术咨询

**账号体系**：

[Git Web](https://git.sigmastar.com.cn:9090/user/login) 平台的账号与 Sigmastar Comake 社区（`https://www.comake.online`）打通，用户需先注册 Comake 社区账号后方可登录 Git Web。

> [!NOTE]
> **注意**：本平台为对外只读平台，**不支持用户创建个人仓库或直接提交代码**。

### 1.3 Comake Pi D2Pro

Comake Pi D2Pro 是一套 **面向 SSU9391G 平台的硬件评估与方案验证套件**，由主板（核心板）与底板两部分组成，两者通过两个 100P（DF40 系列）板对板连接器对插装配使用。主板搭载 SSU9391G 主控芯片，集成调试接口，板载 DDR4 ×2、eMMC 与 128Mbit SPI NOR FLASH；底板提供整机对外的电源、显示、摄像头、音频、网络与扩展接口。以下是具体的硬件规格描述。

#### 1.3.1 接口示意图

主板接口示意图（左：正面；右：背面）：

![Comake Pi D2Pro 主板接口模块示意图](mymedia/fig1-1_main_board_interfaces.svg)

底板有 VA、VB 两个版本，两者的差异见 1.3.3 节。

底板（VA）接口示意图（左：正面；右：背面）：

![Comake Pi D2Pro 底板（VA）接口模块示意图](mymedia/fig1-2_base_board_va_interfaces.svg)

底板（VB）接口示意图（左：正面；右：背面）：

![Comake Pi D2Pro 底板（VB）接口模块示意图](mymedia/fig1-3_base_board_vb_interfaces.svg)

#### 1.3.2 接口概览

| 接口（模块） | 名称 | 规格 | 用途（外设） |
| --- | --- | --- | --- |
| SSU9391G | 主控 SoC | ARM 32-bit 平台 | 为设备提供核心计算与控制能力 |
| DDR4 | 内存 | 2 颗 DDR4(512MB+512MB) | 为 SSU9391G 主控提供高速运行内存 |
| eMMC | 存储 | 板载 eMMC(64GB)，customer 分区挂载在 eMMC | 板载数据存储，存放 customer 分区内容 |
| SPI NOR FLASH | 存储 | 128Mbit SPI NOR FLASH，系统启动介质 | 存放 BOOT、KERNEL、rootfs、miservice 等系统分区，支持 NOR 启动 |
| 主板 CN1 | 调试串口接口 | 3P 排针，TTL 电平，波特率 115200，TX / RX / GND | 主板调试串口，连接 SGS Debug Tool 小板查看启动日志、进入 U-Boot 命令行（SGS Debug Tool 小板、Windows PC） |
| 主板 J1 | USB 调试 / 烧录接口 | 24P Type-C，USB3.0（SS 差分对）+ USB2.0（D+ / D-），不支持供电 | 连接 PC 进行 USB 固件升级与调试，不能作为供电入口（USB 数据线、PC） |
| 主板 M1 | 板对板连接器 | 100P 板对板（DF40 系列），MIPI 摄像头 / SD 信号 | 与底板 M2 对插，把底板摄像头、SD 等信号接入主板 |
| 主板 M3 | 板对板连接器 | 100P 板对板（DF40 系列），音频 / 网口 / USB 信号 | 与底板 M1 对插，把底板音频、网口、USB 等信号接入主板 |
| 底板 J1 | 电源接口 | 24P Type-C，VBUS / GND，仅作 5V 电源输入、无数据 | 整机供电入口，为整板提供 5V 电源（5V/2A 电源适配器） |
| 底板 CONG2 | 千兆网口 | 14P RJ45，板载 GPHY，MDI0~3 / LED | 连接网络，支持网络通信与 TFTP 升级（网线） |
| 底板 CON6 | USB2.0 接口 | 4P USB-A，D+ / D- / GND / VBUS，经板对板连接器从主板引出 | 连接 USB 外设（U 盘等 USB 设备） |
| 底板 CON2 | 触摸屏接口 | FPC 座（TOUCH） | 连接触摸屏，实现触摸输入（FPC 排线、触摸屏） |
| 底板 JP163 | MIPI DSI 屏接口 | 40P FPC | 连接 MIPI 屏输出画面（FPC 排线、MIPI 屏） |
| 底板 SJ1 | MIPI 摄像头接口（RX0） | 36P FPC，2-lane（2 数据 + 1 时钟）；仅 VA 版底板有，VB 版无此座 | 连接 MIPI 摄像头采集图像（FPC 排线、摄像头） |
| 底板 SJ2 | MIPI 摄像头接口（RX0） | 36P FPC；VA 版底板为 2-lane（RX0-CH3 ~ 5），VB 版底板为 4-lane（RX0-CH0 ~ 4） | 连接 MIPI 摄像头采集图像（FPC 排线、摄像头） |
| 底板 SJ3 | MIPI 摄像头接口（RX2） | 36P FPC，2-lane（RX2-CH0 ~ 2） | 连接 MIPI 摄像头采集图像（FPC 排线、摄像头） |
| 底板 SJ4 | MIPI 摄像头接口（RX1） | 36P FPC，4-lane（RX1-CH0 ~ 4） | 连接 MIPI 摄像头采集图像（FPC 排线、摄像头） |
| 底板 ACON1 | 麦克风接口 | 2P 座，AIN0+ / AIN0- | 连接模拟麦克风采集音频（麦克风） |
| 底板 ACON4 | 喇叭接口（左声道） | 2P 座，SPL+ / SPL- | 连接左声道喇叭播放音频（喇叭） |
| 底板 ACON5 | 喇叭接口（右声道） | 2P 座，SPR+ / SPR- | 连接右声道喇叭播放音频（喇叭） |
| 底板 J2 | DMIC 接口 | FPC 座 | 连接数字麦克风采集音频（DMIC） |
| 底板 CON1 | 调试串口接口 | 4P 2.0mm，TTL 电平，波特率 115200，GND / RX / TX | 底板调试串口，连接 SGS Debug Tool 小板查看启动日志、进入 U-Boot 命令行（SGS Debug Tool 小板、Windows PC） |
| 底板 JPC1 | GPIO 扩展插针 | 2×8 排针 2.54 | 引出 GPIO 等信号用于扩展外设（杜邦线、扩展模块） |
| 底板 JPC2 | 调试插针 | 2×8 排针 2.54 | 调试信号引出（详见原理图） |
| 底板 J3 | IRCUT 接口 | 2P 1.25，IROUT+ / IROUT- / GND | 连接 IRCUT（IR-CUT 切换器） |
| 底板 GC2 | RTC 电池焊盘 | 2P 焊盘，BETTERY_RTC / GND | 焊接 RTC 电池，断电后保持系统时钟（RTC 电池） |
| 底板 ECON2 | 预留接口 | 4P 1.25 | 预留接口（详见原理图） |
| 底板 ANT | WiFi 天线座 | u.FL，RF / GND | 连接 WiFi 天线（WiFi 天线） |
| 底板 UW1 | WiFi 模块座（预留） | 模块座 | 预留 WiFi 模块（详见原理图） |
| 底板 M1 | 板对板连接器 | 100P 板对板（DF40 系列），音频 / 网口 / USB 信号 | 与主板 M3 对插，把底板音频、网口、USB 等信号接入主板 |
| 底板 M2 | 板对板连接器 | 100P 板对板（DF40 系列），MIPI 摄像头 / SD 信号 | 与主板 M1 对插，把底板摄像头、SD 等信号接入主板 |

#### 1.3.3 底板 VA 与 VB 差异

底板分 VA（丝印 D2-PRO-B-VA）、VB（丝印 D2-PRO-B-VB）两个版本，除 MIPI 摄像头接口的 lane 分组不同外，其余接口完全一致，可按摄像头配置选型：VA 把 MIPI RX0 拆成 SJ1、SJ2 两个 2-lane 座，最多支持四路 2-lane 摄像头；VB 把 MIPI RX0 合并成 SJ2 一个 4-lane 座，支持两路 4-lane + 一路 2-lane。

| 项目 | 底板 VA | 底板 VB |
| --- | --- | --- |
| 底板丝印 | D2-PRO-B-VA | D2-PRO-B-VB |
| MIPI 摄像头座 | 4 个：SJ1、SJ2、SJ3、SJ4 | 3 个：SJ2、SJ3、SJ4 |
| MIPI RX0 | 2+2 lane：SJ1（CH0 ~ 2）+ SJ2（CH3 ~ 5） | 4 lane：SJ2（CH0 ~ 4） |
| MIPI RX1 | SJ4（CH0 ~ 4，4 lane） | SJ4（CH0 ~ 4，4 lane） |
| MIPI RX2 | SJ3（CH0 ~ 2，2 lane） | SJ3（CH0 ~ 2，2 lane） |
| MIPI 组合 | 2+2+2+2（最多 4 路 2-lane） | 4+4+2（2 路 4-lane + 1 路 2-lane） |
| 其余接口 | 相同 | 相同 |

---

## 2. 准备工作

### 2.1 安装 Docker

**Step 1: 安装依赖**

    sudo apt-get update && sudo apt-get install -y qemu-user-static binfmt-support docker.io

**Step 2: 验证 aarch64 跨架构支持**

    update-binfmts --display | grep "aarch64"

预期输出：

    qemu-aarch64 (enabled):
     interpreter = /usr/libexec/qemu-binfmt/aarch64-binfmt-P

若未启用，执行：

    sudo update-binfmts --enable

**Step 3: 配置 Docker 用户权限（root 用户可跳过）**

将当前用户加入 `docker` 用户组，避免每次执行 `docker` 命令都需要 `sudo`：

    sudo usermod -aG docker $USER

> **注意**：执行上述命令后，需重新登录或执行 `newgrp docker` 使配置生效。

### 2.2 获取 Git 下载凭证

在 [Comake 社区](https://www.comake.online)注册账号后，访问 [Comake 用户中心](https://www.comake.online/account)，记录以下信息以便进行 Git 认证：

- 邮箱：注册 Comake 账号时用到的邮箱

    ![登记邮箱](mymedia/login.png)

- Token：在 “HTTP 凭据” 界面点击 “获取下载凭证” 按钮生成

    ![获取下载凭证](mymedia/git-key.png)

### 2.3 配置 Git 环境

1. 将 Git 下载凭证写入本地 `.netrc` 文件（让 Git 自动使用凭据进行认证，无需每次手动输入用户名和密码）：

        echo "machine git.sigmastar.com.cn login <邮箱> password <Token>" >> ~/.netrc
        chmod 600 ~/.netrc

    例如：

    ![下载凭证写入本地示例](mymedia/gitweb-key-example.png)

2. 安装 `repo` 多仓库管理工具（下载脚本会通过它拉取 SDK 源码）：

        sudo wget https://mirrors.tuna.tsinghua.edu.cn/git/git-repo -O /usr/bin/repo
        sudo chmod a+x /usr/bin/repo

3. 设置 Git 全局用户名和邮箱：

        git config --global user.name "你的用户名"
        git config --global user.email "你的邮箱"

---

## 3. 下载 SDK

### 3.1 克隆下载脚本

```bash
git clone -b D2Pro https://git.sigmastar.com.cn:9090/sigmastar/download_scripts.git
cd download_scripts
```

### 3.2 Linux SDK

Linux SDK 提供精简的 32-bit Linux 系统（无桌面），适合产品化部署、资源受限或不需要图形界面的场景。Linux SDK 还支持直接下载预编译的固件镜像，无需本地编译。

**快速上手：**

```bash
# 一键下载所有资源（Docker 镜像、工具链、SDK、工具集等）
bash D2Pro_linux_setup.sh all
```

执行 `all` 后的目录结构：

```
.
├── D2Pro_linux_setup.sh
├── docker_versions.yaml
├── docs/                # 文档
├── hw_ref_design/       # 硬件参考设计
├── image/               # 预编译固件镜像（images.tar.gz）
├── sgs_model_zoo/       # 算法模型库
├── SourceCode/          # SDK 源码（详见第 4 章）
│   ├── boot/
│   ├── kernel/
│   ├── optee/
│   ├── project/
│   └── sdk/
└── tools/               # SDK 工具集
    ├── BWLATool/
    ├── CalibrationTool/
    ├── CVTool/
    ├── EmmcTool/
    ├── FilterTableTool/
    ├── FlashTool/
    ├── GenScalerTbl/
    ├── IQTool/
    ├── MakeBin/
    ├── PQTool/
    ├── STRGraphTool/
    ├── SystemTool/
    ├── tftpd/
    ├── ToolChain/        # 交叉编译工具链
    ├── UartBurnTool/
    ├── usb_factory_tool/ # USB 固件升级工具（USB Factory Tool）
    └── ...
```

**命令速查表：**

| 命令 | 说明 |
|------|------|
| `bash D2Pro_linux_setup.sh list_version` | 查看可用发布版本号 |
| `bash D2Pro_linux_setup.sh all` | 一键下载最新发布版本全部资源 |
| `bash D2Pro_linux_setup.sh all <version>` | 一键下载指定发布版本全部资源 |
| `bash D2Pro_linux_setup.sh docker` | 下载最新发布版本 Docker 镜像 |
| `bash D2Pro_linux_setup.sh docker <version>` | 下载指定发布版本 Docker 镜像 |
| `bash D2Pro_linux_setup.sh sdk_toolchains` | 下载交叉编译工具链 |
| `bash D2Pro_linux_setup.sh sdk` | 下载最新发布版本 SDK 源码 |
| `bash D2Pro_linux_setup.sh sdk <version>` | 下载指定发布版本 SDK 源码 |
| `bash D2Pro_linux_setup.sh image` | 下载最新发布版本烧录固件 |
| `bash D2Pro_linux_setup.sh image <version>` | 下载指定发布版本烧录固件 |
| `bash D2Pro_linux_setup.sh list_tools` | 查看可用工具列表 |
| `bash D2Pro_linux_setup.sh tools` | 下载全部工具 |
| `bash D2Pro_linux_setup.sh tools <tool_name>` | 下载单个工具 |
| `bash D2Pro_linux_setup.sh model_zoo` | 下载最新发布版本算法模型库 |
| `bash D2Pro_linux_setup.sh model_zoo <version>` | 下载指定发布版本算法模型库 |
| `bash D2Pro_linux_setup.sh docs` | 下载最新发布版本文档 |
| `bash D2Pro_linux_setup.sh docs <version>` | 下载指定发布版本文档 |
| `bash D2Pro_linux_setup.sh hw_ref_design` | 下载硬件参考设计资料 |
| `bash D2Pro_linux_setup.sh build_image` | 使用对应 SDK 发布版本的 Docker 镜像编译系统镜像 |
| `bash D2Pro_linux_setup.sh build_image <version>` | 使用指定 SDK 发布版本的 Docker 镜像编译系统镜像 |

**使用 `latest` 参数：**

将 `latest` 作为 `<version>` 传入，可获取开发中的最新代码，而非固定的发布版本：

| 命令 | `latest` 行为 |
|------|--------------|
| `bash D2Pro_linux_setup.sh all latest` | 一键下载最新全部资源 |
| `bash D2Pro_linux_setup.sh docker latest` | 下载最新 Docker 镜像 |
| `bash D2Pro_linux_setup.sh sdk latest` | 下载最新 SDK 源码 |
| `bash D2Pro_linux_setup.sh image latest` | 下载最新发布版本烧录固件（与不传 `<version>` 等效） |
| `bash D2Pro_linux_setup.sh model_zoo latest` | 下载最新算法模型库 |
| `bash D2Pro_linux_setup.sh docs latest` | 下载最新发布版本文档（与不传 `<version>` 等效） |
| `bash D2Pro_linux_setup.sh build_image latest` | 使用最新 Docker 镜像编译系统镜像 |

---

## 4. SDK 目录结构

下载完成后的 `SourceCode/` 目录结构如下：

| 目录 | 说明 |
| --- | --- |
| boot | U-Boot 相关启动代码，支持多种系统升级方式（目前支持 SD 卡升级、网络升级、USB 升级等多种方法）及开机启动画面等功能 |
| kernel | Linux 相关环境设置、设备树，以及网卡、触摸屏、USB、SDMMC、Gsensor 等多种外设驱动 |
| sdk | 包含 mi_sdk、sensor driver、demo app 等代码 |
| project | 包含整个工程所用环境变量、配置信息、根文件系统，以及其他目录下生成的、需要打包烧录到机器上的驱动、库等文件，和最终烧录所需的相关文件 |
| optee | OP-TEE 可信执行环境 |

```
SourceCode/
├── boot/
├── kernel/
├── optee/
├── project/
└── sdk/
```

**boot 目录**（结构与原版 U-Boot 一致，重点关注以下目录）：

```
SourceCode/
└── boot/
    ├── cmd/             # SGS 提供的 U-Boot 相关命令，其中包含 estar.c，涉及系统升级
    ├── drivers/         # SGS 提供的外设驱动
    └── configs/
        └── infinity6f_comake_d2pro_defconfig    # 项目配置文件，不同型号使用不同配置，具体可查看 Alkaid defconfig 中 UBOOT_CONFIG 参数的定义
```

**kernel 目录**（结构与原版 kernel 基本一致，重点关注以下目录）：

```
SourceCode/
└── kernel/
    ├── arch/
    │   └── arm/
    │       ├── boot/
    │       │   └── dts/
    │       │       └── infinity6f-comake-d2pro.dts    # 设备树文件
    │       └── configs/
    │           └── infinity6f_comake_d2pro_defconfig    # 项目配置文件，不同型号使用不同配置，具体可查看 Alkaid defconfig 中 KERNEL_CONFIG 参数的定义
    └── drivers/         # SGS 提供的外设驱动
```

**sdk 目录**（示例 APP 及 sensor 驱动源码等）：

```
SourceCode/
└── sdk/
    ├── verify/
    │   ├── common/              # sample_code 大部分示例 APP 所需要的组件
    │   ├── prebuild_libs/       # 部分示例编译所需的第三方 / 预编译库
    │   ├── sample_code/
    │   │   ├── Makefile         # 按 DEMO_LIST 扫描 source/$(CHIP)/<demo>/<demo>.mk；DUAL_OS 判断在 Makefile 与 build.mk
    │   │   ├── source/i6f/      # 各种 demo 例子，用户也可以在这里新增自己的 demo
    │   │   ├── internal/        # 与 MI 相关的公共代码
    │   │   └── out/             # 编译生成，bin 在 out/$(ARCH)/app
    │   └── release_feature/
    │       ├── source/dla/      # IPU 板端 demo
    │       └── out/             # 编译生成
    └── driver/
        └── SensorDriver/        # sensor 驱动源码，RTOS 也使用这里的驱动源码
```

**project 目录**（编译与打包入口，重点关注 `image/configs/general`、`release`、`kbuild`）：

```
SourceCode/
└── project/
    ├── board/                                # 板级相关文件
    │   ├── i6f/
    │   │   ├── boot/
    │   │   │   ├── nor/
    │   │   │   │   ├── ipl                   # 含 ipl、ipl-dualos 等变体（同级另有 wp_table.nwf）
    │   │   │   │   └── partition/            # 存放 flash list 文件
    │   │   │   ├── usb/
    │   │   │   │   └── upgrade/              # 含 ipl、tf_a、uboot
    │   │   │   ├── optee/                    # OP-TEE 镜像（tee.bin）
    │   │   │   ├── tf_a/                     # TF-A 镜像（u-bl31.*.bin 等）
    │   │   │   ├── misc/                     # ISP API、IQ 等数据（如 misc/ps5250/）
    │   │   │   └── vmm/                      # VMM 虚拟化镜像（vmm.bin 等）
    │   │   ├── dla_file/                     # chip 带 IPU 时对应的 IPU 固件（ipu_lfw.bin）和模型文件（ipu_net/、ipu_open_models/）
    │   │   └── iqfile/                       # IQ 文件（按 sensor 分子目录，另有 isp_api.xml、nir_api.xml 等）
    │   ├── json/                             # MI 获取的外部参数 json 文件（board/json 下仅 modparam_debug.json；按产品分的在 board/i6f/json/{ipc,ipc-rtos,usbcam}）
    │   └── uboot/                            # 公版默认 U-Boot 构建脚本（uboot.mk）
    ├── configs/
    │   └── demo/
    │       └── defconfigs/
    │           └── linux-comake_souffle.nor.glibc-11.1.0-squashfs.d2pro.512x512.bga2_defconfig    # linux-comake 产品配置示例
    ├── image/                                # 所有制作 image 的配置文件、工具、脚本
    │   ├── output/                           # 编译生成的产物：images/（分区镜像、boot.bin、kernel、rootfs.sqfs、miservice.sqfs、customer.ext4、partition_layout.txt、auto_update.txt、load_addr.txt、scripts/ 等）、rootfs/（rootfs 组装目录）、miservice/、customer/、map/、checksec_report.txt
    │   ├── build/                            # 已经编译好的部分 image 制作工具及压缩包，例如 mkfwfs、mklittlefs、calc_nand_mfs.sh、perf / systemtap tar 包
    │   ├── busybox/                          # 已经裁剪编译好的 busybox（按架构 / 工具链 / 静态动态分类的 tar.gz）
    │   ├── codesize/                         # 各 defconfig 对应的代码大小统计基线（codesize.data、*.xlsm 等）
    │   ├── configs/                          # 分区及打包相关的配置文件，请重点关注
    │   │   ├── general/                      # 公版配置（该目录不允许修改，需要修改时应拷贝到 customize 目录）
    │   │   │   ├── emmc.ext4fs.partition.config    # eMMC flash 的分区脚本
    │   │   │   ├── emmc.ext4fs.tfa.optee.partition.config    # eMMC + TF-A / OP-TEE 的分区脚本
    │   │   │   ├── nor_linux-comake.squashfs.tfa.partition.16M.config    # 当前编译（nor、linux-comake、16M）实际使用的分区脚本
    │   │   │   ├── ...                       # 另有 nor / spinand / sdmmc / eMMC 等多种存储介质及组合的 *.partition.config
    │   │   │   ├── customer.mk               # 决定打包哪些文件到 customer 分区，并且输出执行命令到脚本
    │   │   │   ├── misc.mk                   # 决定打包哪些文件到 misc 分区（FWFS）下
    │   │   │   ├── miservice.mk              # 决定打包哪些文件到 miservice 分区下，一般放置 MI 动态库和 kernel 的 KO（按 kbuild/customize/.../kernel_mod_list* 拷贝）
    │   │   │   ├── ramdisk.mk                # 决定打包哪些文件到 ramdisk，决定启动脚本中执行哪些应用；ramdisk 也是真正第一个挂起的 rootfs
    │   │   │   ├── rootfs_fastboot.mk        # rootfs fastboot 版本
    │   │   │   ├── rootfs_fastboot_nonpm.mk  # 不带 PM（电源管理）的 rootfs fastboot 版本
    │   │   │   └── rootfs.mk                 # 管理 rootfs 的打包信息（使用 rootfs.tar.gz、busybox、libc、etc 等组装 output/rootfs，并打包成 rootfs.sqfs）
    │   │   └── customize/                    # 用户自定义配置目录（允许增改，如 cardv/rootfs.mk、h3.emmc.ext4fs.partition.config）；CUSTOMIZE_CONFIG=y 时优先使用
    │   ├── etc/                              # 系统初始化配置（init.d/{rcS,udhcpc.script}、inittab、fstab、profile、mdev.conf 等，rootfs.mk 会拷贝到 rootfs/etc）
    │   ├── firmwarefs-fuse/                  # fwfs 挂载相关的预编译 fuse 工具包（按架构 / 工具链分类的 tar.gz）
    │   ├── fuse/                             # fuse 运行库预编译包（fuse-2.9.9-*.tar.gz）
    │   ├── littlefs-fuse/                    # lfs Linux 应用预编译包（littlefs-fuse-*.tar.gz）
    │   ├── makefile                          # image 制作的入口 Makefile，被 project/Makefile 调用，负责包含分区配置并串起 rootfs/ramdisk/分区镜像/scripts/load_addr_check 等流程
    │   ├── makefiletools/                    # 制作 rootfs / 镜像的工具（bin/ 含 mmapparser、dispcfggen、otapack、logogen 等；src/ 为对应源码；script/ 含 lfs/fwfs/lwfs_pack.py、checksec.sh、make_*_upgrade_sgs.sh 等）
    │   ├── image.mk                          # 分区的制作脚本，根据分区表信息，这里会调用对应工具去制作相应的 bin 档，在 output/images/ 目录下，并生成分区表相关信息（如 output/images/partition_layout.txt）
    │   ├── ota.mk                            # 用于制作 OTA bin 的对应脚本（生成 sgsOta.bin、sgsOtaLayout.txt 等）
    │   ├── script.mk                         # 用于制作分区烧录的脚本，生成在 output/images/scripts（如 [[set_partition.es、[[boot.es 等）；一般 U-Boot 进行烧录的时候，会调用该脚本，对 flash 进行擦除 / 写入
    │   ├── rootfs/                           # rootfs 包（rootfs.tar.gz）
    │   ├── security_boot_tools/              # 安全启动签名工具与密钥（sign_image.config、rsa2048/、rsa4096/、aeskey/、tools/）
    │   └── systemtap/                        # 内核调试工具（systemtap 3.2）
    ├── kbuild/
    │   └── customize/
    │       └── $(KERNEL_VERSION)/
    │           └── i6f/
    │               └── linux-comake/         # 主要关注下面的文件（kernel_mod_list、kernel_mod_list_late、kernel_mod_list_copy），决定会从 kernel 拷贝哪些 ko 到 project
    ├── release/
    │   ├── chip/
    │   │   └── i6f/                          # SDK 对应的库文件
    │   │       ├── ipc/                      # ipc 产品相关库，含 MI SDK（016A/、common/）
    │   │       ├── ipc-rtos/                 # ipc-rtos 产品相关库（common/）
    │   │       ├── usbcam/                   # usbcam 产品相关库（016A/、common/）
    │   │       └── sgs_common_libs/          # SGS 通用库（glibc/、uclibc/）
    │   └── include/                          # SDK 头文件（独立 git 仓库）
    ├── scripts/                              # 内核 kbuild 脚本（basic、kconfig、mod、dtc 等）及 scripts/sgs/{benchmark,gdb,release,scm}
    └── tools/                                # 预编译工具链（glibc/<版本>、uclibc/<版本>、llvm/12.0.5、clang-13）与调试 / 生产工具（apitool、calibration_tool、cvtool、codesize、usb_factory_tool 等；无 iqtool）
```

**optee 目录**：

```
SourceCode/
└── optee/
    ├── optee_os/        # TEE OS 源码
    ├── optee_client/    # 客户端库
    └── optee_examples/  # 示例
```

---

## 5. 编译固件

下载完成后，使用脚本一键编译：

### 5.1 Linux SDK

```bash
# 编译 32-bit Linux 系统镜像
bash D2Pro_linux_setup.sh build_image
```

其中 `SourceCode/project/image/output/images` 目录生成的 `SgsUsbImage_<时间戳>.bin`（如 `SgsUsbImage_202612071632.bin`）为 USB 升级包，制作与升级方法详见[固件升级](#6-固件升级)。

---

## 6. 固件升级

### 6.1 硬件接线

![开发板硬件接线示意图](mymedia/fig1-6_four_camera_connection.png)

1. 底板 J1 Type-C 电源接口接入 5V/2A 电源适配器（整机只能由底板 J1 输入 5V 供电，请勿使用电脑 USB 口给板子供电）。
2. 将 USB 数据线一端接入主板 J1 Type-C 调试 / 烧录接口，另一端接入 PC（主板 J1 只做调试 / 烧录，不能给板子供电）。
3. 将摄像头 FPC 排线接入底板 SJ1、SJ2、SJ3、SJ4 MIPI 摄像头接口（排线蓝色面朝上；VB 版底板无 SJ1）。
4. 将 MIPI 屏 FPC 排线接入底板 JP163 MIPI DSI 屏接口（金手指需插到位并保持平齐，避免短路）。
5. 将 DMIC 排线接入底板 J2 DMIC 接口（连接处位于开发板背面，排线蓝色面朝上）。
6. 将左、右声道喇叭分别接入底板 ACON4、ACON5 喇叭接口，将模拟麦克风接入底板 ACON1 麦克风接口。

### 6.2 串口接线

串口是嵌入式开发的基础调试手段，可在无网络或系统未启动时使用。以 MobaXterm 为例：

1. 将 SGS Debug Tool 小板连接至底板 CON1 调试串口（4P 2.0mm，TTL 电平；也可连接主板 CN1 调试串口），小板的 Type-A USB 口连接至 Windows。

    ![串口接线示意图](mymedia/fig1-5_uart_debug_connection_zh.svg)

2. 打开 MobaXterm 工具，依次点击 Session、Serial，Serial Port 根据设备管理器选择（如 COM4），Speed (bps) 选择 115200，最后点击 OK 连接串口。

    ![MobaXterm 串口配置](mymedia/mobaxterm.png)

### 6.3 进入 USB 升级模式

根据 eMMC 当前状态，选择对应方式让开发板进入 USB 升级模式：

- **空片升级**：Flash 处于出厂空白状态，板载无可运行的 Boot、Kernel 等系统固件。开发板上电后默认处于 USB 下载模式（串口打印 `Start USB Mode`），将 USB 线接入主板 J1 Type-C 调试 / 烧录接口，PC 即可直接识别到设备。

- **非空片升级**：Flash 上已有可运行的 Boot、Kernel 等系统固件。

    1. 打开串口调试，使用 SGS Debug Tool 小板连接底板 CON1（或主板 CN1）调试串口（波特率 115200）。
    2. 开发板上电前按住电脑键盘的 Enter 键进入 U-Boot，输入 `ufu` 进入 USB 升级模式。

- **强制升级**：若固件异常导致无法进入 U-Boot 控制台，可使用 SGS Flash Tool 通过调试串口（底板 CON1 或主板 CN1）重新烧录 U-Boot 镜像，恢复 U-Boot 后再按非空片方式进行 USB 升级。

### 6.4 整包固件升级

USB 升级包需在整体编译（第 5 章）完成后制作：先确保 `SourceCode/project/image/output/images/` 下已生成 `auto_update.txt`、`scripts/` 和各分区镜像，再在 `SourceCode/project` 目录执行以下脚本（`-f 1` 表示全量升级且不交互），生成的升级包位于 `SourceCode/project/image/output/images/SgsUsbImage_<时间戳>.bin`（时间戳为实际生成时间，如 `SgsUsbImage_202612071632.bin`）：

```bash
cd SourceCode/project
./image/makefiletools/script/make_usb_factory_sgs.sh -f 1 \
    -i IPL.USB_UPD.ext_DDR4_3200_GDAC_BGA2.VOLTAGE_IDAC.DDRTRAIN.bin \
    -u u-boot-nor.bin
```

其中 `-i` 需按 DDR 选择 `board/i6f/boot/usb/upgrade/ipl/` 下的 IPL 文件，`-u` 需按启动介质选择 `board/i6f/boot/usb/upgrade/uboot/` 下的 U-Boot 文件（D2Pro 为 NOR 启动）；`-u` 必须与编译镜像的介质一致，否则烧录会失败。

打开 “USB_Factory_Tool_1.0.0.13.exe”（位于 `tools/usb_factory_tool/exe/` 目录），选择 `SgsUsbImage_<时间戳>.bin`，待已连接设备全部识别后，点击 “开始升级” 开始整包升级。进度条达到 100% 即表示升级完成，开发板会自动重启进入新系统；完成后需手动点击 “结束升级” 结束本次操作。

![整包固件升级](mymedia/s4-1-2_usb_factory_tool_2_zh.png)

### 6.5 单分区升级

1. 制作升级包时不带 `-f 1` 参数，执行脚本时在 `Full or Optional Upgrade ? (Y/N)` 提示中输入 `N`，按提示逐分区选择需要升级的分区。

2. 打开 “USB_Factory_Tool_1.0.0.13.exe”，选择该升级包，识别到设备后点击 “开始升级”，仅升级所选分区。

3. 工具支持 Auto / Manual 两种模式，Auto 模式下无需选择 USB 设备；如需只升级指定设备，可切换为 Manual 模式，选中设备后再开始升级。

    ![单分区升级](mymedia/s4-1-2_usb_factory_tool_3_zh.png)

### 6.6 验证

**Linux SDK：** 升级完成后，保持串口终端连接（波特率 115200），重新上电或执行复位；串口依次输出 U-Boot 与 Kernel 日志，最终出现 `/ #` 提示符、进入 Linux 用户态，即表示升级成功。

> 至此，你已经成功跑通了 Comake Pi D2Pro 的完整开发流程。

---

## 7. Git Web 平台使用指南

### 7.1 登录 Git Web

1. 打开浏览器，访问 [Git Web](https://git.sigmastar.com.cn:9090/user/login)

2. 输入登录凭据

    ![Git Web 登录](mymedia/gitweb-login.png)

    - **用户名**：Comake 社区注册邮箱
    - **密码**：Comake 社区账户密码

3. 点击「登录」按钮

> 如登录失败，请确认 Comake 社区账号已激活，且用户名和密码输入正确。

### 7.2 浏览仓库

登录后，点击顶部导航栏「探索」即可查看所有对外公开的代码仓库。你也可以通过搜索栏直接搜索仓库名称。

在仓库页面可以查看：

- 文件目录与内容
- 提交历史
- 版本标签（Tags）与发布（Releases）
- 分支列表

### 7.3 克隆仓库

在仓库页面，点击「复制网址」按钮，复制 HTTPS 地址：

```bash
git clone https://git.sigmastar.com.cn:9090/<namespace>/<repo-name>.git
```

执行后输入登录凭据：

- **用户名**：Comake 社区注册邮箱
- **密码**：Comake 社区账户密码

### 7.4 下载压缩包

如果不想使用 Git 命令行，可直接下载代码压缩包：进入仓库页面，点击「...」→ 选择 下载ZIP 或 下载TAR.GZ。

![下载源码压缩包](mymedia/gitweb-download.png)

### 7.5 更新本地代码

当平台上的仓库有更新时，在本地仓库目录执行：

```bash
git pull
```

### 7.6 提交反馈（议题）

议题是你向 Sigmastar 技术团队反馈问题的渠道。你可以通过议题提交：

- **Bug 报告**：代码或文档中的错误
- **功能建议**：希望新增或改进的功能
- **技术咨询**：使用过程中遇到的技术问题

#### 7.6.1 创建议题

1. 登录后进入目标仓库
2. 点击顶部「议题」选项卡
3. 点击「创建议题」

    ![创建议题](mymedia/gitweb-issue-1.png)

4. 填写议题

    - **标题**：简要概述问题（如 "XXX 示例在 Linux 环境编译失败"）
    - **描述**：详细说明问题（参考下方模板）

5. 点击「创建议题」确认按钮

    ![填写议题](mymedia/gitweb-issue-2.png)

#### 7.6.2 议题描述模板

建议按照以下模板填写，以便技术团队快速定位和处理：

```markdown
### 问题类型
<!-- 请选择：Bug 报告 / 功能建议 / 技术咨询 -->

### 环境信息
- 操作系统：
- 代码版本 / Tag：
- 工具链版本（如适用）：

### 问题描述
<!-- 请详细描述遇到的问题 -->

### 复现步骤（Bug 类必填）
1.
2.
3.

### 期望行为
<!-- 描述你期望的正确行为 -->

### 实际行为
<!-- 描述实际观察到的行为 -->

### 附加信息
<!-- 可附上日志、截图、命令行输出等 -->
```

#### 7.6.3 关注议题进度

提交议题后，你可以：

- 在议题页面与 Sigmastar 技术人员留言沟通
- 当议题被标记为「已关闭」时，表示问题已处理完成
