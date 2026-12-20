# HSI Studio 1.0

中文 | English

## 中文

HSI Studio 是 Windows 高光谱数据处理工作台，提供城市版（通用流程）和森林版入口、批量拼接队列，以及共用的反射率与光谱指数工作区。1.0 为当前测试版，并非已在所有传感器、场景和数据上验证的生产版本。

### 启动与数据

本包面向 Windows x64。完整解压到本机可写目录，双击“高光谱拼接助手.exe”；不要只复制 exe。program 为程序模块，runtime 为随包运行环境，notices 为第三方声明，使用说明.txt 为原有中文说明。无需另行安装 Python。保留整个目录结构、原始数据及备份，并为输出和中间数据准备充足空间。

原始组按软件扫描规则组织，原有说明列出同名 .os、.hdr、.txt 和 MergeLocation.txt。输出使用 ENVI BIL 和配套头文件，应一并保留质量记录。GPU 加速需要兼容的 OpenCL 设备及驱动；不可用时使用 CPU，不代表所有步骤都在 GPU 上运行。

### 操作

在首页选择城市版或森林版，在队列中选择原始目录和独立输出目录，按需要选择辅助数据与定位方式。检查数据，查看各组状态、异常和预估空间，勾选需要处理的组，核对确认信息后开始。处理后查看状态、日志、预览及写后校验；失败时先检查文件、路径和空间。

“仅相对拼接”没有正射约束，即使 ENVI 校验通过，接缝、几何和绝对位置仍需人工复核。城市版目前使用通用特征流程；森林版加入森林重叠匹配与接缝处理，均不能视为已覆盖所有场景。

从首页打开共用分析窗口，添加符合要求的 ENVI BIL，选择分析源与产品。反射率计算需适当的白、暗参考；已校准时按提示确认，不要把原始 DN 当作反射率。白板参数是所有波段共用的百分比，可保存或加载 JSON，并非逐波段曲线。按数据波长核对指数波段。

分析要求符合程序校验的 480 波段、小端 UInt16 或 Float32 ENVI BIL。少于 480 波段的指数结果可作为仅预览层，但不能作为分析源。视图只显示最上层可见图层的非地理配准预览，并非 GIS 空间叠加。

### 验证范围

项目自检、城市和森林两组批处理已在模拟数据上运行；森林合成测试覆盖 Graph Cut、480 波段 BIL、反射率和 NDVI 抽检；一个合成数据的自选波段 NDVI 经界面计算并核对数值。森林 OpenCL 自检在一台 NVIDIA GPU 上报告内核调用。这些结果不代表真实场景、其他设备或长期稳定性均已验证。

一组真实森林数据以相对拼接导出并通过 ENVI 校验，状态仍为“完成/待复核”，影像质量和绝对位置尚未人工审阅；另一组曾暂停，未完成。真实城市、白暗参考与不同场景仍需进一步验证，城市专用算法待完善。第三方条款见 notices；软件自身许可及再分发权利需另行核实。

## English

HSI Studio 1.0 is a Windows hyperspectral processing workbench with City (general workflow) and Forest batch mosaicking queues and a shared reflectance and spectral-index workspace. This is a test build, not a production release validated across all sensors and scenes.

### Package and startup

On Windows x64, extract the entire package into a writable local folder and launch "高光谱拼接助手.exe". Do not copy the exe alone: program contains modules, runtime contains the bundled environment, notices contains third-party notices, and 使用说明.txt is the original Chinese guide. A separate Python installation is not required. Keep the directory structure and backups, and allow ample space for outputs and intermediates.

### Workflow

Choose City or Forest on the home screen. In the queue, select the raw data directory and a separate output directory; choose auxiliary data and positioning as needed. Check the inputs, group status, exceptions and estimated disk space. Select groups, review the confirmation and start. After processing, inspect the status, logs, previews and post-write validation. For failures, check input files, paths and free space first.

Relative-only mosaics do not have orthorectified absolute positioning and require review. The shared analysis workspace can load supported ENVI BIL data, calculate reflectance with compatible white and dark references, and calculate spectral indices including NDVI with selected bands. Verify band choices, calibration inputs and outputs for each scene; previews are not a substitute for quality control or GIS alignment.

The original guide lists matching .os, .hdr and .txt files and MergeLocation.txt for raw groups. Outputs include ENVI BIL and a companion header; keep quality records with them. GPU acceleration requires a compatible OpenCL device and driver. CPU fallback is available; not every step runs on the GPU.

### Validation and limitations

The project self-test and two-group City and Forest batch runs were exercised on synthetic data. Forest tests covered Graph Cut, 480-band BIL, reflectance and NDVI checks; one custom-band NDVI result was checked numerically. An OpenCL self-test reported kernel calls on one NVIDIA GPU. These tests do not establish reliability on other devices, scenes or long runs.

One real Forest group was exported in relative-only mode and passed ENVI validation but remains "complete / review required"; image quality and absolute positioning have not been manually reviewed. A second group was paused before completion. Real City data, real white/dark references and other scenes still need validation; City-specific algorithms remain unfinished. See notices for third-party terms; the software's own license and redistribution rights need separate verification.

原有“使用说明.txt”反映旧版森林界面，现行入口与流程以本 README 和软件界面为准。The original Chinese guide describes an older Forest interface; use this README and the current UI for the present workflow.