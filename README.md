# Soleil (`@Xsoleils`)

Linux tinkering, mobile OS porting & QA, shell automation, and practical open-source contributions.

```text
soleil@earth:~$ uname -srmo
Linux • Mobile Porting (Halium / Ubuntu Touch) • Fedora KDE • Terminal Tooling

 /\_/\
( •.• )   keep it simple, verifiable, and open.
 / >☀
```

---

## Focus Areas

* **Mobile Linux & Device Porting:** Debugging real hardware on Samsung Exynos devices (`herolte` / `a5xelte`), Halium adaptations, `udev`/`systemd` integration, and kernel diagnostics.
* **Linux Systems & Automation:** Reproducible desktop provisioning (`Fedora KDE`), clean shell workflows, and low-friction CLI utilities.
* **Open-Source QA & Localization:** Filing reproducible bug reports with logs/patches and translating Ubuntu Touch / Lomiri interfaces into Turkish.

---

## Selected Repositories

| Project | Focus | Stack |
| :--- | :--- | :--- |
| [herolte-ubuntu-touch-24.04](https://github.com/Xsoleils/herolte-ubuntu-touch-24.04) | Samsung Galaxy S7 (`herolte`) Ubuntu Touch `24.04-1.x` QA audit, `udev`/Python fixes, upstream drafts & Turkish `.po` files | Python, Shell, udev |
| [sopardus](https://github.com/Xsoleils/sopardus) | Modular, idempotent post-install setup for Fedora KDE | Shell |
| [ios-a5xelte](https://github.com/Xsoleils/ios-a5xelte) | Low-level Exynos (`a5xelte`) device experiments | C |
| [awesome-cli-coding-agents](https://github.com/Xsoleils/awesome-cli-coding-agents) | Curated directory of terminal-native AI coding agents and harnesses | Python, Markdown |

---

## Recent Upstream Contributions (`UBports / Lomiri`)

* **Device Port Patch:** [ubports/.../samsung-exynos8890!2](https://gitlab.com/ubports/porting/community-ports/android11/samsung-galaxy-s7/samsung-exynos8890/-/merge_requests/2) — Fixed Ubuntu `24.04` `udev` Android UID/GID mappings and Python `3.12` regex `SyntaxWarning` for `herolte`.
* **Ubuntu Touch `24.04` Bug Reports:**
  * [packaging/adbd#8](https://gitlab.com/ubports/development/core/packaging/adbd/-/work_items/8) — `adbd` `UsbFfs` `EINVAL` regression on Linux `3.18` legacy kernels.
  * [lomiri-camera-app#226](https://gitlab.com/ubports/development/apps/lomiri-camera-app/-/work_items/226) — `SIGSEGV` on session exit, `camera-app.qml:73` orientation fallback, and `fimc_is` `-22` logs.
  * [libertine#137](https://gitlab.com/ubports/development/core/libertine/-/work_items/137) — `20.04 -> 24.04` `/etc/resolv.conf` `bwrap` breakage and missing container `tr_TR.utf8` locale.
  * [lxc-android-config#57](https://gitlab.com/ubports/development/core/hybris-support/lxc-android-config/-/work_items/57) — `lxc.seccomp` boot log flood (`242x`) and `/dev/binderfs` mount error on `3.18`.
* **Turkish (`tr`) Localization on Hosted Weblate (`+160` strings):**
  * [lomiri-indicator-network](https://hosted.weblate.org/projects/lomiri/lomiri-indicator-network/tr/) (`+96`, `45% -> 91%`) · [lomiri-settings-components](https://hosted.weblate.org/projects/lomiri/lomiri-settings-components/tr/) (`+39`, `108/108`) · [lomiri](https://hosted.weblate.org/projects/lomiri/lomiri/tr/) (`+23`, `74% -> 84%`) · [lomiri-system-settings](https://hosted.weblate.org/projects/lomiri/lomiri-system-settings/tr/) (`+2`, `97%`)

---

## Stack & Links

`Shell` · `Python` · `C` · `Linux / Halium` · `TypeScript` · `Git`

[GitHub (@Xsoleils)](https://github.com/Xsoleils) · [Instagram (@kesinsoleil)](https://instagram.com/kesinsoleil)
