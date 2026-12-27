# 500MW Thermal Power Plant Electrical Primary System Design ⚡🏭
# 500MW 新建火力发电厂电气一次系统设计（含 49.3MW 风电接入）

> **Course Project: Electrical Part of Power Plants / 《发电厂电气部分》课程设计**  
> **Tech Stack / 技术栈:** `PSASP` | `AutoCAD` | `Power System Short-Circuit Calculation` | `Primary Equipment Selection`

---

## 📌 Project Overview / 项目简介

**[EN]**  
Electrical primary system design for a newly planned 500MW coastal thermal power plant in Guangdong, China. The plant consists of 2×200MW and 2×50MW turbine-generators, connecting to 220kV, 110kV, and 10.5kV networks, along with a 49.3MW offshore wind farm integrated at the 110kV bus.  
The project covers busbar configuration comparison, PSASP short-circuit modeling, manual per-unit verification, 220kV/10kV equipment selection, and 4 full-set CAD engineering drawings.

**[中文]**  
针对广东某地区新建 500MW 凝汽式火力发电厂（2×200MW + 2×50MW 机组）进行电气一次部分设计。电厂以 10.5kV、110kV、220kV 三个电压等级接入系统，并在 110kV 母线接入 49.3MW 大型近海风电场。  
内容涵盖：主接线方案技术经济比选、PSASP 短路电流仿真与手算校核、10kV/220kV 设备选择校验，以及 4 张标准 CAD 工程图纸绘制。

---

## 🔧 Key Technical Highlights / 核心工作与成果

### 1. Main Electrical Connection / 电气主接线设计
- **[EN]** Compared dual-busbar and 3/2 breaker schemes. Selected: **220kV double busbar**, **110kV double busbar**, **10kV single busbar sectionalized**, and **generator-transformer unit connection**.
- **[中文]** 对比双母线与 3/2 接线方案，最终确定：220kV 双母线、110kV 双母线、10kV 单母线分段、发电机-变压器单元接线。

### 2. Short-Circuit Calculation (PSASP + Manual) / 短路电流计算与手算校核
- **[EN]** Built equivalent network in PSASP and verified with per-unit manual calculation (error < 3%).
- **[中文]** 利用 PSASP 建模计算，并用标幺值法手算校核（误差 < 3%）。

| Fault Bus / 故障母线 | Voltage / 电压 | PSASP \(I''\) (kA) | Short-Circuit Capacity / 短路容量 (MVA) |
| :--- | :--- | :--- | :--- |
| BUS_220 | 220kV | **11.106** | **4424.49** |
| BUS_110 | 110kV | **10.41** | **2073.06** |
| BUS_G1 (Gen Terminal) | 10.5kV | **48.936** | **889.97** |

### 3. Equipment Selection & Verification / 设备选型与校验 (Focus: 10kV & 220kV)
- **[EN]** Verified SF6 circuit breakers, disconnectors, CTs/PTs, tubular busbars, KYN28A-12 switchgear, and 10kV XLPE cables. Proposed enclosed busduct for 200MW units and 63kA breaker / current-limiting reactor for 50MW 10kV terminal (48.9kA).
- **[中文]** 完成 220kV SF6 断路器、隔离开关、CT/PT、管母及 10kV KYN28A-12 开关柜、交联电缆校验。针对 10kV 机端 48.9kA 大短路电流，提出 200MW 机组离相封闭母线 + 50MW 侧 63kA 开关柜/限流电抗器方案。

---

## 🖼️ Preview / 图纸预览
<img width="884" height="623" alt="image" src="https://github.com/user-attachments/assets/cf736ed9-9092-4db3-aade-3241fe79c7fb" />
<img width="717" height="511" alt="image" src="https://github.com/user-attachments/assets/532e05db-0ec8-4bb7-9d32-3bf1e3b593c4" />
<img width="953" height="671" alt="image" src="https://github.com/user-attachments/assets/71f55625-958a-458e-8397-bc08a9b94c55" />
<img width="947" height="669" alt="image" src="https://github.com/user-attachments/assets/bcc1a379-35e2-427f-924c-f941ab6d4477" />
<img width="848" height="207" alt="image" src="https://github.com/user-attachments/assets/7fe10782-1edb-4b2f-9258-007104daddfa" />



📚 References / 参考文献
黄兴泉. 《发电厂电气部分课程设计》. 中国电力出版社.

西北电力设计院. 《电力工程电气设计手册（第一分册）》. 中国电力出版社.

姚春球. 《发电厂电气部分（第四版）》. 中国电力出版社.

⚠️ Disclaimer / 声明
This repository is for academic coursework and portfolio demonstration only. All drawings are adapted from standard engineering templates for educational purposes.
本仓库仅用于课程学习与个人作品展示，图纸仅供教学交流参考。
