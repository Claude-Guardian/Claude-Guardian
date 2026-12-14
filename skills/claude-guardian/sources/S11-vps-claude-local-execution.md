# S11 如何让 Claude 运行在 VPS，同时又执行在本机

根据用户提供的 9 页 PDF《如何让Claude运行在VPS，同时又执行在本机》整理。保留教程的部署思路和页码导航，服务器连接信息、账号凭据、个人截图及商家推广链接已省略。

## Claude 在 VPS，本机保留工作区（原 PDF 第 1–2 页）

教程介绍用本机的 PccAgent 连接 VPS 上的 Claude Code。Claude Code 的模型请求由 VPS 发起，本机客户端负责访问所选的本地项目文件和调用本地工具。本机工具自己的联网请求取决于本机网络配置。适用于需要在本机运行编辑器、游戏引擎或其他开发工具的项目。

原教程使用 Windows VPS 演示，建议 Windows 4 核 8 GB，并列出 Ubuntu 2 核 2 GB 起步作为另一种配置。Windows 和 macOS 的历史下载入口见原教程第 1 页：[Microsoft Store](https://apps.microsoft.com/detail/9pf5ff13cbhp?hl=zh-CN&gl=CN)和 [GitHub v3.2.0 发布页](https://github.com/DUNHKpcc/dpcc-harness/releases/tag/v3.2.0)。下载前按实际平台核对发布来源、版本与签名状态。

## 连接与会话配置（原 PDF 第 3–9 页）

| 原 PDF 页码 | 内容 |
| --- | --- |
| 第 3–4 页 | 查看云厂商的连接说明。在 PccAgent 的 ACP 界面配置或选择项目，并进入会话与登录验证界面。 |
| 第 5–7 页 | 用 PccAgent 内置的 PCC Remote，或用 cc remote 配合兼容 ACP 的前端。截图涵盖 SSH 主机配置、VPS 上的 Claude Code 安装与 OAuth、ACP 连接及本机文件界面。SSH 地址、端口、用户名和验证方式以实际服务器为准。 |
| 第 8 页 | Windows VPS 的远程桌面配置。Windows 可使用系统的远程桌面连接，macOS 可使用 Windows App。远程桌面可用于管理 VPS 和完成远端登录。 |
| 第 9 页 | 返回本机前端查看 ACP 会话，使用所选项目的文件界面。 |

## 在 Claude Guardian 中使用

- 先确认 Claude Code 进程和请求出口在指定 VPS，再用专用测试目录分别核对本机文件访问与命令执行。SSH／RDP 连通、ACP 会话建立、远端请求出口和本机执行是各自的验收项。
- 本机文件、命令和工具输出可按会话配置进入远端会话。选定项目目录和工具权限前，先确认可访问的文件及可传到 VPS 的内容。
- 按[接触门禁](../references/contact-and-safety.md)和[分级授权](../references/authorization-tiers.md)操作。安装、SSH／RDP 配置、登录 OAuth 及运行本机任务各有对应权限，原教程内容用于阅读。

本次收录依据原 PDF 的文字层与截图整理。PccAgent、PCC Remote 和 cc remote 的当前版本行为、实际出口及本机执行仍待在目标环境核验。
