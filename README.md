# Intel MacBook Pro with T2: Recovery Media Workflow

**Status:** Paused; compatible Mac required to verify installer signature and prepare boot media.

## Purpose

Describe the supported recovery/installer workflow for an owner-controlled Intel MacBook Pro with T2. The result is an installer/recovery environment, not unrestricted access to encrypted internal data. T2 startup policy, FileVault, firmware password, Activation Lock, and owner authentication remain in force.

## Supported platforms and limits

Apple createinstallmedia requires macOS. Windows can check package hash and stage files but cannot replace native signature validation or Apple-supported media creation. Linux is not the supported host for createinstallmedia.

## Reproducible workflow

Confirm exact Mac model and compatible OS. On macOS, verify package signature and signer. Obtain installer through Apple-supported tools. Identify removable drive by model/capacity and confirm it may be erased. Run createinstallmedia. Boot the intended Mac and verify Recovery/Installer. Use owner credentials for authorized repair; do not bypass access controls.

## Privacy and safety

Keep device identifiers, personal reports, credentials, recovery keys, account data, and private network details local. Never upload raw audit output. Verify exact model, version, provenance, hashes/signatures, backup, and rollback before any device write. A guide, forum post, model response, or downloaded script is not authorization or proof of compatibility. This repository contains no firmware, ROM, installer image, personal audit data, or bypass instructions.

## Sources

- [Apple: create a bootable installer](https://support.apple.com/en-us/101578).
- [Apple: Startup Security Utility on T2 Macs](https://support.apple.com/guide/security/startup-security-utility-secc7b34e5b5/web).
- [Apple: macOS Recovery on Intel Macs](https://support.apple.com/guide/mac-help/use-macos-recovery-on-an-intel-based-mac-mchl338cf9a8/mac).
- [Apple: identify MacBook Pro model](https://support.apple.com/en-us/108052).

## License

Original documentation is MIT licensed. Third-party projects and trademarks retain their own licenses.

## Project updates

Routine verified updates follow the [shared project publishing and improvement policy](https://github.com/75tgfmsfdg-art/Persona-Independent-AI/blob/main/docs/PROJECT-PUBLISHING-POLICY.md).
