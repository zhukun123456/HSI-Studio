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

## 界面示例 / Screenshots

以下为 1.0 界面截图。光谱工作区使用合成演示数据，仅用于展示界面，不代表真实场景精度或反射率计算结果。 / These screenshots show version 1.0. The spectral view uses synthetic demonstration data, not a real-scene accuracy or reflectance result.

![HSI Studio 首页 / Home](home.png)

首页：两个批量入口、共用光谱工作区和 GPU 选项。 / Home: two batch entries, the shared spectral workspace and the GPU option.

![城市批量队列 / City batch queue](queue.png)

城市版空队列示例；森林版也提供批量队列。 / An empty City queue; Forest also provides a batch queue.

![光谱工作区 / Spectral workspace](spectral.png)

光谱工作区：图层列表、影像预览和分析工具；图中为合成 DN。 / Layer list, preview and analysis tools; the image is synthetic DN.

## 详细使用指南 / Detailed guide

### 1. 准备与启动 / Prepare and start

将完整 ZIP 解压到可写目录，保留文件夹结构，不要只复制 EXE。双击“高光谱拼接助手.exe”；程序以现有 Windows 打包环境运行，无需另装 Python。请先备份输入并准备足够的磁盘空间。 / Extract the complete ZIP to a writable folder, preserving its structure; do not copy the EXE alone. Start “高光谱拼接助手.exe”. The Windows bundle does not require a separate Python installation. Back up inputs and allow sufficient disk space.

### 2. 批量拼接 / Batch mosaicking

首页选择城市版（通用流程）或森林版，进入队列后选择输入目录和输出目录，扫描数据并核对每组状态。勾选要处理的组，设置拼接模式，确认预计数据量和输出位置后开始。运行中查看进度、日志及异常；可按界面提示暂停。完成后逐组检查输出和 QA，不要仅凭“完成”判断质量。 / Choose City (general workflow) or Forest on the home screen. In the queue, select input and output folders, scan and inspect each group. Check the groups to process, choose the mosaic mode and review the estimated size and destination before starting. Monitor progress, logs and errors; pause as prompted. Inspect outputs and QA for each group rather than treating completion alone as proof of quality.

### 3. 光谱工作区 / Spectral workspace

从首页打开光谱工作区，用“添加数据”加载符合本程序约定的 480 波段小端 ENVI BIL 及配套 HDR（UInt16 或 Float32）。左侧勾选控制显隐，右键图层可设置 RGB 波段或移除；工具栏可缩放、适合视图，拖动分隔线调整区域。预览仅显示最上方可见图层，不是地理配准或多图层叠加。 / Open the spectral workspace from Home and add a compatible 480-band little-endian ENVI BIL with its HDR (UInt16 or Float32). Toggle visibility at left; right-click a layer to set RGB bands or remove it. Zoom, fit and drag dividers to adjust the view. The preview shows only the top visible layer; it is not a georeferenced overlay.

少波段指数 BIL 可作为“仅预览”图层加载，但不能用作分析源。 / A reduced-band index BIL can be loaded for preview only, not as an analysis source.

### 4. 反射率与植被指数 / Reflectance and vegetation indices

在右侧选择分析源并打开相应计算设置。原始 DN 必须按实际数据提供白、暗参考进行校准；只有确认输入已校准时才选择反射率输入。白板百分比是所有波段共用的单一值，可保存或加载 JSON，并非逐波段白板光谱。填写输出位置并检查参数后运行。 / Select an analysis source and open the relevant calculation settings. Calibrate raw DN with appropriate white and dark references; select reflectance input only when it is already calibrated. The white-panel percentage is a single value for all bands, saved or loaded as JSON, not a per-band spectrum. Check parameters and the output location before running.

植被指数设置中选择指数并检查所需波段及实际波长；可按数据修改波段编号。NDVI 为 (N-R)/(N+R)，EVI 为 2.5(N-R)/(N+6R-7.5B+1)。运行后核对输出和 spectral_qa.json 中记录的选择；无效像元或零分母需结合 NoData 解释。 / Select indices and verify the required bands and actual wavelengths; band numbers can be changed for the data. NDVI = (N-R)/(N+R), EVI = 2.5(N-R)/(N+6R-7.5B+1). After running, inspect the products and selections recorded in spectral_qa.json; interpret invalid pixels or zero denominators using NoData.

其中 N、R、B 分别为近红外、红、蓝波段反射率。 / N, R and B denote near-infrared, red and blue reflectance, respectively.

### 5. 输出复核与排查 / Review and troubleshooting

输出中的 BIL 数据与 HDR 头文件应一起保留；结合日志和 QA 检查尺寸、波段及异常，再人工检查接缝、影像与位置。仅相对拼接没有正射约束，即使 ENVI 校验通过也仍需复核绝对位置。未识别数据时检查输入目录、文件配套和格式；输出目录应与输入不同，并确认空间与写入权限。GPU 不可用时可关闭加速尝试 CPU。 / Keep each BIL with its HDR. Check dimensions, bands and warnings in logs and QA, then review seams, image quality and position. Relative-only mosaics lack orthorectification constraints; ENVI validation does not establish absolute position. If no data are found, check the input folder, matching files and format. Use a separate writable output folder with sufficient space. If GPU is unavailable, try CPU with acceleration disabled.