# xBloom Screen – firmware updates

This repository holds the official firmware updates for the xBloom Screen
(a 4" touch screen for the xBloom Studio coffee machine, ESP32-S3).

Your screen checks here for a new version (at start-up and every 12 hours, or
when you tap **Settings › Software › Check for updates**). When one is found it
asks you first; nothing is installed until you tap **Update now**.

## How updates are kept safe

- **Signed firmware.** Every update is signed with the maker's private RSA-3072
  key. The screen checks the signature before it will start the new version;
  anything unsigned, modified or signed by someone else is refused.
- **Checked download.** Updates download over HTTPS (certificate checked) and
  their MD5 checksum must match before installing.
- **No downgrades.** The screen refuses a version older than the one it runs.
- **Automatic rollback.** The new version is installed next to the current one.
  If it fails to start properly within 90 seconds, the screen returns to the
  previous version by itself.
- **Safe timing.** Updates are blocked while the machine is grinding or brewing,
  and a failed download changes nothing.

This repository holds only `manifest.json` and the signed update images in `firmware/`.
