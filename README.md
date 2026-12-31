RUNIT — Rootless Unix Native Interface Toolkit  

<p align="center">
  <img src="assets/runit-banner.png" alt="RUNIT - Android System Administration" width="100%">
</p>

Android system administration from the shell.

Demo video at the bottom of the page.

RunIt is an open-source project that brings a traditional system administration approach to modern Android devices.

Inspired by Unix philosophy, RunIt uses Termux as its command-line environment and Shizuku as a controlled bridge to Android system services.

The objective is simple: give users the ability to inspect, manage and automate Android tasks from a shell, using the capabilities that the operating system legitimately allows.

Design principles

- No root access required.
- No bootloader unlocking.
- No kernel modifications.
- Explicit and controlled permissions.
- Shell-oriented administration.
- Modular scripts and utilities.
- Respect for Android's security model.

RunIt does not attempt to bypass Android security. It aims to make the capabilities Android already provides accessible, understandable and scriptable from the command line.

## Requirements and Prerequisites

RUNIT is designed to work on standard Android devices without root access, bootloader unlocking or kernel modifications.

Before installing RUNIT, make sure your device meets the following requirements.

### 1. Android requirements

- Android 11 or later (recommended).
- Wireless debugging support.
- Developer options enabled.
- An active Wi-Fi connection for the initial Shizuku pairing process.
- Sufficient free storage space for Termux and the required packages.

**Root access is not required.**

### 2. Install Termux

Termux provides the Linux-like command-line environment used by RUNIT.

1. Open the **Google Play Store**.
2. Search for **Termux**.
3. Check that the developer is **Fredrik Fornwall**.
4. Install the application.
5. Open Termux and wait for the initial environment installation to finish.

