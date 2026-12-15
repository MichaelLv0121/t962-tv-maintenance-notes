# 维护模板（Maintenance Templates）

这些是维护模板，不是 root 工具。它们不包含攻击代码、提权、内核写原语或一键 root。

`ROOT_PREFIX` 是一个由用户提供的、不透明的命令前缀，用于设备所有者已拥有授权特权 shell 的环境。默认为空。

## 只读状态检查

```bash
ADB=adb SERIAL=192.168.1.10:5555 ./check_state.sh
```

脚本会查询机型、Android 版本、显示尺寸、密度、开机配置、挂载状态和前台 Activity，不会修改设备。

## 配置备份

```bash
ROOT_PREFIX='' OUT=./config-backup ADB=adb ./backup_config.sh
```

在设备上创建压缩包并拉取到电脑。运行前请审阅路径清单。

包含的路径：

- `/system/build.prop`
- `/system/etc/hosts`
- `/data/system/users/0/`
- `/data/system/appops.xml`
- `/data/system/netpolicy.xml`
- `/data/misc/wifi/`
- `/data/misc/bluedroid/`
- `/data/data/com.android.providers.settings/databases/`
- `/data/media/0/Download`
- `/data/media/0/Documents`

## 配置恢复

```bash
ROOT_PREFIX='' ARCHIVE=./config-backup/file.tar.gz ADB=adb ./restore_config.sh
```

把此前创建的压缩包推回并解压。这不是完整的分区恢复。

## hosts 屏蔽示例

```
127.0.0.1 adash.m.taobao.com
127.0.0.1 adashx.m.taobao.com
127.0.0.1 c-adash.m.taobao.com
127.0.0.1 count.atm.youku.com
```

使用前请自行审阅。

## 安全提示

- 仅限用于你本人拥有、或获授权维护的设备。
- 备份请保存在设备之外。
- 不要加入二进制文件、厂商文件、凭据或攻击素材。
