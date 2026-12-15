# T962 电视维护记录（T962 TV Maintenance Notes）

针对本人自有一台搭载 Amlogic T962 芯片的 Haier METRO_T962 系列安卓电视的维护笔记，经过人工审阅整理。

本项目**与海尔（Haier）、晶晨（Amlogic）、小米（Xiaomi）无任何关联，未获其授权或背书**，仅为个人研究与设备维护记录。

## 收录内容

- 设备与固件识别信息
- 分区与配置备份策略
- 显示行为与 framebuffer 说明
- 字体兼容性记录
- 开机动画与开机视频配置说明
- 只读检查与备份 / 恢复模板
- AI Agent 安全操作规范
- **本地提权（root）方法与工具**：见 [`exploit/`](exploit/)，基于公开的 Amlogic Mali Utgard 提权项目移植，含本机实测参数、已编译工具、踩坑记录与 MIT 上游源码

## 明确不包含

- 任何厂商固件镜像、分区镜像、APK、Logo 或专有二进制文件
- 个人数据、账号数据、Wi-Fi 凭据、UUID、MAC 地址或原始日志

## 适用范围与法律声明

`exploit/` 中的提权方法**仅用于你本人拥有、或已明确获得授权的设备**。root 可能导致失去保修、变砖或扩大攻击面；请务必先备份分区、了解回退方式。对非自有设备使用这些方法可能违法，作者不承担任何责任。

本项目只针对这一具体设备与固件；同型号不同固件、不同批次的硬件地址都可能不同，直接照搬地址有写坏内核的风险。

## 状态说明

本仓库记录的是**单台设备、单个固件版本**上的观察结果，并非通用固件修改指南。文中命令和模板仅为示例，使用前请自行审阅。

## 仓库结构

```text
exploit/
  README.md               本地提权完整说明（参数、工具、踩坑、来源）
  bin/                    已编译并验证的提权工具
  upstream/               上游 MIT 提权项目源码与文档
docs/
  OVERVIEW.md             综合说明：设备、备份、字体、开机、显示
  AI_AGENT_GUIDELINES.md  AI Agent 安全操作规范
tools/
  MAINTENANCE_TEMPLATES.md 只读检查、备份/恢复模板、hosts 示例
SECURITY.md                安全策略
DISCLOSURE.md              披露状态
LICENSE                    许可证
.gitignore
```

## 许可证

脚本、模板与本项目原创内容：MIT License。  
文档：CC BY-SA 4.0。  
`exploit/upstream/` 中的上游源码按其自带的 MIT LICENSE 授权；第三方资源的许可证归各自所有者所有。
