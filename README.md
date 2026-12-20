# LabVIEW control for a near-infrared scanning spectrometer

[Acquisition VIs](state_machine_final/) · [Legacy project](lvproj_suite/) · [中文说明](#中文说明) · [MIT license](LICENSE)

This LabVIEW software controls a grating spectrometer built for undergraduate thermal radiation experiments. A motor moves one InGaAs detector across the diffraction pattern. At each lamp voltage, the instrument records detector voltage against stage position. Overlaying successive scans shows how the spectral crest moves as the filament heats up.

**Start with [状态机.vi](state_machine_final/状态机.vi)** to follow the acquisition sequence. Keep the Chinese filenames and directory structure intact when cloning or extracting the repository.

## Instrument architecture

```mermaid
flowchart LR
    PC["LabVIEW state machine"] -->|VISA commands| PSU["JUNCTEK DPM8605"]
    PSU -->|Current readback| PC
    PSU --> Lamp["35 W tungsten-halogen lamp"]
    Lamp --> Grating["Transmission grating, 100 lines/mm"]
    Grating --> Detector["InGaAs detector, 800–1700 nm"]
    PC -->|Serial commands| MCU["STM32 controller"]
    MCU --> Stage["Motorized stage"]
    Stage -->|Positions| Detector
    Detector --> ADC["16-bit AD7606"]
    ADC --> MCU
    MCU -->|Samples| PC
```

The original setup uses an LSIPD-A75 detector and an attenuated zero order. A scan covers 1,720 increments of 0.025 mm, or 43 mm of travel. These values describe the original apparatus. Check the motion settings and physical limits of your own stage.

## Acquisition sequence

```mermaid
flowchart TD
    A["Initialize serial resources"] --> B["Set lamp voltage"]
    B --> C["Wait for stabilization and read current"]
    C --> D["Advance stage and acquire detector signal"]
    D --> E{"Scan complete?"}
    E -->|No| D
    E -->|Yes| F["Locate peaks, update plots and log scan"]
    F --> G["Return carriage"]
    G --> H{"Another voltage?"}
    H -->|Yes| B
    H -->|No| I["Close resources"]
```

This diagram summarizes the operating sequence. Inspect the VI block diagrams for the exact timing, serial messages and error handling.

## Opening the software

| Entry point | Purpose |
|---|---|
| [state_machine_final/状态机.vi](state_machine_final/状态机.vi) | Main acquisition program used for the experiment. Open directly in LabVIEW. |
| [lvproj_suite/热辐射测量.lvproj](lvproj_suite/热辐射测量.lvproj) | Earlier project layout with a user interface, state control and embedded target references. |
| [热辐射测量-版本14.vi](lvproj_suite/热辐射测量-版本14.vi) | Archived standalone revision for comparison. |

The original setup notes recommend NI LabVIEW 2018 or later with NI-VISA for host acquisition. Compatibility across LabVIEW versions has not been tested here. Use the development environment to inspect VIs and resolve dependencies before running them.

The legacy project references LabVIEW 2011 Keil/RealView components, STM32 driver libraries and a `Timer_ISR.ctl` outside this repository. Its relative paths also refer to an external copy of `Timer_ISR.vi`. Open the project in a working copy and check missing links against [SubVI](lvproj_suite/SubVI/) and [User Interface](lvproj_suite/User%20Interface/). Verify connector panes and target compatibility before relinking. The bundled `Timer_ISR.vi` is a candidate, not a verified replacement for the external copy. The project folder points to its parent directory, so keep the checkout separate from unrelated projects.

## Connecting the bench

1. With outputs disabled, verify wiring, supply limits, controller firmware, travel clearance and the home position. Confirm that the board understands the commands used by the VIs. This repository contains LabVIEW files only.
2. Identify the serial devices in Windows Device Manager. Set the front-panel controls below and check the communication parameters against the instrument and controller configuration.
3. Inspect the voltage list, stabilization delay, step count, return motion and output file location. Resolve broken VI links before enabling the hardware.
4. Test one operating point within the apparatus limits. Check current readback, stage direction, detector response, return travel and the saved trace before starting a sweep.

| Front-panel control | Connection | Example port |
|---|---|---|
| 电源串口端口 | DPM8605 supply | COM7 |
| ARM板串口（发）端口 | Host transmit to STM32 | COM6 |
| ARM板串口（收）端口 | Host receive from STM32 | COM5 |

Port numbers are machine-specific. The live peak position is a stage coordinate. Converting it to wavelength requires a separate optical calibration.

## VI guide

| File in `state_machine_final/` | Role |
|---|---|
| `状态机.vi` | Coordinates the sweep and acquisition states |
| `子 初始化.vi` | Initializes communication resources |
| `子  受控电源输出电压设置.vi` | Sets the lamp supply voltage |
| `子 受控电源输出电流.vi` | Reads the supply current |
| `子 电机.vi` | Sends motor commands |
| `回退.vi` | Handles return motion |
| `XY多图.vi` | Overlays traces from successive scans |
| `寻峰.vi` | Locates signal peaks |
| `寻峰/宽度寻峰.vi` | Provides width-based peak detection |
| `计算/计算过程.vi` | Groups calculation routines |
| `子 关闭所有资源.vi` | Releases instrument resources |

The legacy suite also includes `User Interface/热辐射测量.vi` for the front end, `SubVI/状态机.ctl` for the state definition and `SubVI/Timer_ISR.vi` for timer interrupt handling.

## 中文说明

本项目提供近红外光栅点扫描光谱仪的 LabVIEW 上位机程序。程序控制灯丝电源和位移台，采集探测器信号，支持多条曲线叠加、实时寻峰和数据记录。

建议先打开 [状态机.vi](state_machine_final/状态机.vi)，保留中文文件名、空格和子目录。按设备管理器实际端口配置电源、控制板发送和接收串口。原装置每步 0.025 mm，共 1,720 步，行程 43 mm。连接设备前请核对电源限值、回退方向、机械行程和稳定等待时间，先完成单点测试再连续扫压。

`lvproj_suite/` 是早期工程，引用了外部 STM32 驱动、嵌入式开发组件和工程外的定时器文件。请在副本中检查缺失依赖。仓库仅提供 LabVIEW 程序和工程，未附控制板固件、实验数据或离线分析脚本。本次发布未进行实物联机测试。

## License

Released under the [MIT License](LICENSE). Please retain the copyright notice and license text when redistributing the software.
