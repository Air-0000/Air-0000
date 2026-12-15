<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="刘正阳 Zhengyang Liu — 空地协同感知与自动驾驶" src="./assets/header-dark.svg" width="100%">
</picture>

<p align="center">
  <a href="https://zyliu.pages.dev/"><strong>个人主页 · zyliu.pages.dev</strong></a>
  &nbsp;·&nbsp;
  <a href="https://zyliu.pages.dev/projects.html"><strong>项目索引 (24)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://zyliu.pages.dev/evidence.html"><strong>实验口径与验证边界</strong></a>
  &nbsp;·&nbsp;
  <a href="mailto:zyliu@csust.edu.cn"><strong>zyliu@csust.edu.cn</strong></a>
</p>

> 长沙理工大学人工智能本科生（2025—2029）。聚焦**空地协同 3D 检测、跨高度几何泛化与自动驾驶闭环感知决策**，以第一作者推进 **DynaCoop** 及 CARLA 闭环 / VLA 延伸，并参与道路与车道线语义分割研究；同时开展多模态视觉、运筹调度与端侧工程实践。

<table>
  <tr>
    <td width="25%" valign="top">
      <sub><code>AIC 2026 · DOUBLE 2ND</code></sub><br/>
      <strong>AIC 2026 · 国赛二等奖 × 2</strong><br/>
      <sub>多模态检测 53.555 &amp; 遥感分割 73.32</sub>
    </td>
    <td width="25%" valign="top">
      <sub><code>AIC EDA · DOUBLE 3RD</code></sub><br/>
      <strong>“韬”智能杯 EDA · 双国三</strong><br/>
      <sub>3D 芯片算法演化 · 全国第 5 &amp; 第 6</sub>
    </td>
    <td width="25%" valign="top">
      <sub><code>ONSITE · NATIONAL RANK</code></sub><br/>
      <strong>OnSite · 全国第 8 名</strong><br/>
      <sub>港区运输调度 · 212,418.31 分 · 独立完成</sub>
    </td>
    <td width="25%" valign="top">
      <sub><code>ICAN &amp; CUMCM · 2026</code></sub><br/>
      <strong>iCAN 国三 · 国数模省一</strong><br/>
      <sub>具身智能全省第二 · 湖南赛区 A 题</sub>
    </td>
  </tr>
</table>

---

## 01 / 空地协同感知与自动驾驶研究

### DynaCoop · 跨高度空地协同感知与几何定深 `第一作者 · ICML / ICCV 2027 稿件推进中`

当无人机飞离训练高度时，冻结的纯视觉 3D 检测器因尺度收缩与视线深度漂移急剧失效（query AP 由 25 m 的 `0.584` 跌至 55 m 的 `0.003`）。DynaCoop 遵循统一原则——**仅当误差模型给出的可靠性检验确认有益时才执行几何校正，否则保留模型自身估计**，沿物理边界将 6-DoF 相对位姿解耦为垂向几何与平面漂移 $(x, y, \psi)$ 分别治理：

$$\hat{\rho} = \rho_{\text{net}} + \omega\left(\rho_{\text{geo}} - \rho_{\text{net}}\right), \qquad \Pi_h = \frac{\sigma_h}{\kappa H}, \quad \Pi_A = \frac{\sigma_A}{\kappa \tan A}, \quad \omega = \frac{1}{1 + \Pi_h^2 + \Pi_A^2}$$

$$\hat{\mathbf{p}} = \left(\Sigma_e^{-1} + \tilde{\Sigma}_c^{-1}\right)^{-1}\left(\Sigma_e^{-1}\mathbf{p}_e + \tilde{\Sigma}_c^{-1}\mathbf{p}_c\right), \qquad \tilde{\Sigma}_c = \Sigma_c + \Sigma_{\text{pose}}$$

**对比最新已发表 / 同期 SOTA（论文表 1–4 等数据协议，Griffin 25m 与真实路侧 V2X-Seq 2 Hz）**

