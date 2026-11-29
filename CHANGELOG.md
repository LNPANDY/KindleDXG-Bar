# Changelog

## v1.2.8 (2026-11-30)

- 新增：**jffs 空间守护**（并入 `usb-guard.sh`，每 2 分钟巡检时顺带检查）
  - 使用率 ≥ 85% 时自动清理 `/jffs/.sys/WebHistory/WebHistory.db`（网页历史，最无害）
  - 仍不够则再清 `/jffs/.sys/TrafficAnalyzer/TrafficAnalyzer.db`（流量统计）
  - 降到「告警线 − 10%」即停手；`nt_center.db`（通知中心）**不自动删** —— 有进程持有句柄且会丢通知，留人工决定
  - 正常区间零写入（只在跨阈值时写一次 dbus `kindledash_jffs`），不磨损 nvram
  - 阈值可用 `USBGUARD_JFFS_WARN` 覆盖
- 插件页『运行环境 → U 盘守护』新增一行 `JFFS 空间：OK 47% / WARN 92% (清理 xxKB)`
- 背景：本机 jffs 仅 47MB，实测被 TrafficAnalyzer(14.6MB) + nt_center(12.6MB) + WebHistory(3.6MB) 写满到 100%，
  导致 `authorized_keys` 被截断成 0 字节（SSH 公钥登录失效）、配置与 cron 写入失败
- 插件版本号 1.2.8


## v1.2.7 (2026-11-19)

- 修复：**选了大字版却渲染成小字版** —— 根因是 `kindledash_config.sh` 的依赖兜底段写成
  `[ -s /opt/x ] || [ -s app/x ] && cp -f app/x /opt/x`，shell 按 `(A || B) && C` 结合，
  只要文件存在就**无条件覆盖**。于是每次"环境自检 / 保存并应用"都用插件目录
  `kindledash_app/` 里的旧版程序盖掉 `/opt` 的新版（实测被盖回 10-27 的版本，
  不认 `ui.layout`，所以配置里明明是 `large`，渲染出来仍是小字版）
  → 改为 `[ -s /opt/x ] || { [ -s app/x ] && cp ...; }`，只在 `/opt` 缺文件时才补
- 修复：插件目录 `kindledash_app/` 里的 `dashboard.py` / `run.sh` / `push.sh` 长期停留在旧版
  （v1.2.4~v1.2.6 只热更了 `/opt` 与 `/koolshare/scripts`，没同步这个"安装源"）→ 已全部补齐，
  并把 `usb-guard.sh` 一并纳入
- 影响面：旧版 `run.sh` 缺 `unset LD_LIBRARY_PATH`，cron 环境下 Entware python 会因
  `GLIBC_2.27 not found` 崩溃，导致整轮渲染失败（插件的"选版式没反应"往往还叠加了这一层）
- 插件版本号 1.2.7


## v1.2.6 (2026-11-05)

- 修复：`kindle-dash-start.sh` 在 `/jffs` 上的守护脚本丢失时，回退路径写成了 `/opt/kindle-dash/router/usb-guard.sh`（该目录并不存在，插件把 `scripts/app/*` 直接铺到 `/opt/kindle-dash`）→ 改为 `/opt/kindle-dash/usb-guard.sh`，开机自愈才真正生效
- 改进：`install.sh` 除把 `usb-guard.sh` 装到 `/jffs/scripts/`，同时保留一份在 `/opt/kindle-dash/`，作为启动脚本的回填源
- 整理：`router/kindle-dash-start.sh` 与插件内副本 `koolshare/kindledash/scripts/app/kindle-dash-start.sh` 保持逐字节一致（此前插件副本缺 U 盘守护注册段）
- 文档：README 首页改为**两套版式方案对照**（方案A 原版 / 方案B 大字），补充 `/jffs` 侧部署布局与 `usb-guard.sh` 说明；移除已过时的 `preview_landscape.png` / `preview_portrait.png`
- 插件版本号 1.2.6


## v1.2.5 (2026-11-05)