[Download Termux from Google Play](https://play.google.com/store/apps/details?id=com.termux)

**Important:** The Google Play release of Termux is an experimental branch intended for Android 11 and later. It may have missing features or compatibility differences compared with the stable releases. RUNIT recommends using the same Termux distribution consistently throughout the installation.

After opening Termux for the first time, update its package repositories:

```bash
pkg update && pkg upgrade -y
```

### 3. Install Shizuku

Shizuku provides a controlled interface through which compatible applications and tools can access Android system APIs using the privileges granted by the Android debugging service.

1. Open the **Google Play Store**.
2. Search for **Shizuku**.
3. Check that the developer is **RikkaApps**.
4. Install the application.
5. Open Shizuku.

[Download Shizuku from Google Play](https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api)

Shizuku must be activated using Wireless Debugging on non-rooted Android 11+ devices.

### 4. Enable Android Developer Options

To allow Shizuku to communicate with Android system services, Developer Options must be enabled.

1. Open Android **Settings**.
2. Go to **About phone**.
3. Locate **Build number** or the equivalent software version entry.
4. Tap it seven times.
5. Enter your PIN or password if requested.
6. Android will confirm that Developer Options have been enabled.

The exact menu location may vary depending on the device manufacturer.

### 5. Enable Wireless Debugging

1. Open **Settings**.
2. Enter **Developer options**.
3. Locate the **Wireless debugging** setting.
4. Enable it.
5. Confirm the request if Android displays a warning.

Keep the device connected to Wi-Fi during the initial pairing process.

### 6. Shizuku permissions and background operation

For reliable operation:

- Allow Shizuku to display notifications.
- Allow Shizuku to run in the background.
- Avoid restricting its background activity through battery optimization.
- Keep Developer Options enabled.
- Keep Wireless Debugging available when starting the Shizuku service.

Some manufacturers apply additional background restrictions. These may need to be adjusted manually in the device settings.

### 7. Android restart behaviour

On non-rooted devices, Shizuku's privileged service does not persist across Android reboots.

After restarting the device:

1. Open Android Settings.
2. Go to Developer Options.
3. Make sure Wireless Debugging is enabled.
4. Open Shizuku.
5. Tap **Start** under the Wireless Debugging section.
6. Wait until Shizuku reports that the service is running.

**The initial pairing normally only needs to be performed once.** After a reboot, the service must be started again, but the device does not normally need to be paired again unless Android has lost or reset the pairing information.

### 8. RUNIT and Rish

RUNIT uses Termux as its command-line environment and Rish as an interface to the shell provided by Shizuku.

Shizuku must be running before Rish can be used.

The installation, permissions and configuration of Rish are covered in the dedicated installation documentation.

9. RUNIT Installation

RUNIT can be installed directly from the Termux terminal using either "curl" or "wget".

Installation with curl

First, create the installation directory:

mkdir -p ~/runit
cd ~/runit

Download the installer:

curl -fsSL https://raw.githubusercontent.com/mornabis/runit/main/install -o install

Make the installer executable:

chmod +x install

Run the installer:

./install

Installation with wget

Alternatively, use "wget":

mkdir -p ~/runit

cd ~/runit

Download the installer:

wget -O install https://raw.githubusercontent.com/mornabis/runit/main/install

Make the installer executable:

chmod +x install

Run the installer:

./install

## 10. Current Development Status

Current functionality

The current "runit" script is an experimental proof of concept developed to explore how Android tasks can be controlled and automated from a command-line environment using Termux and Shizuku.

Its current implementation demonstrates several technical capabilities:

- Executing Android commands from a Termux shell.
- Interacting with Android through Shizuku and Rish.
- Capturing and processing screen images.
- Using Tesseract OCR to recognize and locate text on screen.
- Processing screen coordinates and interacting with Android's input interface.
- Combining Bash and Python to coordinate different operations.

The current script implements a specific experimental workflow. Its purpose is to demonstrate the technical possibilities of shell-based Android interaction, rather than to represent the final functionality or architecture of RUNIT.

Project evolution

The current implementation is a starting point for a broader project.

RUNIT will progressively evolve into a modular Android system administration environment, inspired by traditional Unix philosophy.

The long-term objective is to make Android system capabilities accessible from the command line, allowing users to inspect, manage and automate permitted system tasks through scripts and shell utilities.

Future development will focus on:

- General-purpose Android system administration.
- Modular command-line tools and scripts.
- Integration with Android system services through Shizuku.
- Improved interaction between Termux, Rish and Android.
- Transparent permission management.
- Respect for Android's native security model.

RUNIT does not require root access, bootloader unlocking or kernel modifications.

The project aims to give users greater control over the capabilities Android already allows, bringing the power and flexibility of traditional system administration back to the command line.

The current script is a proof of concept. Its implementation and functionality will evolve as the project develops.

11. RUNIT Command-Line Usage

RUNIT accepts command-line arguments to configure the values used during execution.

Running RUNIT without arguments displays the help information:

./runit

Usage

RUNIT - Rootless Unix Native Interface Toolkit

Usage:
  ./runit [options]

Options:
  -s,  --service VALUE       Messaging service: whatsapp or telegram
  -cn, --name VALUE          Contact name or user to search for
  -m1, --message-one VALUE   First text value
  -m2, --message-two VALUE   Second text value
  -h,  --help                Display this help message

Example

./runit -s whatsapp -cn "WhatsApp contact name" -m1 "Value 1" -m2 "Value 2"

To open the Telegram app directly, specify `-s telegram` and provide the recipient's Telegram username or contact name:

```bash
./runit -s telegram -cn "Jackie" -m1 "Value 1" -m2 "Value 2"
```

If `-s` is omitted, RUNIT uses WhatsApp.

RUNIT searches for the specified contact in the selected app, then uses OCR to select the matching search result before sending.
The search taps use fixed coordinates based on the supplied 1220x2719 screenshots; other screen sizes or app layouts may require changing the search coordinates in `runit`.
Telegram selects the first OCR match on odd iterations and the second on even iterations when both are present, falling back to the only match otherwise.

Help

You can display the available options at any time by running:

./runit -h

or:

./runit --help

If an unknown option is provided or a required value is missing, RUNIT displays an error message and exits with a non-zero status code.


### Security model

RUNIT does not require root access and does not attempt to bypass Android's security restrictions.

All operations remain subject to Android's permission model and the privileges available to the Shizuku service.

Users remain responsible for reviewing and authorizing the permissions required by each operation.



https://github.com/user-attachments/assets/8cb2e42b-9539-40bb-a2af-3dd57dcdda15


