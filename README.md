# T962 TV Maintenance Notes

Sanitized, human-reviewed notes from maintaining a personally owned Amlogic T962-based Android TV.

This project is **not affiliated with, endorsed by, or connected to Haier or Amlogic**. It is a personal research and maintenance record.

## Scope

Included:

- Device and firmware identification
- Partition and configuration backup strategy
- Display behavior and framebuffer notes
- Font compatibility notes
- Boot animation and boot video configuration notes
- Read-only inspection and backup/restore script templates
- AI agent safety guidelines

Explicitly **not included**:

- Privilege escalation payloads or binaries
- Kernel write primitives, addresses, offsets, or device-specific exploit parameters
- One-click root tools
- Vendor firmware images, APKs, logos, or proprietary binaries
- Personal data, account data, Wi-Fi credentials, UUIDs, MAC addresses, or raw logs

## Status

This repository documents observations from a single device and firmware build. It is not a general-purpose firmware modification guide. Commands and scripts are examples only; review them before use.

Use only on devices you own or are explicitly authorized to maintain.

## Repository layout

```text
docs/
  01-overview.md
  02-device-notes.md
  03-backup-and-restore.md
  04-fonts-and-boot.md
  05-display-notes.md
  06-ai-agent-guidelines.md
tools/
  check_state.sh
  backup_config.sh
  restore_config.sh
  hosts_blocklist.txt
SECURITY.md
DISCLOSURE.md
```

## License

Scripts: MIT License.  
Documentation: CC BY-SA 4.0.  
Third-party resource licenses remain with their respective owners.