- 新增：**U 盘健康守护** `usb-guard.sh`（常驻 `/jffs/scripts/`，cron 每 2 分钟）
  - 检测：块设备是否还在 / 挂载点是否还挂着 / 文件系统是否变只读
  - 恢复分级：`remount,rw` → 卸载 + `e2fsck -y`（240s 超时）→ 重新挂载；设备消失时只做 SCSI rescan + mdev 软重扫
  - **不做 USB 端口硬件复位**：开发实测 `authorized 0/1` 复位会让整机重启（路由器断网 20~40 秒），代价远大于收益；掉盘到需要硬件复位的程度时，正确做法是提示用户重新插拔
  - 恢复后自动收尾：重新 `bind /tmp/opt`、补启 crond、重注册 cron、配置 usb0、补推一屏
  - 顺带体检"盘好但环境坏"：`/opt` 绑定丢失、crond 不在、cron 任务丢失都会自动修
- 安全设计：脚本不放在 U 盘（盘崩也要能执行）、只依赖固件 busybox + `/usr/sbin/e2fsck`、单实例锁防并发、fsck 15 分钟节流防连环跑、umount 前清占用进程、umount 失败则放弃 fsck 以免损坏文件系统
- 可写检测改为"读挂载选项为主 + 每 30 分钟真写一次"，避免 7×24 每 2 分钟写 U 盘磨损闪存
- 插件页『运行环境』新增「U 盘守护」：显示 `OK / FIXED:mount|fsck|env / DOWN` 状态与『立即检测』按钮（`kindledash_config.sh usbguard`）
- 日志 `/jffs/kindle-dash-usb.log`（>200KB 自动截尾）；状态写 dbus `kindledash_usbguard`，仅在状态变化时写，避免频繁磨损 nvram
- install/uninstall 一并部署与清理守护脚本；插件版本号 1.2.5


## v1.2.4 (2026-11-05)

- 新增：**两套版式方案，路由器后台一键切换**（`ui.layout`）
  - **方案A · 原版（`classic`）**：每币两行（币名+曲线+价格 / 全称+涨跌幅）、保留模块标题与源名、右栏按内容需求分配 —— 即 v1.2.3 的版式，信息量最大
  - **方案B · 大字（`large`）**：每币压成一行、去掉所有模块标题、新闻与热榜之间只留一条细线、右栏按 55/45 权重分配、字号优先（`pick_font_fill`）—— 适合 Kindle 放得较远
  - 插件页『基本设置』新增「版式方案」下拉框；`kindledash_layout` → `config.json` 的 `ui.layout` 全程贯通，两套方案的条目/字号参数各自独立互不覆盖
- 方案A 固定按原版字号渲染（忽略 `ui.font_scale`），避免切回原版时被大字参数撑变形
- 首次切到方案B 且 `ui` 为空时，自动写入一组远距离阅读默认值（`font_scale=1.4, max_coins=5, max_fastnews=2, max_hot=4, news_lines=3`）
- 新增 CLI：`--layout classic|large`
- 插件版本号 1.2.4

## v1.2.3 (2026-10-27)

- 修复：**定时刷新静默失效** —— 实测本机梅林固件开机后 `crond` 不在运行，cron 任务虽注册（`cru l` 可见）却无进程消费，插件页"每 5 分钟刷新"完全不生效。现于自启脚本与插件保存逻辑中加入 **crond 存活守护**（未运行则补启 `crond -b -l 8`），每次开机/保存配置均自愈
- 已实测：crond 启动后 `*/5` 任务按整 5 分钟边界自动渲染推送

## v1.2.2 (2026-10-27)

- 修复：快讯/热榜标题**无意义省略号** —— 原逻辑在两行能完整装下时也无条件砍掉末字再加 `…`；现在只有真正超出可显示行数才截断，截断时逐字收缩后再补省略号，不浪费字数
- 优化：加密货币行情行二次对齐重构 —— 币名与价格改**基线对齐**（字号不同底边也齐）；曲线起点按最宽币名自适应并全行统一（不再写死 110px 导致 BTC 前空一截、LINK 后快贴住）；曲线终点与价格列间距统一 30px；灰名行/涨跌幅与分隔线留足间距不再贴死
- 兼容：路由器旧版 Pillow 无 `FreeTypeFont.ascent`，改用 `getmetrics()` 取字体度量

