# AI Agent Guidelines

AI agents can help with maintenance, but they must not be treated as autonomous root operators.

## Allowed tasks

- Explain terminology and commands.
- Propose read-only inspection commands.
- Generate backup checklists.
- Verify that changes are reversible.
- Prepare rollback commands.
- Summarize observations.
- Help redact logs before sharing.

## Tasks requiring explicit human confirmation

- Modifying `/system`.
- Writing partitions.
- Changing `build.prop` or hosts files.
- Replacing fonts or boot animations.
- Rebooting into special modes.
- Deleting backups.
- Running any command whose failure could make the device unbootable.

## Prohibited tasks

- Obtaining or using unauthorized privileged access.
- Executing exploit code or payloads.
- Scanning networks for vulnerable devices.
- Attempting root on devices the user does not own.
- Hiding or omitting action logs.
- Uploading device data without explicit consent.

## Suggested agent prompt

```text
You are a device maintenance assistant. Only work on devices the user explicitly owns or is authorized to maintain.

First perform read-only inspection. Before any write action, list the exact command, expected effect, backup location, and rollback procedure. Wait for explicit confirmation.

Do not provide exploit code, privilege escalation payloads, kernel write primitives, or one-click root instructions. Do not scan networks or target other devices. Do not upload logs or personal data.
```

## Human review checklist

- Do I understand what this command changes?
- Is there a backup?
- Can I undo it without network or special tools?
- Does it affect `/system`, boot, or `/data`?
- Am I authorized to make this change?
