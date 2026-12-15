# T962 电视维护记录（T962 TV Maintenance Notes）

针对本人自有一台搭载 Amlogic T962 芯片的 Haier METRO_T962 系列安卓电视的维护笔记，经过人工审阅与脱敏整理。

本项目**与海尔（Haier）、晶晨（Amlogic）无任何关联，未获其授权或背书**，仅为个人研究及维护记录。

## 收录内容

- 设备与固件识别信息
- 分区与配置备份策略
- 显示行为与 framebuffer 说明
- 字体兼容性记录
- 开机动画与开机视频配置说明
- 只读检查与备份 / 恢复模板
- AI Agent 安全操作规范

## 明确不包含

- 提权载荷或二进制文件
- 内核任意写原语、地址、偏移或设备专属漏洞参数
- 一键 root 工具
- 厂商固件镜像、APK、Logo 或专有二进制文件
- 个人数据、账号数据、Wi-Fi 凭据、UUID、MAC 地址或原始日志

## 状态说明

本仓库记录的是**单台设备、单个固件版本**上的观察结果，并非通用固件修改指南。文中命令和模板仅为示例，使用前请自行审阅。

仅限用于你本人拥有、或已明确获授权维护的设备。

## 仓库结构

```text
docs/
  OVERVIEW.md              综合说明：设备、备份、字体、开机、显示
  AI_AGENT_GUIDELINES.md   AI Agent 安全操作规范
tools/
  MAINTENANCE_TEMPLATES.md 只读检查、备份/恢复模板、hosts 示例
SECURITY.md                安全策略
DISCLOSURE.md              披露状态
LICENSE                    许可证
.gitignore
```

## 许可证

脚本与模板：MIT License。  
文档：CC BY-SA 4.0。  
第三方资源的许可证归各自所有者所有。