| 方法 / 出处 | Griffin-25m AP | Griffin-25m AMOTA | Griffin 带宽 (B/s) | V2X-Seq AP | V2X-Seq AMOTA | V2X-Seq 带宽 (B/s) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| CoopTrack *(ICCV 2025)* | 0.479 | 0.488 | $1.17\times 10^5$ | 0.390 | 0.328 | $5.64\times 10^4$ |
| SparseCoop *(AAAI 2026)* | 0.559 | 0.509 | $9.73\times 10^4$ | 0.530 | 0.421 | $3.17\times 10^4$ |
| Long-SCOPE† *(CVPR 2026)* | 0.597 | 0.566 | $1.90\times 10^5$ | 0.532 | 0.576 | — |
| FFBL-Coop *(arXiv 2026 同期)* | 0.653 | 0.688 | $3.37\times 10^4$ | 0.548 | 0.611 | $8.48\times 10^3$ |
| **DynaCoop (Ours)** | **0.893** (`+0.296`) | **0.916** (`+0.350`) | **$1.00\times 10^4$** | **0.575** (`+0.043`) | **0.648** (`+0.072`) | **$2.29\times 10^3$** |

- **零重训跨高度泛化**：仅 25 m 训练在 40 m / 55 m / 20–60 m Random 分别达 **`0.849 / 0.864 / 0.878 AP`**，超过在各高度单独重训的 Early Fusion（`0.503 / 0.483 / 0.583`）与 CoopTrack（`0.396 / 0.364 / 0.468`）；剔除数据生成故障 scene 107 后 Random 达 `0.904 AP / 0.920 AMOTA`（已写入两稿附录，不直接与未剔除基线比）。
- **持续位姿偏差（3 种子均值）**：2 m 平移 **`0.731 AP`**（超 CoMET\* `0.506` 达 `+0.225`）；5° 偏航 **`0.668 AP`**（超 CoAlign\*+TM `0.581` 达 `+0.087`）；干净帧 `0%` 误改。
- **最新叠加迭代（2026.12.16）**：2D 峰值查询注入无人机检测器（GIJ）叠加 58 个未见混合高度（19–60 m）Random 场景新融合层（20% 近车丢弃、高置信误检减半、无需额外恢复模块），Griffin-25m 四次推理全部突破 90（`90.78 / 90.69 / 90.69 / 90.52`，均值 **`0.907 AP / 0.918 AMOTA`**），正并行验证 40 m / 55 m / Random 其余三档（论文严格标注额外 58 场景训练口径）。

### 其他在研与合作论文

| 方向 | 角色与状态 | 核心进展 |
| :--- | :--- | :--- |
| **空地协同闭环避撞与 VLA 适配** | 在研延伸 | CARLA Town05 车队遮挡横穿基准中，规则专家单车碰撞 `14/16`（减速至 10 km/h 仍 `13/16`、耗时 `18.63 s`），接入论文零重训真实无人机检测器（0.30 s 延迟）降至 **`1/16`**，正常通过仅多用 **`0.16 s`**（检出率 `94%`、中位误差 `0.78 m`）；正扩展至 Town03–10HD 多城镇 `jam`/`turn` 车辆基准，并推进面向 SimLingo（InternVL2-1B）等 VLA 的通用 3D token 适配器。 |
| **双几何引导道路与车道线语义分割** | 第二作者（导师一作）· 在研 | 在 23,000 张道路图像严格无增广多种子协议下完成 40+ 次消融，揭示「极坐标扫描护辐射车道线（`+0.52` vs 光栅）× 笛卡尔网格护横向斑马线与箭头」的互补规律；`Spatial-Mamba-T + Lovász + 极坐标/均匀笛卡尔双几何` 3 种子达 **`87.03 ± 0.01` mIoU**（车道线 `69.19` / 路标 `85.51` / 斑马线 `86.40`），正验证 `dualgeo`、`isw` 单图协方差白化与 `s2bridge` 几何桥。 |
| **电力变压器实时红外缺陷轻量化检测** | 第二作者 · 拟修改转投 | *A Lightweight Detection Model for Real-Time Infrared Defect Monitoring of Power Transformers*（Yin Xinyuan, **Zhengyang Liu**, Yi Zhang, Jinlai Zhang\*），拟结合审稿意见修改后转投。 |
| **协同感知与机器学习合作课题** | 二作 / 约三作 · 在研 | 同步参与两项协同感知与 ICML 合作研究课题，持续推进方法消融与结果核验。 |

---

## 02 / 多模态视觉竞赛与运筹调度

