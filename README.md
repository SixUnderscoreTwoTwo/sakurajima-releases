# Sakurajima releases & update feed

This repository is the **public update feed** for [Sakurajima](https://github.com/SixUnderscoreTwoTwo/sakurajima-releases/releases),
a privacy-hardened web browser built on Firefox for Windows. It contains no source code.

- **Download**: grab the latest `sakurajima-X.Y-setup.exe` from [Releases](https://github.com/SixUnderscoreTwoTwo/sakurajima-releases/releases/latest).
- **Updates**: installed copies check `updates/browser/<target>/release/update.xml` (served from this repo's GitHub Pages)
  about once a day and download the matching `sakurajima-X.Y-windows.mar` from the release. You can also check manually
  in *Help > About Sakurajima* or *Settings > General > Updates*.
- **Signed**: every update file (`.mar`) is signed with Sakurajima's own key. The browser refuses any update that isn't
  signed with that key, so a tampered or substituted file can't be installed even if this repository were compromised.
- Each release says which Firefox version it's based on (for example *Sakurajima 1.0 (Firefox 161.0)*), so Firefox
  security fixes arrive through these updates.

The installer isn't code-signed yet, so Windows SmartScreen may warn about an unknown publisher on first install.
