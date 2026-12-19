# 赤红矩阵 V39 — 安卓 / 电脑版

- `www/index.html`：游戏本体（所有版本共用）。
- `electron.js`：电脑版入口。
- `android/`：安卓工程（Capacitor 生成）。
- `.github/workflows/build.yml`：云端自动构建 APK 和 Windows 安装包。

## 下载安装包
1. 把整个项目上传到 GitHub 仓库（网页上直接拖拽即可）。
2. 进入仓库的 **Actions** 页面，选择最新的一次运行（Build packages）。
3. 在页面底部 **Artifacts** 下载：
   - `赤红矩阵-安卓APK`：里面是 `app-debug.apk`，传到手机安装（需允许未知来源）。
   - `赤红矩阵-Windows安装包`：里面是 `.exe` 安装程序。

## 存档
存档只保存在每台设备本机。卸载应用会删除该设备上的存档，建议定期用"导出存档"备份。

## 以后更新
每次更新都必须保持 `appId`（com.crimsonmatrix.v39）不变。安卓还要用同一个签名密钥，否则系统会视为新应用，无法覆盖安装。