| 项目 / 课题 | 成果与核心工作 | 公开代码 |
| :--- | :--- | :--- |
| **OnSite 港区自动驾驶运力调度 & 校级大创** | 2026 OnSite 第九赛道**全国第 8 名**（队长独立完成全部方案与代码，80 场景官方总得分 **`212,418.31`**）；主持校级大创（2026.11—2028.11），基于云塘校区「理工快跑」929 单实测线建模时空错配度 $`\mathcal{M}=\mathcal{M}_{\text{T}}+\mathcal{M}_{\text{S}}`$ 与人/无人车/机器人同步调度（ALNS + DES）。 | [OnSite-Transportation](https://github.com/Air-0000/OnSite-Transportation) |
| **AIC 2026 多模态视觉与遥感分割** | 第八届全球校园人工智能算法精英大赛**国赛二等奖 × 2**：城市场景 RGB + IR + Depth 三模态检测（公开仓对应 DEIMv2 / Sovereign V23，Phase 2 官方提交 `53.555`；团队获奖主力为 Co-DINO 三模态方案，严格区分归属）与无人机遥感分割（LoveDA → 教师/伪标签/学生蒸馏 → 六视图推理，官方分 **`73.321759`**）。 | [AIC2026-multimodal-detection](https://github.com/Air-0000/AIC2026-multimodal-detection) |
| **“韬”智能杯 3D 芯片 EDA 算法演化** | 第八届 AIC 首届 EDA 专项赛**双国三**（物理设计协同演化全国第 6、网表切分目标演化全国第 5；全智赛组委会〔2026〕149/145 号），搭建统一演化 harness v0.1 内核与 mock 联调体系。 | [通知与记录](https://zyliu.pages.dev/evidence.html#eda-evidence) |
| **RS Analysis & 遥感 / 开放词汇 / 世界模型** | 2.6M 轻量遥感建筑分割（mIoU `87.7%`）与双时相变化检测（F1 `65.0%`）；3DGS 世界模型研究题设；Qwen2.5 开放词汇增强与 YOLOv8 DBB / DCNv4 算子探索。 | [RS_Analysis](https://github.com/Air-0000/RS_Analysis) · [3dgs-snn-world-model](https://github.com/Air-0000/3dgs-snn-world-model) · [llm-semantic-detection](https://github.com/Air-0000/llm-semantic-detection) |

---

## 03 / 科研诊断工具与端侧工程

| 项目 | 技术栈与关键实测 | 公开链接 |
| :--- | :--- | :--- |
| **NN Lens Studio** | 零依赖浏览器端 + Tauri 2 离线神经网络可视化与诊断工作台：JS 与 C/Wasm 双后端逐位校验（`146/146` 门禁通过）、自研 `nn-lens-ir`（torch.fx 互导）与 `PairTracer` 双臂轨迹诊断。 | [nn-lens-studio-showcase](https://github.com/Air-0000/nn-lens-studio-showcase) |
| **RM-Vision 自瞄系统** | 基于同济 [sp_vision_25](https://github.com/TongjiSuperPower/sp_vision_25)（MIT）二次开发：YOLO11-Pose TensorRT 推理、显式五次多项式 $C^2$ 轨迹规划（均值 `0.038 ms` / P99 `0.098 ms` / `0%` 越界）、NIS 自适应 EKF 与 RK4 弹道。 | [rm-vision](https://github.com/Air-0000/rm-vision) |
| **AirMark 光学测距** | STM32F407 + 近红外 5 点信标单目测距：2 行流式并查集将连通域 SRAM 从 `158.7 KB` 压至 **`17.00 KB`**，`45/45` C 单测通过；物理光学 SIL 误差 `0.02%–0.38%`（30,000 lux 强光 `0.12%–0.17%`，实物板级待测）。 | [airmark_range_finder](https://github.com/Air-0000/airmark_range_finder) |
| **Nili 念念 v2.3.0** | 16 GB 显存部署 Hermes3.6-35B-A3B MoE 的本地多模态 Agent（`~55 tok/s`, 2.5×）：MindCore + SNN 在线学习（`25% → 62%`）、BM25 记忆与 `16+` 自研 MCP 工具（私有仓）。 | [诊断记录](https://zyliu.pages.dev/evidence.html#nili-evidence) |
| **其他公开实践** | 类脑 CANN 导航公平消融 · BioHebbian · MathorCup 量子退火 QUBO · GreenEnergy · 32 位 MIPS CPU / AAOS · PoseAlarm · Squircle To-Do · Obsidian 防卡顿插件。 | [全部 24 项索引 ↗](https://zyliu.pages.dev/projects.html) |

---

<p align="center">
  <sub>内容同步于 2026.12.16 · 完整实验口径、负结果消融与归属说明见 <a href="https://zyliu.pages.dev/evidence.html">zyliu.pages.dev/evidence.html</a></sub>
</p>