## v1.2.1 (2026-10-27)

- 新增：插件配置**导入/导出**（配置备份区，base64 文本一键迁出到任意设备/新装插件）
- 新增：快讯**渠道轮播**（RSS 源，`fastnews.rotate`）：每次刷新从上次消费的下一个渠道开始；某渠道新词条（近期未展示）不足以凑满条数就轮到下一个；凑满即停；全部轮完仍不足用最新内容兜底补齐。轮播进度与已展示历史（防重复，最近 80 条）持久化在缓存
- 优化：热榜不再显示热度数值，标题全宽显示，行高足够时自动折两行（显示更多文字）；列名（源名）画入矩形内部，修复与上方模块重叠
- 优化：加密货币行情行对齐重构——价格列按所有行最大宽度统一预留，24h 曲线右端点各行严格垂直对齐；修复 demo 数据曲线键名不一致导致曲线不显示
- 页脚快讯来源在轮播模式下显示实际用到的渠道名

## v1.2.0 (2026-10-27)

- 新增：插件页『运行环境』面板 —— **环境自检**（Entware / Python / Pillow / 字体 / 程序文件 / 定时任务 / Kindle 连通 / 外网数据源，8 项体检）+ **一键安装依赖**（Entware→Python3→Pillow→中文字体→开机脚本→cron 全自动，幂等可重复执行）
- 渲染程序、默认配置、开机自启脚本全部随插件打包：装完插件本体即就绪，无需 SSH 手工部署
- 中文字体（思源黑体简体）从项目 Release 自动下载（含 gh-proxy 镜像回退），33MB 不占插件包
- 唯一保留的手动步骤：U 盘一次性格式化为 ext2/3/4（破坏性操作，不代做；amtm 或 USB 应用插件均可完成），完成后点『一键安装依赖』即可
- koolshare 插件版本号 1.2.0

## v1.1.2 (2026-10-27)

- 修复：自定义币种被渲染器内置币池静默过滤（`_normalize_cfg` 遗留校验与配置生成层不一致），现只做格式清理

## v1.1.1 (2026-10-27)

- 新增：按币种指定行情来源 `crypto.pair_sources`（如 `{"PEPE": "gate"}`），渲染时按源分组批量拉取，某组失败自动换源兜底
- 24h 曲线按每个币自己的来源取 K 线（Binance klines / Gate candlesticks / CoinGecko market_chart）

## v1.1.0 (2026-10-26)

- 横版渲染（内容旋转 90° 适配竖屏 framebuffer）
- 模块显示顺序可配置（`modules` 数组）
- 行情三源：Binance（官方镜像 `data-api.binance.vision`，国内直连）/ CoinGecko / Gate.io，多域名自动探测
- 快讯五源：新浪 7×24 / 华尔街见闻 / 金十 / 东方财富 / RSS 聚合池
- 热榜六源：微博 / 头条 / 知乎(v2) / B站 / 百度 / 抖音，双栏并排
- koolshare 软件中心插件：网页配置全部参数，交易对一键检测（三源实测 ✓/✗），手动添加代币代码

## v1.0.0 (2026-10-26)

- 首个可用版本
- 路由器（Asuswrt-Merlin / OpenWrt / Raspberry Pi）全自主：抓数据 → Pillow 渲染 824×1200 灰度图 → `eips` 刷屏
- 传输方案：路由器临时 HTTP 服务 + Kindle busybox wget 拉取 + 远端 md5 校验（规避 dropbear dbclient 管道丢首个 4096 字节缓冲的缺陷）
- 三层自愈：usb0 重枚举 / Kindle 重启 kiosk 恢复 / 数据源故障换源 + 离线缓存兜底
- 内容逐字节去重，无变化跳过刷屏
