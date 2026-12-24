<p align="center"><img src="docs/brand/banner.png" alt="心飞抽奖 · ITXINFEI LOTTERY" width="100%"/></p>

<h1 align="center">心飞抽奖 · itxinfei-lottery</h1>

<p align="center">
  <b>跑在会议室投影上的现场抽奖桌面程序：双窗口、断网可用、结果可复现</b><br/>
  Python 3.10+ · PySide6（Qt 6）· PyInstaller 单文件夹打包 · JSON + SQLite 存储 · Apache-2.0 开源
</p>

<p align="center">
  <b>GitHub Pages</b>　
  <a href="https://itxinfei.github.io/itxinfei-lottery/"><b>🌐 官网</b></a> ·
  <a href="https://itxinfei.github.io/itxinfei-lottery/demo/desktop/"><b>💻 桌面演示</b></a>
</p>

<p align="center">
  <b>Cloudflare Pages</b>　
  <a href="https://itxinfei-lottery.pages.dev/"><b>🌐 官网</b></a> ·
  <a href="https://itxinfei-lottery.pages.dev/demo/desktop/"><b>💻 桌面演示</b></a>
</p>

<p align="center">
  <a href="https://gitee.com/itxinfei/itxinfei-lottery" target="_blank">Gitee</a> ·
  <a href="https://github.com/itxinfei/itxinfei-lottery" target="_blank">GitHub</a> ·
  <a href="https://gitee.com/itxinfei/itxinfei-lottery/releases">版本发布</a>
</p>

<p align="center">
  <a href="https://gitee.com/itxinfei/itxinfei-lottery/stargazers"><img src="https://gitee.com/itxinfei/itxinfei-lottery/badge/star.svg?theme=gvp" alt="star"></a>
  <a href="https://gitee.com/itxinfei/itxinfei-lottery/members"><img src="https://gitee.com/itxinfei/itxinfei-lottery/badge/fork.svg?theme=gvp" alt="fork"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.10+-3776AB.svg?logo=python&logoColor=white" alt="Python 3.10+"/>
  <img src="https://img.shields.io/badge/GUI-PySide6-41CD52.svg" alt="PySide6"/>
  <img src="https://img.shields.io/badge/storage-JSON%20%2B%20SQLite-003B57.svg?logo=sqlite&logoColor=white" alt="JSON + SQLite"/>
  <img src="https://img.shields.io/badge/license-Apache--2.0-blue.svg" alt="License Apache-2.0"/>
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg" alt="Windows | macOS | Linux"/>
</p>

<p align="center"><b>简体中文</b> · <a href="README.en.md">English</a></p>

<p align="center"><sub>在线「桌面演示」是静态网页 mock，仅展示界面与交互，不连接真实抽奖逻辑；完整程序请按「快速启动」本地运行，或从 Releases 下载打包好的 Windows 版本（无需 Python、可离线）。演示入口访问码 <code>itxinfei</code>，演示账号 <code>admin / 123456</code>。GitHub Pages 为备用镜像。</sub></p>

---

> **⚠️ 先说清楚：克隆下来跑不起来是正常的**
>
> 本仓库只开放源码，不含建库脚本。数据库表结构与初始化数据随商业授权 / 私有化部署交付，克隆后启动连不上数据源属于预期现象，不是文件漏传。
>
> - **只想知道长什么样** → 点上面的演示地址，静态 mock 数据，不用装任何东西。
> - **要能真跑起来** → 拿预置虚拟机镜像（数据库、缓存、注册中心、消息队列全部配好，导入即用），或走私有化交付同时获取建库脚本。
> - **只想读代码、看架构** → 完全不受影响。
>
> 联系方式见文末。

## 60 秒看懂

心飞抽奖是一个**专门给线下现场活动用的桌面抽奖程序**：主持人在主控窗口操作，观众看另一块独立大屏。它针对现场三个老坑给出答案——临开场装不上（PyInstaller 打包、双击即用、不联网）、投到墙上字糊（大屏独立窗口、字号按屏幕高度自适应）、抽完没人信（随机种子可当场公开、同名单同种子结果完全一致）。

