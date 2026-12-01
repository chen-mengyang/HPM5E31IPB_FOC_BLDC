# B-HM-5E31-24V 软件使用说明（新电脑从零开始）

本板卡的软件形态是 **HPM SDK 自定义板级支持包（BSP）**：不修改 SDK 任何源码，只是把 `board/hpm5e31mc` 这个文件夹"装"进 SDK，之后 SDK 官方的全部例程就能直接选这块板子编译运行。

拿到开发板后，按下面三步走，全程**不需要修改任何文件**。

---

## 一、准备开发环境（新电脑一次性操作）

### 方案 A：使用官方 sdk_env 整合包（推荐，最省事）

1. 安装 [Git](https://git-scm.com/)。
2. 下载/克隆官方 `sdk_env` 仓库（内含 start_gui 图形化工程生成器、CMake、Ninja、工具链下载脚本）：

   ```
   git clone https://github.com/hpmicro/hpm_sdk.git sdk_env/hpm_sdk
   ```

   官方 sdk_env 的目录结构是「外层 sdk_env 文件夹 + 里面的 hpm_sdk」，本说明统一按这个结构描述。
3. 安装 RISC-V 工具链：运行 sdk_env 自带的工具链下载脚本，或到
   [hpmicro 开发工具发布页](https://github.com/hpmicro/hpm_tools/releases) 下载
   **rv32imac_zicsr_zifencei multilib** 版 GCC，解压到 `sdk_env/toolchains/` 下。
4. 双击 `start_cmd.cmd`（sdk_env 根目录）打开配置好环境变量的命令行，再输入 `start_gui` 打开图形界面。

### 方案 B：手动组装（已有自己的工作流）

自行准备：Git、CMake ≥ 3.20、Ninja、RISC-V GCC（rv32imac_zicsr_zifencei multilib）、OpenOCD（HPMicro 定制版），并设置：

- `GNURISCV_TOOLCHAIN_PATH` — 指向 RISC-V 工具链根目录
- `HPM_SDK_BASE` — 指向 hpm_sdk 仓库根目录

---

## 二、安装本板卡的 BSP（两步复制，一次完成）

从本仓库把 `board/hpm5e31mc/` 文件夹下载下来（clone 本仓库或直接下载该文件夹），然后：

| 步骤 | 从（本仓库） | 复制到（你的 SDK） |
| --- | --- | --- |
| 1 | `board/hpm5e31mc/` 整个文件夹 | `<sdk_env>/hpm_sdk/boards/hpm5e31mc/` |
| 2 | `board/hpm5e31mc/hpm5e31mc.cfg` | `<sdk_env>/hpm_sdk/boards/openocd/boards/hpm5e31mc.cfg` |

复制完成后 SDK 目录里应能看到：

```
hpm_sdk/boards/hpm5e31mc/hpm5e31mc.yaml      ← 板卡识别入口（必须与文件夹同名）
hpm_sdk/boards/hpm5e31mc/hpm5e31mc.cfg       ← openocd 板级配置
hpm_sdk/boards/hpm5e31mc/board.c / board.h / pinmux.c / pinmux.h / clock.c / clock.h / CMakeLists.txt
hpm_sdk/boards/openocd/boards/hpm5e31mc.cfg  ← 命令行烧录用
```

**就这些，不需要改任何代码。** 两个可按需修改的点：

- **下载器不是 FT2232HL 时**：编辑 `hpm5e31mc.yaml` 里的 `openocd-probe:` 字段，可选值对应
  `hpm_sdk/boards/openocd/probes/` 下的文件：`ft2232`（默认，FT2232HL）、`ft232`、`cmsis_dap`、`jlink`。
- **板载 Flash 型号与默认参数不符时**：改 `hpm5e31mc.cfg` 里 `flash bank` 行（默认按片内 1MB XPI NOR、SFDP 探测配置，绝大多数情况不用动）。

> 验证装好了没有：打开 start_gui，Board 下拉列表里出现 **hpm5e31mc** 即成功。

---

## 三、新建工程、编译、烧录例程

### 方式 1：start_gui 图形界面（推荐新手）

1. 双击 sdk_env 根目录的 `start_cmd.cmd` → 输入 `start_gui`。
2. Board 选 **hpm5e31mc**。
3. Application 选择想跑的例程（建议先 `hello_world` 验证环境），点击 **Generate** 生成工程。
4. 用生成的工程编译（GCC/ Ninja 或 IDE），产物在 `output/` 下（`demo.elf` / `demo.bin`）。

### 方式 2：命令行（以 hello_world 为例）

在 `start_cmd.cmd` 打开的命令行里执行：

```
cd hpm_sdk
cmake -GNinja -DBOARD=hpm5e31mc -DCMAKE_BUILD_TYPE=debug ^
      -DRV_ARCH=rv32imac_zicsr_zifencei -DRV_ABI=ilp32 ^
      -B boards/hpm5e31mc/hello_world_build -S samples/hello_world
cmake --build boards/hpm5e31mc/hello_world_build
```

> **关于 `-DRV_ARCH/-DRV_ABI` 这两个参数**：新版 GCC 13 下 SDK 自带的 `-march` 探测可能误判，
> 报 `fence.i` / CSR 指令相关编译错误时加上即可；使用官方推荐的 GCC 12 工具链一般可以省略。
> 这是 SDK 通病，与本板卡无关。

### 烧录与调试（下载器 FT2232HL）

板卡默认调试下载器为 **FT2232HL**，BSP 已按此出厂配置，直接可用：

- **IDE 烧录**：start_gui 生成的 Segger/IAR/VSCode 工程内置了 openocd 配置，直接点 Download/Debug。
- **命令行烧录**（openocd 三段式：probe + SoC + 板卡）：

  ```
  openocd -f boards/openocd/probes/ft2232.cfg ^
          -f boards/openocd/soc/hpm5e00.cfg ^
          -f boards/openocd/boards/hpm5e31mc.cfg ^
          -c "program <构建目录>/output/demo.elf verify reset exit"
  ```

- **看串口输出**：应用串口 UART2（TX=PC08 / RX=PC09，H1 排针或 JTAG 座 H2 第 6/8 脚），**115200-8-N-1**。

---

## 四、已在本板验证过的例程

| 例程 | 路径 | 说明 |
| --- | --- | --- |
| hello_world | `samples/hello_world` | 环境验证，UART2 打印 |
| uart_tamagawa | `samples/drivers/uart/uart_tamagawa` | 多摩川协议读编码器，UART0 + RS485 口，2.5 Mbps |
| ecat_io | `samples/ethercat/ecat_io` | EtherCAT 从站 IO 测试，P0 进 P1 出，KEY1/KEY2 为 TxPDO 输入，SYS_LED 为 RxPDO 输出 |
| ecat_cia402 | `samples/ethercat/ecat_cia402` | EtherCAT 伺服（CiA402），配合 TwinCAT 调试 |
| bldc_foc | `samples/motor_ctrl/bldc_foc` | 电机 FOC 控制（上电即转，注意电机接线与安全） |

EtherCAT 调试建议：主站用 TwinCAT，先烧 `ecat_io`，扫描从站进入 OP 后按板上 KEY1/KEY2 观察 TxPDO 位变化，主站写 RxPDO 看 SYS_LED 亮灭。

---

## 五、常见问题

1. **编译报 `fence.i` / CSR 指令错误** — 加 `-DRV_ARCH=rv32imac_zicsr_zifencei -DRV_ABI=ilp32`（见上文），或换用官方推荐版本工具链。
2. **start_gui 里看不到 hpm5e31mc** — 检查第二步的两个复制是否到位，尤其 `hpm_sdk/boards/hpm5e31mc/hpm5e31mc.yaml` 必须存在且与文件夹同名。
3. **openocd 连不上** — 确认下载器是 FT2232HL；若自制/其他下载器，改 yaml 的 `openocd-probe` 字段。
4. **引脚与外设映射** — 全部定义集中在 `board.h`（含注释），板卡引脚分配详见仓库根 `readme.md` 的硬件接口表。
5. **ADC 通道口径** — BSP 按原理图 v1.2 网表取值：`IBUS=PF23/IN15`、`NTC=PF22/IN14`，与文档一致；如拿到早期版本硬件请核对。
