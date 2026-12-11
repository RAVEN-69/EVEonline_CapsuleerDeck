<div align="center">

<img src="https://images.evetech.net/corporations/98847187/logo?size=256" width="112" alt="Virgo Galactic Alliances [-VGA] Logo" />

# Capsuleer Deck · 克隆人终端

**Virgo Galactic Alliances `[-VGA]` Custom Edition**

一款面向 **EVE Online 世界服（Tranquility）** 的全能、轻量级桌面综合辅助终端  
*A modern, lightweight, 100% EULA-compliant EVE Online (Tranquility) desktop companion suite*

[![Version](https://img.shields.io/badge/Version-V0.3.2.0%20Beta-2563eb?style=flat-square)](https://github.com/RAVEN-69/CapsuleerDeck/releases)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776ab?style=flat-square)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-0ea5e9?style=flat-square)](#快速开始与下载安装)
[![EULA](https://img.shields.io/badge/EVE%20EULA-100%25%20Compliant-16a34a?style=flat-square)](#合规与隐私安全说明)
[![License](https://img.shields.io/badge/License-MIT-64748b?style=flat-square)](LICENSE.txt)

[中文文档](#功能全景一览22-大核心模块) · [English Overview](#english-overview) · [下载安装](#快速开始与下载安装) · [SSO 权限透明表](#合规与隐私安全说明) · [源码运行与打包](#开发者指南源码运行与打包)

</div>

---

## 核心亮点

- **22 大实战功能模块，一站式覆盖全职业**：采集精炼、工业制造、行星开发、反应、市场查价与估价、套利搬砖、LP 商店、脑浆养号、图形化舰船装配模拟、882 个全级别任务速查、深渊指南与收益、本地/D-Scan 情报、实时日志 DPS & 红名雷达、路线堵门预警、多角色钱包/产线/技能/收支/全局资产身家。
- **本地 SQLite 缓存 + 后台定时错峰静默同步**：启动 **0.1 秒秒开还原**全部模块数据无需等待，后台每 5 分钟自动错峰静默刷新行情与角色状态，跨模块共享单品价格缓存。
- **全局快捷键 `Ctrl+K` 万能搜索面板**：任意页面按 `Ctrl+K` 弹出 Spotlight 式搜索框，键盘流秒切 22 个页面、直接查 4,858+ 商品五大中心价格、直达 882 个任务配船或触发快捷操作。
- **4 套官方 EVE 高清壁纸整窗皮肤 + 系统托盘挂机**：内置深空蓝 / 舰队青 / 艾玛金 / 渊狱红 4 套官方壁纸无缝底纹皮肤（及亮色/暗色/跟随系统），支持缩入 Windows 系统托盘后台接收市场压价、产线完工、技能断练与红名雷达弹窗提醒。
- **中英文实时无缝切换 & 内置自动更新**：全界面 100% 双语支持，启动自动检测 GitHub Releases 新版本，支持应用内一键下载并拉起安装向导升级。

---

## 功能全景一览（22 大核心模块）

### 一、采集与精炼（Harvest & Refining）
| 模块 | 核心能力 |
| :--- | :--- |
| **采集与矿石收益** | 覆盖 **标准矿石（16） / 冰矿（8） / 月矿 R4–R64（20） / 气云（17）**，实时对比五大贸易中心 **卖原矿 / 卖压缩 / 精炼卖产物** 净收益，按 `ISK/m³` 与 `ISK/小时` 排序；支持自定义过滤小额钓鱼单与导出 CSV。 |
| **矿物价格表** | 实时展示 8 大基础矿物在 Jita 4-4 / Amarr / Dodixie / Rens / Hek 的买卖价差。 |
| **精炼效率明细** | 多角色 SSO 自动读取技能、植入体、当前停靠 NPC 站精确基础精炼率（50%/32%/30%）与军团有效声望（含 Connections/Diplomacy），精确核算每种矿石的最终产出率与 NPC 精炼税。 |

### 二、工业制造（Industry）
| 模块 | 核心能力 |
| :--- | :--- |
| **蓝图利润与采购** | 内置全服 **4,858+ 蓝图**中英文离线模糊搜索，精确计算 ME 0–10 原料、制造净利、ROI %，支持一键复制 EVE **Multibuy** 批量购买清单。 |
| **蓝图研究计算** | 结合角色实际科研技能与建筑/插件加成，计算 ME 0–10 / TE 0–20 逐级耗时、作业费、回本流程数、拷贝耗时及 T2 发明概率与数据核心需求。 |
| **行星开发 (PI) 三合一** | ① **收益排行 (P1–P4)**（官方 POCO 基准价税率公式）；② **全链生产规划 (P4→P0)**（递归展开各级工厂数、艾比斯级 Epithal 运载趟数、30 天月收益与 Multibuy）；③ **星系行星资源匹配**（勾选 8 类行星秒查可 100% 本地自给的 P1–P4 产物）。 |
| **反应利润计算** | 自动加载全服官方月材复合、气云富勒烯混合与生化增效剂反应公式，支持阿塔诺/塔塔拉、插件、低安/00 倍率与燃料块成本，按每小时净利排行并支持 Multibuy。 |
| **星系工业指数** | 拉取全宇宙实时 6 项工业成本指数（制造/ME/TE/拷贝/发明/反应），支持按空域、距主市场跳数筛选及添加任意自定义星系对比。 |

### 三、市场与贸易（Market & Trade）
| 模块 | 核心能力 |
| :--- | :--- |
| **市场价格查询** | 支持中英文联想搜索与 Type ID 直查（覆盖全服 40,000+ 商品），一键并发比价 **五大贸易中心** 最低卖单/最高买单/价差/挂单量/`ISK/m³`（自动适配 PLEX 全服市场），点击任意中心展开 **前 15 档真实买卖盘口**，支持一键游戏内打开市场。 |
| **货仓 / 合同估价** | 内置版 Evepraisal / Janice：游戏内货仓、合同、EFT 装配直接 `Ctrl+C` 粘贴，秒出卖单/买单/中间价/自定义回购价（如 90% Jita Buy）与体积密度，自动支持中英文混贴合并与 PLEX 全服价。 |
| **军团分红与回购** | 专为 `Virgo Galactic Alliances [-VGA]` 打造：粘贴舰队战利品/联合挖矿清单，自定义回购比例、军团抽成与成员权重（如指挥/加成船 `1.5`），一键生成舰队分红账单或 `-VGA` 回购合同说明。 |
| **脑浆与 PLEX 计算** | 实时拉取全服 PLEX、提取器、大小注入器与多角色训练证价格，核算「挂机抽脑浆养月卡」月净利，并按官方 **0–5M / 5M–50M / 50M–80M / 80M+** 衰减阶梯精确计算吃脑浆所需针数与总 ISK。 |
| **LP 商店兑换收益** | 内置 17 个主流任务/势战/海盗军团，扣除直接 ISK、所需兑换物品成本与税费，按真实 **净 ISK/LP** 降序排行。 |
| **套利与搬砖（升级版）** | **121 种** 5 大分类高流通商品池；支持 **瞬买→瞬卖 / 瞬买→挂卖单 / 挂买单→挂卖单** 3 种交易模式 0ms 切换；内置隐运/工业舰/DST/货舰预设与 **高安防强暴风险评估**；支持 **同路线贪心拼单装满货仓**、一键复制整船 Multibuy、自动查找 **返程顺路货** 及 **一键跳转堵门预警**。 |

### 四、战斗与任务（Combat & Missions）
| 模块 | 核心能力 |
| :--- | :--- |
| **舰船装配模拟（图形化 Pyfa-lite）** | 内置官方全服 **430 艘舰船** + **5,064 件可装配模块/改装件/无人机/弹药**离线库；按舰船硬点/尺寸/资源自动过滤不可用装备；**默认读取登录角色真实技能**（兼支持全5/全4/全3/全0）；左侧高还原度 **深空环形装配盘 + CCP 3D 舰船渲染图 + 资源进度条 + 四抗柱状图**；支持 **一键装满同槽 / 全武器装弹**、**全开 vs 关推双电容续航**、EFT 导入导出与 5 大中心实时造价。 |
| **任务 / 刷怪 / 虫洞速查** | 离线收录 **882 个 L1–L5 / 燃烧者（混乱系列） / 故事线任务**（中英文智能模糊匹配，支持粘贴任务简报自动识别），提供伤害/抗性/电子战提醒与实测 100% 合规的 EFT 装配；附 14 大势力抗性表、37 个常见虫洞编号与 6 大异常天体效应速查。 |
| **深渊指南与收益记录** | 5 大深渊天气效果、T1–T6 翻车怪击杀优先级、4 套实测合规深渊 EFT 装配，内置持久化深渊战利品收益记录器自动扣纤维费算真实 `ISK/小时`。 |
| **实时日志与红名雷达** | 100% 合规监听本地 `Documents\EVE\logs`：实时统计刷怪/深渊近 30 秒输出 DPS、承伤 DPS 与每小时赏金；同时监听军团/联盟预警频道日志，命中关键词立即右下角红框弹窗 + 警报声。 |
| **本地 / D-Scan 情报** | 游戏内本地成员列表或定向扫描 `Ctrl+A → Ctrl+C` 粘贴自动识别：统计网格内外舰船/建筑数量，或批量解析本地全员联盟/军团构成（自动高亮 `-VGA` 友军），一键复制舰队战报摘要。 |
| **路线与堵门预警** | 查询任意两星系官方路线（安全/最短/低安），标红过去 1 小时高危 PVP 舰船/太空舱击杀星系，支持选中高危星系一键 **「避开重算」**。 |

### 五、角色与监控（Character & Ops）
| 模块 | 核心能力 |
| :--- | :--- |
| **钱包与订单监控** | 汇总全部角色总 ISK、活跃买卖挂单总额与 24h/7d 净收支；自动标红并置顶 **被压价/被超价订单**，双击直接在 EVE 游戏内打开市场改单。 |
| **产线与技能队列** | 统一监控多角色制造/研究/拷贝/发明/反应产线倒计时（完工标绿），监控技能训练队列（空队列 / 暂停 / 不足 24h 标红并触发桌面弹窗提醒）。 |
| **个人收支分析** | 复用钱包流水权限，自动汇总近 24 小时 / 7 天 / 30 天全角色在赏金/ESS、任务奖励、市场买卖、工业行星、合同转账等维度的收支与净利。 |
| **全局资产与总身家** | 一键扫描全部角色全宇宙资产（自动追溯船舱/集装箱嵌套至所属空间站/建筑），结合官方市场基准价排除 BPC 精准核算 **总身家 = 钱包 + 挂单 + 全局资产**，支持中英文全局搜物。 |

---

## 快速开始与下载安装

### 方式一：直接下载 Windows 安装包（推荐）
1. 前往本仓库 **[Releases 页面](https://github.com/RAVEN-69/CapsuleerDeck/releases)** 下载最新版 `CapsuleerDeck_Setup_V*.exe`。
2. 双击运行安装向导（未签名独立开源软件如触发 Windows SmartScreen 提示，点击 **「更多信息 → 仍要运行」** 即可）。
3. 启动软件后：
   - **无需登录**即可立即使用市场查价、货仓估价、采集收益、蓝图/PI/反应计算、套利搬砖、舰船装配模拟、882 个任务速查与路线堵门预警等全部公共功能；
   - 点击顶栏 **「登录添加角色 (SSO)」** 通过 EVE 官方 OAuth2 页面授权后，解锁精确角色技能装配/精炼、多角色钱包/订单压价、产线/技能监控、收支分析、全局资产与游戏内一键打开市场窗口。

---

## 合规与隐私安全说明

> **100% 符合 EVE Online 用户协议（EULA）**
> - 本软件仅调用 CCP 官方公开/授权 ESI 接口（`esi.evetech.net`）及读取游戏客户端主动写入的本地纯文本日志文件（`Documents\EVE\logs`）。
> - **绝不读取游戏内存、绝不注入进程、绝不模拟鼠标键盘自动化操作、绝不接触账号密码**。
> - 所有角色 OAuth2 Token 与本地 SQLite 缓存数据库（`cache/capsuleer_cache.db`）均**仅保存在你本机**，随时可在 [EVE 第三方应用管理页面](https://community.eveonline.com/support/third-party-applications/) 一键撤销授权。

<details>
<summary><b>展开查看全部已申请的 EVE SSO 权限列表（均为只读或官方 UI 弹窗）</b></summary>

| ESI Scope | 用途说明 |
| :--- | :--- |
| `esi-skills.read_skills.v1` | 读取角色已学技能（用于精确精炼率、科研耗时与舰船装配模拟） |
| `esi-skills.read_skillqueue.v1` | 监控多角色技能训练队列（断练/暂停/<24h 预警） |
| `esi-clones.read_implants.v1` | 读取精炼植入体加成 |
| `esi-location.read_location.v1` | 读取当前停靠空间站/建筑，自动匹配 NPC 站基础精炼率 |
| `esi-universe.read_structures.v1` | 解析玩家建筑名称与安等 |
| `esi-characters.read_standings.v1` | 计算 NPC 军团声望对应的精确精炼税 |
| `esi-wallet.read_character_wallets.v1` | 汇总多角色钱包余额与收支流水分析 |
| `esi-markets.read_character_orders.v1` | 监控活跃买卖挂单与压价预警 |
| `esi-industry.read_character_jobs.v1` | 监控制造/科研/拷贝/发明/反应产线倒计时 |
| `esi-assets.read_assets.v1` | 全局资产搜索与总身家估值 |
| `esi-ui.open_window.v1` | 双击表格物品在 EVE 客户端打开市场/资料窗口 |

</details>

---

## 开发者指南：源码运行与打包

### 环境要求
- **Python 3.10+**（核心逻辑基于 Python 标准库 `tkinter` / `sqlite3` / `http.client` / `ctypes`）
- **Pillow**（用于渲染军团徽标、官方 EVE 壁纸底纹与舰船 3D 渲染图）：
  ```bash
  pip install pillow
  ```

### 从源码运行
```bash
python eve_ore_tool/main.py
```
或在 Windows 下直接双击项目根目录的 `启动.bat`。

### 一键打包为独立 `.exe` 与 Windows 安装包
1. 安装打包依赖：`pip install pyinstaller`（如需生成安装向导，请安装 [Inno Setup 6/7](https://jrsoftware.org/isinfo.php)）。
2. 运行：
   ```bash
   python build.py
   ```
   （或双击 `打包成exe.bat`）——将自动同步版本号、生成中英文发布说明、编译独立程序，并在 `release/` 目录输出标准 Windows 安装包 `CapsuleerDeck_Setup_<Version>.exe`。

---

## English Overview

**Capsuleer Deck** (*Virgo Galactic Alliances `[-VGA]` Custom Edition*) is a fast, modern, **100% EULA-compliant** EVE Online (Tranquility) desktop companion suite built with Python and official CCP ESI APIs.

- **22 Modules in One Clean Accordion UI**:
  - **Harvest & Refining**: Standard Ore (16), Ice (8), Moon Ore R4–R64 (20), Gas Clouds (17), Mineral Prices, and Exact Per-Character Reprocessing Breakdown (with automatic NPC station yield & standing tax).
  - **Industry**: 4,858+ Blueprint Profit & Multibuy, Blueprint ME/TE/Copy/Invention Research Calculator, 3-in-1 Planetary Industry (PI) Suite (Profit, P4→P0 Chain Planner, System Planet Finder), Reactions Profit Analyzer, and Universe System Cost Index Finder.
  - **Market & Trade**: 5-Hub Market Price Lookup & Top-15 Order Book (40,000+ items + Global PLEX), Cargo/Contract/EFT Appraisal, `-VGA` Corp Loot Splitter & Buyback, PLEX & Skill Farming Calculator (with official SP attenuation tiers), 17-Corp LP Store Analyzer, and Upgraded Hub Arbitrage (121 categorized goods, 3 trade modes, gank risk badges, multi-item cargo packer, return cargo & Route Intel link).
  - **Combat & Missions**: Graphical Ship Fitting Simulator (430 ships + 5,064 official modules with ship-aware filtering, real logged-in character skills, radial fitting ring, dual All-On/No-Prop capacitor stability, EFT/Multibuy export), 882 Bilingual Missions (L1–L5/Burner/Storyline) + 14 Factions + 37 Wormholes, Abyssal Guide & ISK/hr Logger, Live EVE Gamelogs DPS & Chatlogs Intel Radar, Local/D-Scan Analyzer, and Route Gatecamp Intel.
  - **Character & Ops**: Multi-character Wallet & Undercut Monitor, Industry Jobs & Skill Queue Alerts, Income & Expense Analytics (24h/7d/30d), and Global Asset Search & Net Worth.
- **Performance & UX**: Local **SQLite WAL cache** for instant `<100ms` startup hydration + staggered background auto-sync, global **`Ctrl+K`** Spotlight Command & Universal Search palette, **4 official EVE Online wallpaper skins**, **Windows System Tray** background mode, live **EN/ZH** switching, and built-in **GitHub Auto-Updater**.

---

## 支持作者与版权声明 / Support & Copyright

- **完全免费 & 自愿打赏**：本工具所有功能 100% 免费开源。如果它帮你多赚了 ISK 或省下了时间，欢迎在游戏内向角色 **`Butabani`** 随意打赏 ISK 支持后续更新（Fly Safe o7）。
- **开源协议**：遵循 [MIT License](LICENSE.txt)。
- **版权声明**：*EVE Online and all related logos, names, ship renders, wallpapers, and game data are the intellectual property of **CCP hf.** Capsuleer Deck is an unofficial community project and is not affiliated with or endorsed by CCP hf.*