| 你关心的 | 心飞抽奖怎么解 |
| --- | --- |
| 临开场装不上、现场没网 | PyInstaller 打成文件夹，拷到现场机器双击即用，不装 Python、不联网 |
| 投到墙上字糊成一片 | 大屏独立窗口，字号按屏幕高度计算，全屏后只剩滚动与揭晓 |
| 抽完没人信结果 | 随机种子当场公开，同名单同种子顺序完全一致，结果可复现 |
| 主持人操作被观众看到 | 主控与大屏两个窗口，大屏没有任何可点击元素，只负责呈现 |
| 想换成自己活动的品牌 | 设置页「品牌」组可改软件名、英文名、出品方、图标缺省字与自定义图标，无需改代码 |

> 适合公司年会、答谢会、团建台上抽奖，展会 / 门店现场互动，几十到几百人的场子；**不适合**需要审计留痕、多方监督、逐人核验的正式摇号（车牌、学位、保障房分配等）。

## 三条主线

1. **现场抽奖主线**：名单导入（Excel / CSV / TXT，支持姓名列、工号列、小组、编码自动识别）→ 奖项与名额配置（五档 + 自定义、权重、重复中奖限制、分组限流）→ 两段式抽奖（滚动 → 喊停落定）→ 作废 / 补抽 / 结果导出。
2. **大屏呈现与公平主线**：独立投影大屏、四套皮肤、自适应字号、开场封面与倒计时、合成音效、揭晓实心牌子；随机抽样默认使用系统密码学熵源并支持外部种子复现，全程断网、无「指定必中」开关。
3. **多端演示与分发主线**：PySide6 桌面程序（Windows / macOS / Linux）+ PyInstaller 离线打包 + 静态演示站（desktop / admin / mobile）+ 官网双轨发布到 GitHub Pages / Cloudflare Pages + pytest 单元测试与 UI 巡检。

## 关键数字

以下为 2026-12-19 对当前工作区的结构统计与项目文档自述（非压测数据）：

- **技术栈**：Python **3.10+**、PySide6 **>=6.11**（Qt 6）、pydantic **>=2.13**、openpyxl **>=3.1**、pygame **>=2.6**（可选音效）、pytest **>=9.1**（开发测试）。
- **功能规模（项目文档自述）**：主控约 **10 个页面**、设置约 **10 组 90 项**；大屏 **4 套皮肤**（深红 / 墨黑 / 纸白 / 纯白）、**5 档奖项 + 自定义档**；名单支持 **Excel / CSV / TXT** 三种格式。
- **测试（项目文档自述）**：`tests/` 附带约 **160 个单元测试**（覆盖数据模型、抽样引擎、导入导出、音效、主题、大屏文字渲染），`tools/ui_audit/` 提供 UI 巡检脚本（文档称 321 项）。
- **存储**：参与者 / 奖品 / 设置存 JSON（文本可直接编辑），活动与抽奖历史存 `data/lottery.db`（SQLite）；程序不向系统目录写数据，整个文件夹拷走即带走全部数据。
- **演示与素材**：`docs/demo/` 含 **desktop / admin / mobile** 三个静态演示目录，`docs/screenshots/` 附 **9 张**界面截图，`docs/paid/` 附商业交付方案。
- **许可**：Apache-2.0（见 [LICENSE](LICENSE)），第三方组件归属见 [NOTICE](NOTICE)。

## 为什么选它

- **为现场而设计**：主控与大屏双窗口分离，大屏无任何可点元素；F11 全屏、空格开抽、方向键切奖项，快捷键可在设置中改；揭晓牌子不会自动消失，留给主持人念名、合影的时间。
- **结果可复现、可解释**：抽样使用 Python `random`，种子默认取 `secrets.randbits(32)` 系统级熵源，也支持外部传入种子；当场公开种子后，可用同一套名单复跑验证顺序。
- **断网可用、离线分发**：PyInstaller 单文件夹打包，现场机器无需 Python、无需联网；数据全部保存在程序目录，U 盘拷走即可换电脑使用。
- **品牌可配置而非写死**：软件名、英文名、出品方、图标缺省字与自定义图片都在「设置 → 品牌」中修改，顶栏、大屏、封面预览、任务栏同步更新，无需重启。
- **工程化与可测试**：抽样引擎与动画渲染分离（先算结果再播动画），配套 pytest 与 UI 巡检；提供 `run.cmd` 一键启动、`tools/make_icon.py` 生成图标、`XinfeiLottery.spec` 打包配置。
- **合规边界清晰**：不提供「指定某人必中」开关，定向仅通过限定范围（部门 / 客户组 / 年资等）实现；明确提示抽奖式有奖销售的法律上限与正式摇号的适用边界。

## 界面预览

以下为仓库自带截图（`docs/screenshots/`），展示主控与大屏的真实界面：

