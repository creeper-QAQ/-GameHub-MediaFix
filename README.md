# GameHub MediaFix v0.3

安卓版盖世游戏（GameHub）Wine / Proton 视频解码实验性修复工具，针对《酒鬼女神的酒诡》角色消失问题。

## 测试状态

- v0.2 核心修复已由作者在 proton11.0-arm64x / Fex_20260913 环境实测成功。
- v0.3 保留核心修复，改为自动提取当前容器的 version.dll；安装器尚未经过安卓真机测试，不保证全机型兼容。
- 非官方补丁，未签名。

## 安装

1. 退出游戏，关闭“跳过音视频解码”。
2. 在盖世中进入目标游戏设置 → 容器 → 运行程序，选择 GameHub_MediaFix_v0.3.exe。
3. 如未自动找到游戏，选择 PUKEY_GODDESS_SHOT_TRICK-Win64-Shipping.exe，确认安装。
4. 正常启动游戏。再次运行安装器并确认可卸载。旧版用户须先用旧版安装器卸载。

目前仓库尚未上传二进制发布文件，请勿将此页面视为完整发布。

## 原理

尝试绕过 Media Foundation H.264 解码器的部分 D3D 视频处理路径。安装器使用玩家自己的容器 DLL，不替换系统 DLL，不修改游戏 EXE 或 APK。

## 反馈

请提供手机型号、处理器、盖世版本、Proton 版本、CPU 转译器及游戏目录下的 gamehub-media-fix.log（分享前检查是否含个人信息）。

## 技术参考

- https://github.com/makabaka1880/ue5-media-wine-fix
- https://github.com/MathiasKowoll/MacGameFix

独立实验实现，非上述项目官方发行版。
