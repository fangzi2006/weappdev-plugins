# WeAppDev Plugins

个人自用的 [WeAppDev](https://weappdev.top/)（Plugin SDK v2）小程序插件仓库，所有单文件 HTML 插件均支持在 WeAppDev 中通过远程 URL 一键安装。

## 安装方式

1. 复制下方对应插件的 **GitHub Raw**、**jsDelivr 加速** 或 **gh-proxy 镜像** 链接；
2. 打开 WeAppDev -> 插件管理 -> **远程 URL 安装**，粘贴链接并启用；
3. 关闭并重新打开目标小程序即可在悬浮球中看到插件。

---

## 插件列表

| 插件名称 | 包名 | 版本 | 适用范围 | 简介 |
| --- | --- | --- | --- | --- |
| **系统模拟定位桥接** | `sys-mock-loc` | `1.2.0` | 所有小程序 (`*`) | 实时读取安卓自带「模拟位置信息应用」的动态坐标与速度并同步到小程序，支持 0.2s~3s 刷新与地图偏移修正 |
| **虚拟定位跑步** | `mock-run` | `1.4.0` | 所有小程序 (`*`) | 腾讯地图点击沿道路自动规划跑步路线，支持开机即用虚拟定位、统一 1~8 m/s 精准墙钟配速、常用路线保存与复用、实时平滑循环跑与独立设置页 |
| **青科校园跑·旧版（爱跑步Run）** | `qust-run` | `1.5.2` | 爱跑步Run（旧版） | 适配旧版「爱跑步Run」小程序的校园跑辅助插件：实时同步打卡点与解锁状态，支持沿道路规划、常用路线保存与一键复用、循环跑与自动控速，达标后经服务端确认有效自动提交成绩 |
| **青科校园跑·新版（爱体育跑步）** | `qust-run-aio` | `1.3.0` | 爱体育跑步（新版） | 适配新版「爱体育跑步」小程序的校园跑辅助插件：自动同步服务端运动有效规则与引导打卡序列，支持常用路线保存与复用、沿路顺序打卡补距、自动控速与达标自动上传，并内置影子 runId 隔离、步数校验绕过与轨迹/日志一致性优化 |

---

## 远程安装链接

### 1. 系统模拟定位桥接 (`sys-mock-loc` v1.2.0)

* **源码文件**：[`plugins/sys-mock-loc.html`](./plugins/sys-mock-loc.html)
* **GitHub Raw 直链**：
  ```text
  https://raw.githubusercontent.com/fangzi2006/weappdev-plugins/main/plugins/sys-mock-loc.html
  ```
* **jsDelivr 加速直链**（国内网络推荐）：
  ```text
  https://cdn.jsdelivr.net/gh/fangzi2006/weappdev-plugins@main/plugins/sys-mock-loc.html
  ```
* **gh-proxy 镜像加速**（jsDelivr 不可用时备用）：
  ```text
  https://v4.gh-proxy.org/https://raw.githubusercontent.com/fangzi2006/weappdev-plugins/main/plugins/sys-mock-loc.html
  ```

**主要功能**：
* 实时桥接 Android `LocationManager`，让小程序跟随安卓系统模拟位置应用动态移动；
* 提供 `0.2秒` ~ `3.0秒` 6 档一键刷新频率；
* 后台自动补算移动速度（避免跑步类小程序因 `speed <= 0` 丢弃轨迹点）；
* 提供「修正地图偏移」开关，一键切换 WGS-84 -> GCJ-02 纠偏。

### 2. 虚拟定位跑步 (`mock-run` v1.4.0)

* **源码文件**：[`plugins/mock-run.html`](./plugins/mock-run.html)
* **GitHub Raw 直链**：
  ```text
  https://raw.githubusercontent.com/fangzi2006/weappdev-plugins/main/plugins/mock-run.html
  ```
* **jsDelivr 加速直链**（国内网络推荐）：
  ```text
  https://cdn.jsdelivr.net/gh/fangzi2006/weappdev-plugins@main/plugins/mock-run.html
  ```
* **gh-proxy 镜像加速**（jsDelivr 不可用时备用）：
  ```text
  https://v4.gh-proxy.org/https://raw.githubusercontent.com/fangzi2006/weappdev-plugins/main/plugins/mock-run.html
  ```

**主要功能**：
* **腾讯地图同源底图**（免 Key，与微信小程序 GCJ-02 坐标系 100% 对齐，支持腾讯标准 / 高德备用一键切换）；
* **点击沿道路自动规划跑步**：零 Key 直连 OSRM 步行路网（FOSSGIS + Demo 双节点容错 + `nearest` 道路吸附 + 直线兜底）；
* **沿道路 / 直线追加下一点 + 实时平滑循环跑**：支持「+ 沿路加下一点」、「+ 直线加下一点」、一键「撤销点」与「清空点」；开启「循环」且满 3 个点后立即实时生成平滑闭环路线（第 1 圈起即生效）；
* **配速 / 速度双单位切换**：默认显示跑步配速（如 `6'00"/km`、`5'00"/km`），一键切换 `m/s`，支持 4 档预设 + 滑块精细调节与拟真微抖动；
* **极速显隐悬浮球**：挂载于 `document.documentElement` 并由 `pageSwitch` 生命周期事件瞬时驱动，单击一键显隐插件面板并带运行状态指示灯。

### 3. 青科校园跑·旧版（爱跑步Run） (`qust-run` v1.5.2)

* **源码文件**：[`plugins/qust-run.html`](./plugins/qust-run.html)
* **GitHub Raw 直链**：
  ```text
  https://raw.githubusercontent.com/fangzi2006/weappdev-plugins/main/plugins/qust-run.html
  ```
* **jsDelivr 加速直链**（国内网络推荐）：
  ```text
  https://cdn.jsdelivr.net/gh/fangzi2006/weappdev-plugins@main/plugins/qust-run.html
  ```
* **gh-proxy 镜像加速**（jsDelivr 不可用时备用）：
  ```text
  https://v4.gh-proxy.org/https://raw.githubusercontent.com/fangzi2006/weappdev-plugins/main/plugins/qust-run.html
  ```

**主要功能**：
* 继承 `mock-run` v1.4.0 全部能力（开机即用虚拟定位、统一 `1~8 m/s` 精准墙钟配速、常用路线保存与一键复用、腾讯地图、沿道路/直线加点、实时平滑循环跑、独立设置页与悬浮球显隐）；
* **常用路线保存与复用**：在地图规划好任意路线（含循环闭环）后，可在设置页命名保存（最多 20 条），下次一键「开跑」直接复用；
* **实时跑步数据同步**：主界面顶部直接同步显示小程序的 **距离 (`LC`)**、**运动时长 (`JS`)** 与 **平均配速 (`SD`)**；
* **服务端确认有效自动提交**：达标后自动停止并调用小程序 `handleEndRun` -> `/system/runningCycle/confirmData` 服务端校验，通过底层 `wx.showModal` + `$postEntry` 双重拦截精准识别服务端返回码：**仅当服务端返回 `code == 200`（本次有效）时**自动确认「提交数据」完成 `finishRun`；若服务端返回 `601`（无效），保留原弹窗与原因提示，绝不误交；
* **打卡点实时同步与三态区分**：直接读取小程序 `pages/startRun/startRun` 的 `tenantList` 业务数据（不依赖 `iconPath`），自动同步到插件地图并跟随刷新：
  * 🟢 **已打卡**：绿色 `✓` 标记
  * 🟠 **已解锁（当前目标）**：橙色脉冲序号标记 + 真实打卡半径虚线圈（读取 `runRange.minParams`）
  * ⚪ **未解锁**：灰蓝色序号标记
* **点击打卡点即可规划**：点击地图上的任意打卡点直接弹出操作栏（沿道路跑 / + 沿路加下一点 / + 直线加下一点 / 瞬移），点击顶部当前打卡点名称可一键居中定位。

### 4. 青科校园跑·新版（爱体育跑步） (`qust-run-aio` v1.3.0)

* **源码文件**：[`plugins/qust-run-aio.html`](./plugins/qust-run-aio.html)
* **GitHub Raw 直链**：
  ```text
  https://raw.githubusercontent.com/fangzi2006/weappdev-plugins/main/plugins/qust-run-aio.html
  ```
* **jsDelivr 加速直链**（国内网络推荐）：
  ```text
  https://cdn.jsdelivr.net/gh/fangzi2006/weappdev-plugins@main/plugins/qust-run-aio.html
  ```
* **gh-proxy 镜像加速**（jsDelivr 不可用时备用）：
  ```text
  https://v4.gh-proxy.org/https://raw.githubusercontent.com/fangzi2006/weappdev-plugins/main/plugins/qust-run-aio.html
  ```

**主要功能**：
* 完整复刻旧版 `qust-run` 的界面与交互（腾讯 / 高德底图切换、点选菜单与连点模式、沿道路 / 直线加下一点、常用路线保存与复用、循环跑、拟真微抖动、悬浮球显隐、独立设置页）；
* **按新版「爱体育跑步」重新设计运行逻辑**（不再沿用旧版 `qust-run` 的 `tenantList` / `handleDaka` / `confirmData` 等旧站语义）：
  * **自动读取服务端「运动有效」规则**：插件后台直接请求公开接口 `GET https://run.aioffice.beer/api/system-params`（同时以小程序 `globalData.systemParams` 作为备用来源，并缓存上次结果），按小程序 `utils/valid.js` 的同一口径解析并实时展示在设置页，无需手动修改任何阈值：
    * 当前实测：`有效距离 > 2 km`、`打卡数量 > 3 次`（规则为严格大于，即**至少打满 4 个打卡点**）、`有效配速 3 ~ 9 分/km`；
    * 规则每 60 秒自动刷新一次，设置页提供「刷新规则」按钮可立即重拉；规则未启用时对应项自动显示「不限制」；
  * **引导打卡序列同步**：读取 `pages/running/running` 的 `guidedSeq` / `seqIndex` / `checkIns` 与真实打卡半径（`checkinRange`），地图按 **已打卡 / 当前目标（含半径虚线圈）/ 未解锁** 三态展示；引导模式严格按序列下标判定进度（同一 `pointId` 可能在序列中重复出现）；
  * **自动开跑**：直接调用小程序 `startRun()`（新版无 3 秒倒计时），等待 `running` 状态与引导序列下发后，沿道路依次前往当前目标打卡点；打卡达标但距离未达标时，自动沿同组打卡点闭环补刷距离；
  * **自动控速**：严格按服务端「有效配速」区间自动调速，避免平均配速过快或过慢；
  * **达标自动提交**：本地判定与小程序服务端规则完全一致（全部达标才触发），调用 `finishRun()` 进入 `pages/finish`，再调用该页 `onUpload()` 走小程序正式上传链路 `POST /api/runs`，通过逻辑层 `wx.request` Hook 捕获服务端返回码，仅 `code === 0` 视为提交成功（含重复提交复用提示），失败保留服务端原因、不误报；「手动结束并提交」走同一链路。

**反作弊与校验优化（设置页「反作弊与校验优化」卡片，逐项开关）**：
* **反作弊总开关**：统一控制下列所有优化；关闭后全部按小程序原生逻辑上报。
* **影子 runId 隔离（v1.3.0 新增，默认开）**：
  * **ID 语义**：原生 `clientRunId = cr_<毫秒时间36进制><随机6位>`（`pages/running/running.js` 的 `g()`），开跑时 `_werunRunId = clientRunId`，随后 `/api/werun/start`、结束 `/api/werun`（`{runId, startSteps, code, encryptedData, iv}`）与 `/api/runs`（`clientRunId`）全部共用同一 ID。
  * **原方案风险（假设服务端按 ID 关联记录）**：同一 runId 下既有 `/api/werun/start` 存入的真实起始步数 `E0`，又有结束请求里被改写的 `startSteps = E − T`，服务端可轻易比对出不一致（`source: "client_start"` 且 `startSteps ≠ 已存起始值`）；同时探测调用会留下带固定前缀的孤立起始记录。
  * **隔离方案**：
    * 开跑 `/api/werun/start` 拦截时生成一个新的原生格式随机 ID 作为**影子 ID**，写入页面 `clientRunId` / `_werunRunId`，后续 `_buildLastRun`、日志、上传队列与 `/api/runs` 全部自然使用影子 ID；`/api/werun/start` 请求仍保持原生 ID 发往服务端（只在服务端留下一条类似"开了没跑"的孤立起始记录，原生放弃跑步也会产生）。
    * 结束 `/api/werun` 时强制 `runId = 影子 ID`；探测当前步数用一次新的随机 `cr_` ID（不再有固定前缀），把 `startSteps` 改写为 `探测总步数 − T`（允许为负，实测服务端对 `-50 / -3000 / -99999` 均 `code=0` 并正常返回 `delta = end − start`）。
    * 服务端在影子 ID 名下只会看到 `finish(start = E−T, end = E, delta = T, source = client_start)` 与 `runs(stepsReal = steps = T, stepsSource = werun)`，两者互相自洽，且不存在与影子 ID 矛盾的起始记录；`/api/client-logs` 中仍带原 ID 的日志（心跳 / 全链路日志 / 详情 JSON）会同步重命名为影子 ID 后再走日志过滤。
    * 探测失败时若已记录开跑步数 `E0`，退化为 `startSteps = E0 − T`（静止虚拟跑下 delta ≈ T）。
    * 关闭该开关则完全恢复原生 `clientRunId` 流程。
* **步数校验绕过**（针对小程序 `wx.getWeRunData` + `/api/werun` 链路，两种方式互斥可选）：
  * **修改起始步数（推荐，配合影子 runId）**：实测服务端 `/api/werun` 信任客户端提交的 `startSteps`（返回 `source: "client_start"`，且不做非负或范围校验）。结束跑步时在 Hook 内用一次 `wx.login` + `wx.getWeRunData` 调 `/api/werun/start` 探测当前微信运动总步数 `end`，按「上报 points 过滤后距离 / 步长(0.8m) × 0.97~1.03 抖动」算出目标步数 `T`（与客户端 `stepsSim` / 服务端复算 `stepsSim` 同口径），再把 `/api/werun` 请求的 `startSteps` 改写为 `end − T`（不再截断为 0，`T > end` 时为负，服务端按差值正常算出 `delta ≈ T`），服务端按 `client_start` 自行算出 `delta = T`；小程序端 `stepsReal = steps = T`、`stepsSource = "werun"`，服务端记录与客户端上报一致。
  * **修改增长步数（备用）**：不改请求，直接改写 `/api/werun` 返回的 `delta` 为 `T`（并同步 `start = end − T`）。注意：服务端 werun 记录仍是原生 `delta`（静止时 ≈ 0），若服务端按 runId 对账 `stepsReal` 与 werun 记录可能不一致，建议优先使用方式一。
  * 两种方式解决手机静止虚拟跑时原生微信运动 `delta ≈ 0` 导致退回 `stepsSource: "estimate"` 的问题，使步数口径为真实微信运动来源且与距离匹配。
* **净化原始轨迹点（rawPoints）**：上报 `/api/runs` 前把 `rawPoints` 替换为已通过小程序 `15 m/s` 速度过滤的 `points`，去掉瞬移/漂移点，避免服务端按 rawPoints 复算距离时触发 `distanceMismatch` 或 GPS 异常标记。
* **距离一致性校正**：按上报 `points` 重算 `distanceMeters` / `avgPaceSecPerKm` / `stepsSim` 并回填（与小程序 `utils/geo.js cleanPoints` 同口径复算），使服务端复算距离与上报值一致（实测服务端返回 `distanceMismatch: false`）；开启后有效判定同步按净化后距离与配速校验，避免重算后跌破有效阈值。
* **屏蔽异常客户端日志**：拦截 `/api/client-logs`，过滤「定位采样过稀 / 定位密度过低 / 轮询降级 / 定位看门狗 / 对账空序列 / 微信运动失败」等失败或风控相关事件：单条事件直接丢弃并伪造成功响应（本地队列正常出队），`session_chain` 全链路日志剔除失败事件后重算计数再上报。
* 设置页状态栏实时展示本次优化结果（起始步数 / delta 改写数值与服务端 source、影子 runId、rawPoints 与距离配速校正前后值）。

---

## 目录规范

```text
weappdev-plugins/
├── README.md
└── plugins/
    └── <plugin-package>.html   # 单文件 HTML 插件（SDK v2）
```

