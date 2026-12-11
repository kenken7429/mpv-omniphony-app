# mpv-omniphony（统一版）下载

本仓库**只公开构建产物和这份说明**：一个可直接使用的 `mpv-omniphony.app`，不包含任何源代码。
构建在其他私有仓库中完成，源码不在此发布。

## 它是什么

一个承载完整本地定制的 mpv 播放器：

- CM29 / Dolby Vision 创意调参（L2/L3/L5/L6/L8/L9/L10/L11/L254、ms_weight、六色向量）
- CB1 专家三参数 tone shape（highlight / shadow / mid，默认中性）
- Studio 输出色彩管理：目标色域 / 传递函数 / 色彩提示 + 4 预设（跟随片源、Mac 广色域屏、外接 HDR/LLDV、外接 SDR）
- 动态色调映射响应（自动 / 固定 alpha，突变场景自适应加速跟随）
- Studio 调参后端：曲线图、Simulate peak、Video Analyzer（亮度直方图 / 波形 / 高光阴影溢出统计 / 黑边自动排除）
- 内置完整配置：25 个 Lua 脚本、script-opts、字体、shader
- liborender 空间音频 + Dolby/DTS/IAMF 三座桥接库
- BD-J / ISO / BDMV 播放支持（内置 libbluray 与 JRE）
- MoltenVK / Vulkan-on-Metal，自包含，无需 Homebrew

本机与分发版功能完全一致：一个 app，唯一 mpv 核心。

## 下载

到 [Releases](https://github.com/kenken7429/mpv-omniphony-app/releases) 下载最新版的：

- `mpv-omniphony-<版本>-macos-arm64.zip`
- `SHA256SUMS.txt`

适用：Apple Silicon Mac，macOS 13+。

## 安装

1. 解压，把 `mpv-omniphony.app` 移到 `/Applications`。
2. 首次打开：右键点击 → 打开；或先执行：
   ```sh
   xattr -dr com.apple.quarantine /Applications/mpv-omniphony.app
   ```
   app 为 ad-hoc 签名，未做 Apple 公证。
3. 需要设为默认播放器时，双击发布包里的 `set-file-associations.command`（自动查找 app，无需改路径）；
   或在 Finder 右键文件 → 打开方式 → 选 `mpv-omniphony`，点“全部更改”。

## 使用

- 直接双击视频 / 拖到 app 图标 / `open -a mpv-omniphony 文件`
- `Ctrl+9` 打开 Studio 调参面板（浏览器打开本地 8765 端口）
- `Ctrl+D` 打开 CM29 诊断面板
- BD-J 正片：ISO/BDMV 拖入 app 即可

## 校验

下载后可执行：

```sh
shasum -a 256 mpv-omniphony-*.zip
# 与 SHA256SUMS.txt 对照
```

## 源码与许可

本仓库不提供源码。发布物包含 GPL 许可组件（mpv、FFmpeg 等）；
按相应许可证，对应源码可向维护者索取。第三方组件许可见 app 内 `THIRD-PARTY-NOTICES`（如有）。