| 明亮（默认） | 暗黑 |
| --- | --- |
| ![明亮主题](docs/screenshots/01_lottery.png) | ![暗黑主题](docs/screenshots/04_theme_xinfei.png) |

| 朱砂 | 青瓷 | 徽墨 |
| --- | --- | --- |
| ![朱砂](docs/screenshots/05_theme_cinnabar.png) | ![青瓷](docs/screenshots/06_theme_celadon.png) | ![徽墨](docs/screenshots/07_theme_ink.png) |

| 参与者名单 | 奖品管理 |
| --- | --- |
| ![参与者](docs/screenshots/02_participants.png) | ![奖品管理](docs/screenshots/03_prizes.png) |

| 大屏待抽 | 大屏滚动中 |
| --- | --- |
| ![大屏待抽](docs/screenshots/08_stage_idle.png) | ![大屏滚动中](docs/screenshots/09_stage_rolling.png) |

在线静态演示：[桌面演示（GitHub Pages）](https://itxinfei.github.io/itxinfei-lottery/demo/desktop/) · [Cloudflare 镜像](https://itxinfei-lottery.pages.dev/demo/desktop/)（访问码 `itxinfei`，`admin / 123456`；静态 mock 不连接真实抽奖逻辑）。

## 系统架构

程序为 **Python 桌面应用**，源码主包为 `app/`，根目录 `main.py` 调用 `app.main` 启动 PySide6 界面；按抽样引擎、数据模型、界面、音效、导入导出与本地存储等职责组织（具体模块以仓库 `app/` 目录为准）。

```text
itxinfei-lottery/
├── main.py                  统一启动入口（python main.py）
├── app/                     主程序包（app.main 启动 PySide6 桌面版）
├── legacy/                   旧版 tkinter 单文件实现（仅历史参考）
├── tests/                    pytest 单元测试（引擎 / 模型 / 导入导出 / 音效 / 主题等）
├── tools/                   make_icon.py 图标生成、ui_audit/ 界面巡检
├── data/                    运行数据（JSON 配置与 lottery.db，随程序目录携带）
├── assets/                   内置图标、音效等资源
├── docs/                     演示站、截图、Wiki、商业方案与品牌素材
├── prototypes/              原型与设计稿
├── XinfeiLottery.spec       PyInstaller 打包配置
├── requirements.txt         Python 依赖
├── run.cmd                  Windows 双击启动脚本
└── DESIGN.md / PRODUCT.md   设计与产品说明
```

- **计算与表现分离**：抽奖结果先由抽样引擎算出，再交给动画层滚动呈现；动画卡顿不会改变已确定的结果，连抽多轮不白屏。
- **本地存储**：参与者、奖品、设置以 JSON 保存（可手工编辑），活动与抽奖历史写入 SQLite（`data/lottery.db`）；程序不写系统目录。
- **可选依赖降级**：未安装 pygame 时音效静默禁用，抽奖主流程不受影响；音效文件可在设置中替换为自定义 WAV。
- **打包分发**：`XinfeiLottery.spec` 配合 PyInstaller 生成单文件夹产物；`tools/make_icon.py` 由源图生成 512 图标与 256 的 `app.ico`。
- **演示部署**：`docs/demo/` 为纯静态站，由 `.github/workflows/deploy-cf-pages.yml` 部署到 GitHub Pages / Cloudflare Pages。

## 技术栈

| 类别 | 选型（以 `requirements.txt` 与仓库文件为准） |
| --- | --- |
| 语言 | Python **3.10+** |
| 桌面 GUI | PySide6 **>=6.11**（Qt 6） |
| 数据校验 | pydantic **>=2.13** |
| 名单导入导出 | openpyxl **>=3.1**（Excel），CSV / TXT 标准库 |
| 音效（可选） | pygame **>=2.6**，缺失时静默降级 |
| 测试 | pytest **>=9.1**；`tools/ui_audit/` UI 巡检 |
| 存储 | JSON（配置 / 名单 / 奖品）+ SQLite（`data/lottery.db` 历史） |
| 打包 | PyInstaller（`XinfeiLottery.spec`，单文件夹） |
| 平台 | Windows / macOS / Linux（Linux 需 Qt 运行库） |
| 演示与部署 | 静态 mock 演示站、GitHub Pages + Cloudflare Pages |

> 本仓为 Python 桌面工程，不使用 Maven / Spring 技术栈；`.nvmrc` 仅用于文档站前端工具链，与桌面程序运行无关。

## 快速启动

### 1. 环境准备

- 安装 Python **3.10+**（Windows 建议勾选 Add to PATH）。
- 克隆仓库并创建虚拟环境：

```bash
git clone https://gitee.com/itxinfei/itxinfei-lottery.git
cd itxinfei-lottery

python -m venv .venv

# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

### 2. 启动桌面程序

以下三个入口等价，打开的是同一个 PySide6 桌面版：

```bash
python main.py        # 根目录入口
python -m app         # 包入口
python -m app.main    # 模块入口
```

Windows 上不想敲命令，可直接双击根目录的 `run.cmd`。若未激活虚拟环境就直接运行系统 Python，会报 `No module named 'PySide6'`，请先激活 `.venv` 或在对应解释器中安装依赖。

### 3. Linux 额外依赖

若 Linux 上报 Qt 平台插件加载失败（`xcb` 相关），Debian / Ubuntu 可安装：

```bash
sudo apt install libxcb-cursor0 libxkbcommon-x11-0
```

### 4. 运行测试与界面巡检

```bash
# 单元测试（项目文档称约 160 个用例）
pytest tests -q

# 界面巡检（自动起窗口按顺序点击，项目文档称 321 项）
python tools/ui_audit/run_all.py
```

### 5. 打包离线版本

使用 PyInstaller 按 `XinfeiLottery.spec` 打包为单文件夹产物，拷贝到现场机器即可双击运行，无需安装 Python、无需联网；也可直接从 [Releases](https://gitee.com/itxinfei/itxinfei-lottery/releases) 下载已构建的 Windows 版本。

### 6. 访问在线演示（无需本地环境）

打开 [GitHub Pages 演示站](https://itxinfei.github.io/itxinfei-lottery/) 或 [Cloudflare 镜像](https://itxinfei-lottery.pages.dev/)，输入访问码 `itxinfei`，使用 `admin / 123456` 查看静态演示；在线页面不连接真实抽奖逻辑。

## 文档与资源

- [项目官网（GitHub Pages）](https://itxinfei.github.io/itxinfei-lottery/) · [Cloudflare 镜像](https://itxinfei-lottery.pages.dev/)
- [docs/demo/](docs/demo/)：desktop / admin / mobile 静态演示站源码。
- [docs/screenshots/](docs/screenshots/)：9 张界面截图；[docs/wiki/](docs/wiki/)：使用与场景 Wiki。
- [docs/paid/](docs/paid/)：商业交付方案（Markdown / Word）。
- [PRODUCT.md](PRODUCT.md)：产品说明；[DESIGN.md](DESIGN.md)：设计与视觉约定。
- [README.en.md](README.en.md)：English README；[CHANGELOG.md](CHANGELOG.md)：版本变更。
- 仓库：[Gitee](https://gitee.com/itxinfei/itxinfei-lottery) · [GitHub](https://github.com/itxinfei/itxinfei-lottery) · [Releases](https://gitee.com/itxinfei/itxinfei-lottery/releases)。

- [模块与接口.md](docs/模块与接口.md)
- [api.html](docs/api.html)
- [doc.html](docs/doc.html)
- [02-部署与运维.md](docs/wiki/02-部署与运维.md)

## 边界与限制

- **定位是现场单机工具**：适合年会、答谢会、团建、门店互动等几十到几百人的活动；**不适合**需要审计留痕、多方监督、逐人核验的正式摇号（车牌、学位、保障房分配等），那类场景需要可复核流程与第三方见证。
- **不涉及现金博彩**：本程序用于线下活动抽奖 / 抽签，不提供概率赌博、现金投注或赔率功能；抽奖式有奖销售应遵守《中华人民共和国反不正当竞争法》关于最高奖金额（不得超过五万元）等规定。
- **没有「内定必中」开关**：软件不提供指定某人必中的功能；如需定向，应通过限定候选范围（部门、客户组、年资等）实现，既合规也贴合现场用法。
- **可复现不等于防篡改**：随机种子可当场公开并复现结果，但机制无法防止有人提前替换名单；名单固定、程序无后门、全程断网、结果可复现是技术保证，「信不信这台机器」还取决于现场流程与监督。
- **演示站为静态 mock**：在线 desktop / admin / mobile 页面仅展示界面与交互，不执行真实抽样、不读写本地数据；完整功能以本地桌面程序为准。
- **跨平台差异**：Windows 体验最完整（含 `run.cmd` 与预构建包）；macOS / Linux 需自行安装依赖与 Qt 运行库，部分音效 / 打包行为可能因环境不同而有差异。
- 生产或正式活动使用前，建议先在本机用真实名单完整彩排，并备份 `data/` 目录。

## 开源版与商业交付

- 本仓源码以 **Apache-2.0** 协议开源（见 [LICENSE](LICENSE)），可自由使用、修改与商用；第三方组件的许可归属见 [NOTICE](NOTICE)。
- 若需要在开源版基础上提供**定制开发、品牌替换、现场部署支持、打包分发或整体交付**，可参考商业方案：
  - [在线查看方案](docs/paid/商业交付说明-lottery.md)　·　[下载 Word 版](docs/paid/商业交付说明-lottery.docx)
  - 咨询与报价：[itxinfei@gmail.com](mailto:itxinfei@gmail.com)

## 授权与联系

- 开源协议：[Apache-2.0](LICENSE)；第三方归属：[NOTICE](NOTICE)。
- 作者：心飞为你飞（itxinfei）。
- 邮箱：[itxinfei@gmail.com](mailto:itxinfei@gmail.com)
- Gitee：[gitee.com/itxinfei](https://gitee.com/itxinfei) · GitHub：[github.com/itxinfei](https://github.com/itxinfei)
- 微信公众号「心飞为你飞」，扫码关注：

<p align="center">
  <img src="docs/心飞为你飞.jpg" alt="心飞为你飞 公众号二维码" width="160">
</p>

## 常见问题（FAQ）

**1. 双击运行提示 `No module named 'PySide6'`？**
说明当前 Python 解释器没有安装依赖。请先激活虚拟环境（`.venv\Scripts\activate`）再 `pip install -r requirements.txt`，或在对应解释器中安装；Windows 也可直接双击 `run.cmd`。

**2. Linux 启动报 Qt 平台插件 / `xcb` 错误？**
安装系统库 `libxcb-cursor0` 与 `libxkbcommon-x11-0`（Debian / Ubuntu），并确认使用带图形界面的桌面会话。

**3. 没有声音怎么办？**
音效依赖 pygame，未安装时程序会静默降级、抽奖照常运行；也可在「设置 → 音效」中替换自定义 WAV 或调整音量。

**4. 名单和抽奖数据存在哪里？**
参与者、奖品与设置保存在程序目录的 JSON 文件中，活动与抽奖历史写入 `data/lottery.db`（SQLite）；整个程序文件夹可拷贝到 U 盘，换电脑后数据随行。

**5. 如何换成自己的软件名和图标？**
在「设置 → 品牌」中修改软件名、英文名、出品方、图标缺省字，或选择自己的 PNG / ICO / SVG 图标，保存后顶栏、大屏、封面与任务栏同步更新；永久替换内置图标可替换 `app/resources/logo-source.png` 后运行 `python tools/make_icon.py`。

**6. 抽奖结果公平、可复现吗？**
抽样默认使用系统密码学熵源（`secrets.randbits(32)`），并支持外部种子；公开种子后可用同一套名单复跑验证顺序。程序没有「指定必中」开关，但无法防止名单被提前替换，正式活动建议配合现场监督与名单封存。

**7. 如何离线打包给现场使用？**
使用 PyInstaller 按 `XinfeiLottery.spec` 打包为单文件夹产物，或直接从 Releases 下载 Windows 版本；拷贝到现场机器后双击运行，无需 Python 与网络。

**8. 在线演示站怎么进？**
访问 [GitHub Pages](https://itxinfei.github.io/itxinfei-lottery/) 或 [Cloudflare 镜像](https://itxinfei-lottery.pages.dev/)，输入访问码 `itxinfei`，使用 `admin / 123456` 查看静态演示；在线页面不执行真实抽奖。

## 参与贡献

欢迎提交 Issue 与 Pull Request。提交前请阅读：

- [CONTRIBUTING.md](CONTRIBUTING.md)：贡献流程与提交规范；
- [SECURITY.md](SECURITY.md)：安全问题披露方式；
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)：社区行为约定；
- [CHANGELOG.md](CHANGELOG.md)：版本变更记录；
- [AGENTS.md](AGENTS.md)：仓库结构与协作约定。

所有仓库主分支统一为 `master`；提交邮箱使用 `itxinfei@gmail.com`。提交前请确保 `pytest tests -q` 通过，并避免提交 `.venv/`、`build/`、`dist/`、`__pycache__/` 等构建与缓存产物。