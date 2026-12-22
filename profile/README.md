# SindreLab · Sindre 工作室

我们开发三维几何算法和跨平台工具，把项目里反复用到的代码整理成 Python、C++ 和 TypeScript 库。

**快速开始**　[查看几何算法示例](https://github.com/SindreLab/SindreCGAL/blob/main/docs/handbook/examples.md) · [选择项目模板](https://github.com/SindreLab/SindreTemplate) · [浏览全部仓库](https://github.com/orgs/SindreLab/repositories)

## 几何计算与图像处理

| 项目 | 可以用来做什么 |
| --- | --- |
| [SindreCGAL](https://github.com/SindreLab/SindreCGAL) | 在 Python 中用 NumPy 数组检测网格自相交、计算模型交集，或从点云重建曲面。 |
| [SindreBind](https://github.com/SindreLab/SindreBind) | 从 Python 调用 C++ 实现的网格修复、图割优化和 CPU 几何算法。 |
| [SindreImgAug](https://github.com/SindreLab/SindreImgAug) | 用 Python 对训练图像及其标注做同步增强。基于 [imgaug](https://github.com/aleju/imgaug) 开发。 |
| [SindreExt](https://github.com/SindreLab/SindreExt) | 查找 Windows 和 Linux 扩展依赖，按 Python 和 CUDA 版本配置环境。 |

## 开发库与构建工具

- **[SindreCpp](https://github.com/SindreLab/SindreCpp)**　通过 CMake FetchContent 在项目中引入 C++17 工具库。
- **[SindreJS](https://github.com/SindreLab/SindreJS)**　在浏览器、Node.js 和 Bun 中按需使用 TypeScript 模块。
- **[SindreMobile](https://github.com/SindreLab/SindreMobile)**　用同一份业务代码开发 Android、iOS 和微信小程序。目前处于技术验证阶段。
- **[SindreInstallerUI](https://github.com/SindreLab/SindreInstallerUI)**　用 NSIS 和 MUI2 定制 Windows 安装界面并构建安装包。
- **[SindreTemplate](https://github.com/SindreLab/SindreTemplate)**　从 PyTorch + Hydra、CMake 或 Flask 模板启动新项目。

## 应用与网络工具

- **[SindreEatYo · 吃哟咯](https://github.com/SindreLab/SindreEatYo)**　在 Android 上按固定时间或间隔设置用药提醒，并记录服药确认。
- **[SindreDesk](https://github.com/SindreLab/SindreDesk)**　在电脑和 Android 设备间进行远程控制，目前为开发测试版。
- **[SindreLink](https://github.com/SindreLab/SindreLink)**　用于连接和管理网络服务，项目规划涵盖设备管理、端口映射和反向代理。

## 项目归档

[ArchiveRepo](https://github.com/SindreLab/ArchiveRepo) 收录了早期项目的代码和资料，包括用 Three.js 演示牙齿移动的正畸动画，以及 Denta 3D 的牙科三维视觉项目说明和截图。
