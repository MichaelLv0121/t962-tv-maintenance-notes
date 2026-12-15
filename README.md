# T962 TV Maintenance Notes

Sanitized, human-reviewed notes from maintaining a personally owned Haier METRO_T962-class Android TV with an Amlogic T962 SoC.

This project is **not affiliated with, endorsed by, or connected to Haier or Amlogic**. It is a personal research and maintenance record.

## Scope

Included:

- Device and firmware identification
- Partition and configuration backup strategy
- Display behavior and framebuffer notes
- Font compatibility notes
- Boot animation and boot video configuration notes
- Read-only inspection and backup/restore templates
- AI agent safety guidelines

Explicitly **not included**:

- Privilege escalation payloads or binaries
- Kernel write primitives, addresses, offsets, or exploit parameters
- One-click root tools
- Vendor firmware images, APKs, logos, or proprietary binaries
- Personal data, account data, Wi-Fi credentials, UUIDs, MAC addresses, or raw logs

## Status

This repository documents observations from a single device and firmware build. It is not a general-purpose firmware modification guide. Commands and templates are examples only; review them before use.

Use only on devices you own or are explicitly authorized to maintain.

## Repository layout

```text
docs/
  OVERVIEW.md              device notes, backups, fonts, boot, display
  AI_AGENT_GUIDELINES.md   safe AI agent operating rules
tools/
  MAINTENANCE_TEMPLATES.md  read-only checks, backup/restore templates, hosts example
SECURITY.md
DISCLOSURE.md
LICENSE
.gitignore
```

## License

Scripts and templates: MIT License.  
Documentation: CC BY-SA 4.0.  
Third-party resource licenses remain with their respective owners.
