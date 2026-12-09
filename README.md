# WeAppDev Plugins

个人自用的 [WeAppDev](https://weappdev.top/)（Plugin SDK v2）小程序插件仓库，所有单文件 HTML 插件均支持在 WeAppDev 中通过远程 URL 一键安装。

## 安装方式

1. 复制下方对应插件的 **GitHub Raw** 或 **jsDelivr 加速** 链接；
2. 打开 WeAppDev -> 插件管理 -> **远程 URL 安装**，粘贴链接并启用；
3. 关闭并重新打开目标小程序即可在悬浮球中看到插件。

---

## 插件列表

| 插件名称 | 包名 | 版本 | 适用范围 | 简介 |
| --- | --- | --- | --- | --- |
| **系统模拟定位桥接** | `sys-mock-loc` | `1.2.0` | 所有小程序 (`*`) | 实时读取安卓自带「模拟位置信息应用」的动态坐标与速度并同步到小程序，支持 0.2s~3s 刷新与地图偏移修正 |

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

**主要功能**：
* 实时桥接 Android `LocationManager`，让小程序跟随安卓系统模拟位置应用动态移动；
* 提供 `0.2秒` ~ `3.0秒` 6 档一键刷新频率；
* 后台自动补算移动速度（避免跑步类小程序因 `speed <= 0` 丢弃轨迹点）；
* 提供「修正地图偏移」开关，一键切换 WGS-84 -> GCJ-02 纠偏。

---

## 目录规范

```text
weappdev-plugins/
├── README.md
└── plugins/
    └── <plugin-package>.html   # 单文件 HTML 插件（SDK v2）
```
