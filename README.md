# RMPP-Technical Board Tool

A custom technical drawing board extension for the **reMarkable Paper Pro (RMPP)** built for `xovi` and `qt-resource-rebuilder`. Adds page-locked rulers and a protractor/angle meter directly into the native `xochitl` UI.

## Compatibility
* **Device:** reMarkable Paper Pro (calibrated for 229 PPI / `112x112` toolbar layout)
* **OS Version:** Tested on `3.30.0.120`
* **Requirements:** [xovi](https://github.com/asivery/xovi) and `qt-resource-rebuilder`

## Installation
1. Download `rmpp-technical-board-tool.qmd` from this repository.
2. Copy the file to your tablet's `qt-resource-rebuilder` directory:
   ```sh
   scp rmpp-technical-board-tool.qmd root@<tablet-ip>:/home/root/xovi/exthome/qt-resource-rebuilder/
   ```
3. SSH into your reMarkable and restart `xovi`:
   ```sh
   /home/root/xovi/start
   ```
## Integrity / SHA-256

- File: `rmpp-technical-board-tool.qmd`
- Target OS: `3.30.0.120` (`xovi` / `qt-resource-rebuilder`)
- SHA-256: `9a652653379041c7e69e7e69b8a1dac849f831e6196885ef3940ebf9868ecfe9`

## Uninstall
Remove the `.qmd` file and restart `xovi`:
```sh
rm /home/root/xovi/exthome/qt-resource-rebuilder/rmpp-technical-board-tool.qmd && /home/root/xovi/start
```

## License
GNU General Public License v3.0 — see [LICENSE](LICENSE) for details.
