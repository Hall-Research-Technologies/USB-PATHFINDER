<img width="256" height="156" alt="hall-research-logo" src="https://github.com/user-attachments/assets/7683dbd0-f746-4572-a442-dec987fe2531" />

# Hall Research USB Pathfinder for Windows

**Version 1.0 | USB topology and connectivity diagnostic utility**

USB Pathfinder is a diagnostic utility designed to help users troubleshoot USB connectivity and topology issues. It scans the local computer’s USB bus and presents connected devices in an easy-to-read tiered view, showing hubs, device relationships, USB 2.0 and USB 3.x connections, device speed, manufacturer, model information, identifiers, and potential reduced-speed or hub-depth warnings.

## Download

https://github.com/Hall-Research-Technologies/USB-PATHFINDER/releases

## Features

- Tiered USB topology and upstream hub/port tracing.
- USB 2.0 and USB 3.x/SuperSpeed filters.
- Device manufacturer, model, VID, PID, serial and speed information where reported.
- Reduced-speed and USB 2.0 hub-depth warnings.
- Manual rescan and CSV export.

## Requirements

Windows PC with Windows PowerShell 5.1, Windows Script Host with VBScript enabled, Windows device discovery services, and a modern web browser. No separate driver or installer is included. macOS is not supported. Specific Windows versions and standard-user operation have not been independently validated for this package.

## Getting started

1. Download the version 1.0 ZIP from the Releases page.
2. Extract the entire ZIP and open `usb-pathfinder-windows`.
3. Double-click `Start USB Pathfinder.vbs`.
4. Wait for the browser to open and the initial scan to complete.
5. Use **Rescan USB** after connecting or disconnecting devices.
6. Click **Exit** to stop the local scanner before closing the browser tab.

## Troubleshooting and security

Keep all files and subfolders intact. If startup fails, check `%TEMP%\USB-Pathfinder-Web-startup.log`. If scripts are blocked, contact your IT administrator; do not disable organizational security controls. The unsigned launcher invokes Windows PowerShell with a process-level execution-policy bypass. The browser interface uses a local loopback listener on ports 8765–8775. No internet upload is implemented in the supplied scanner. Device reports can contain serial numbers and other identifiers; review before sharing.

## Known limitations

- Device data depends on what Windows and connected hardware report; missing information may be shown as unknown.
- Reported speed classes are not throughput measurements; exact USB4/Thunderbolt rates and physical connector capabilities are not guaranteed.
- Hub-depth warnings are focused on USB 2.0; device grouping may omit some separate devices.
- CSV exports may contain device-supplied values interpreted as spreadsheet formulas. Import as text or inspect in a text editor; do not enable external content.
- VBScript availability depends on Windows configuration. Rescans are manual.

## Disclaimer

The software is intended solely to assist with USB troubleshooting, system testing, and installation verification. It does not modify USB devices or guarantee that every device will report complete or accurate information.

USB Pathfinder is provided “as is” and is used at your own risk. Hall Research makes no warranties, express or implied, and does not provide support, maintenance, or guarantee suitability for commercial use.

No open-source license is granted by this notice. Distribution and reuse terms are subject to Hall Research approval.
