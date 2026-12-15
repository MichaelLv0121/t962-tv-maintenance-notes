# Maintenance Templates

These are maintenance templates, not root tools. They do not include exploit code, privilege escalation, kernel write primitives, or one-click rooting.

`ROOT_PREFIX` is an opaque, user-supplied command prefix for environments where the owner already has an authorized privileged shell. It is empty by default.

## Read-only state check

```bash
ADB=adb SERIAL=192.168.1.10:5555 ./check_state.sh
```

The script queries model, Android version, display size, density, boot configuration, mount state, and foreground activity. It does not modify the device.

## Configuration backup

```bash
ROOT_PREFIX='' OUT=./config-backup ADB=adb ./backup_config.sh
```

Creates a compressed archive on the device and pulls it to the computer. Review the path list before running.

Paths included:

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

## Configuration restore

```bash
ROOT_PREFIX='' ARCHIVE=./config-backup/file.tar.gz ADB=adb ./restore_config.sh
```

Pushes a previously created archive back and extracts it. This is not a full partition restore.

## Hosts blocklist example

```
127.0.0.1 adash.m.taobao.com
127.0.0.1 adashx.m.taobao.com
127.0.0.1 c-adash.m.taobao.com
127.0.0.1 count.atm.youku.com
```

Review before use.

## Safety

- Use only on devices you own or are authorized to maintain.
- Keep backups outside the device.
- Do not add binaries, vendor files, credentials, or exploit material.
