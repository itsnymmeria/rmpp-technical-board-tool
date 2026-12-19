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
- SHA-256: `5cefa72564e31b07210760ec8459ac9d9c16d954c9dc32796ab547d0cef9c551`

## Uninstall
Remove the `.qmd` file and restart `xovi`:
```sh
rm /home/root/xovi/exthome/qt-resource-rebuilder/rmpp-technical-board-tool.qmd && /home/root/xovi/start
```

## License
GNU General Public License v3.0 — see [LICENSE](LICENSE) for details.
