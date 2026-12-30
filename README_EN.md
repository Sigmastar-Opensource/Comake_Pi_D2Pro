# Comake Pi D2Pro Quick Start Guide

## 1. Platform Overview

### 1.1 Comake

[Comake](https://www.comake.online) is a one-stop edge-side AI development service platform providing end-to-end support from selection to mass production. "Comake Pi" is Comake's self-developed physical AI development board series, covering the scenarios from lightweight smart AIoT (1 TOPS) to video edge computing (8 TOPS).

### 1.2 Git Web

[Git Web](https://git.sigmastar.com.cn:9090/user/login) is the code hosting platform provided externally by Sigmastar.

**Platform positioning:**

- **Code distribution**: Publishes SDKs, sample code, tools, and more for users to download and use.
- **Issue feedback**: Users can submit problems, suggestions, or technical inquiries through the issue feature.

**Account system:**

The [Git Web](https://git.sigmastar.com.cn:9090/user/login) platform's accounts are integrated with the Sigmastar Comake community (`https://www.comake.online`). Users must first register a Comake community account before they can log in to Git Web.

> [!NOTE]
> This platform is read-only for external users and **does not support creating personal repositories or directly committing code**.

### 1.3 Comake Pi D2Pro

Comake Pi D2Pro is a **hardware evaluation and solution verification kit for the SSU9391G platform**, consisting of a main board (core board) and a base board, which are mated through two 100P (DF40 series) board-to-board connectors. The main board is built around the SSU9391G main control chip, integrates the debug interfaces, and has onboard DDR4 ×2, eMMC, and 128Mbit SPI NOR FLASH; the base board provides the external power, display, camera, audio, network, and expansion interfaces. Detailed hardware specifications are listed below.

#### 1.3.1 Main Board Interface Module Diagram

![Comake Pi D2Pro Main Board Interface Module Diagram](mymedia/fig1-1_main_board_interfaces.svg)

#### 1.3.2 Interface Overview

| Interface (Module) | Name | Specification | Purpose (Peripherals) |
| --- | --- | --- | --- |
| SSU9391G | Main SoC | ARM 32-bit platform | Provides core compute and control capability for the device |
| DDR4 | Memory | 2 DDR4 chips | Provides high-speed runtime memory for the SSU9391G SoC |
| eMMC | Storage | Onboard eMMC; the customer partition is mounted on eMMC | Onboard data storage holding the customer partition contents |
| SPI NOR FLASH | Storage | 128Mbit SPI NOR FLASH, system boot medium | Holds system partitions such as BOOT, KERNEL, rootfs, and miservice; supports NOR boot |
| Main board CN1 | Debug UART Interface | 3P pin header, TTL level, baud rate 115200, TX / RX / GND | Debug serial port on the main board; connect an SGS Debug Tool board to view boot logs and enter the U-Boot command line (SGS Debug Tool board, Windows PC) |
| Main board J1 | USB Debug / Burning Interface | 24P Type-C, USB3.0 (SS differential pair) + USB2.0 (D+ / D-), no power supply | Connects to a PC for USB firmware upgrade and debugging; cannot be used as a power input (USB data cable, PC) |
| Main board M1 | Board-to-board Connector | 100P board-to-board (DF40 series), MIPI camera / SD signals | Mates with base board M2 to route camera, SD, and other signals from the base board to the main board |
| Main board M3 | Board-to-board Connector | 100P board-to-board (DF40 series), audio / Ethernet / USB signals | Mates with base board M1 to route audio, Ethernet, USB, and other signals from the base board to the main board |
| Base board J1 | Power Connector | 24P Type-C, VBUS / GND, 5V power input only, no data | Power input for the whole kit, supplying 5V to the board (5V/2A power adapter) |
| Base board CONG2 | Gigabit Ethernet Port | 14P RJ45, onboard GPHY, MDI0~3 / LED | Connects to the network for network communication and TFTP upgrade (Ethernet cable) |
| Base board CON6 | USB2.0 Interface | 4P USB-A, D+ / D- / GND / VBUS, routed from the main board through the board-to-board connectors | Connects USB peripherals (USB drives and other USB devices) |
| Base board CON2 | Touch Interface | FPC connector (TOUCH) | Connects a touch screen for touch input (FPC cable, touch screen) |
| Base board JP163 | MIPI DSI Screen Interface | 40P FPC | Connects a MIPI screen to output video (FPC cable, MIPI screen) |
| Base board SJ1 | MIPI Camera Interface (RX0) | 36P FPC, 2-lane (2 data + 1 clock); only available on VA, not present on VB | Connects a MIPI camera for image capture (FPC cable, camera) |
| Base board SJ2 | MIPI Camera Interface (RX0) | 36P FPC; VA: 2-lane (RX0-CH3 ~ 5), VB: 4-lane (RX0-CH0 ~ 4) | Connects a MIPI camera for image capture (FPC cable, camera) |
| Base board SJ3 | MIPI Camera Interface (RX2) | 36P FPC, 2-lane (RX2-CH0 ~ 2) | Connects a MIPI camera for image capture (FPC cable, camera) |
| Base board SJ4 | MIPI Camera Interface (RX1) | 36P FPC, 4-lane (RX1-CH0 ~ 4) | Connects a MIPI camera for image capture (FPC cable, camera) |
| Base board ACON1 | Microphone Interface | 2P connector, AIN0+ / AIN0- | Connects an analog microphone for audio capture (microphone) |
| Base board ACON4 | Speaker Interface (Left Channel) | 2P connector, SPL+ / SPL- | Connects the left-channel speaker for audio playback (speaker) |
| Base board ACON5 | Speaker Interface (Right Channel) | 2P connector, SPR+ / SPR- | Connects the right-channel speaker for audio playback (speaker) |
| Base board J2 | DMIC Interface | FPC connector | Connects a digital microphone for audio capture (DMIC) |
| Base board CON1 | Debug UART Interface | 4P 2.0mm, TTL level, baud rate 115200, GND / RX / TX | Debug serial port on the base board; connect an SGS Debug Tool board to view boot logs and enter the U-Boot command line (SGS Debug Tool board, Windows PC) |
| Base board JPC1 | GPIO Expansion Header | 2×8 pin header 2.54 | Routes signals such as GPIO for peripheral expansion (Dupont wires, expansion modules) |
| Base board JPC2 | Debug Header | 2×8 pin header 2.54 | Debug signal header (refer to the schematic) |
| Base board J3 | IRCUT Interface | 2P 1.25, IROUT+ / IROUT- / GND | Connects the IRCUT (IR-CUT switcher) |
| Base board GC2 | RTC Battery Pads | 2P pads, BETTERY_RTC / GND | Solder an RTC battery here to maintain the system clock after power loss (RTC battery) |
| Base board ECON2 | Reserved Connector | 4P 1.25 | Reserved connector (refer to the schematic) |
| Base board ANT | WiFi Antenna Connector | u.FL, RF / GND | Connects a WiFi antenna (WiFi antenna) |
| Base board UW1 | WiFi Module Socket (Reserved) | Module socket | Reserved for a WiFi module (refer to the schematic) |
| Base board M1 | Board-to-board Connector | 100P board-to-board (DF40 series), audio / Ethernet / USB signals | Mates with main board M3 to route audio, Ethernet, USB, and other signals from the base board to the main board |
| Base board M2 | Board-to-board Connector | 100P board-to-board (DF40 series), MIPI camera / SD signals | Mates with main board M1 to route camera, SD, and other signals from the base board to the main board |

---

## 2. Preparation

### 2.1 Install Docker

**Step 1: Install dependencies**

    sudo apt-get update && sudo apt-get install -y qemu-user-static binfmt-support docker.io

**Step 2: Verify aarch64 cross-architecture support**

    update-binfmts --display | grep "aarch64"

Expected output:

    qemu-aarch64 (enabled):
     interpreter = /usr/libexec/qemu-binfmt/aarch64-binfmt-P

If not enabled, run:

    sudo update-binfmts --enable

**Step 3: Configure Docker user permissions (root users can skip)**

Add the current user to the `docker` group to avoid needing `sudo` every time you run a `docker` command:

    sudo usermod -aG docker $USER

> **Note**: After running the above command, you need to log in again or run `newgrp docker` for the configuration to take effect.

### 2.2 Obtain Git Download Credentials

After registering an account on the [Comake community](https://www.comake.online), visit the [Comake User Center](https://www.comake.online/account) and note the following information for Git authentication:

- Email: Your Comake community registration email

    ![Register email](mymedia/login_en.png)

- Token: Generated by clicking the "Get Download Credentials" button on the "HTTP Credentials" page

    ![Get download credentials](mymedia/git-key_en.png)

### 2.3 Configure the Git Environment

1. Write the Git download credentials into your local `.netrc` file (this lets Git authenticate automatically using the credentials, without entering a username and password each time):

        echo "machine git.sigmastar.com.cn login <email> password <Token>" >> ~/.netrc
        chmod 600 ~/.netrc

    Example:

    ![Example of writing download credentials to the local .netrc file](mymedia/gitweb-key-example.png)

2. Install the `repo` multi-repository management tool (the download script uses it to fetch the SDK source code):

        sudo wget https://mirrors.tuna.tsinghua.edu.cn/git/git-repo -O /usr/bin/repo
        sudo chmod a+x /usr/bin/repo

3. Set Git global username and email:

        git config --global user.name "your username"
        git config --global user.email "your email"

---

## 3. Download the SDK

### 3.1 Clone the Download Script

```bash
git clone -b D2Pro https://git.sigmastar.com.cn:9090/sigmastar/download_scripts.git
cd download_scripts
```

### 3.2 Linux SDK

The Linux SDK provides a streamlined 32-bit Linux system (no desktop), suitable for productization deployment, resource-constrained scenarios, or cases where a graphical interface is not needed. The Linux SDK also supports directly downloading precompiled firmware images, with no local compilation required.

**Quick start:**

```bash
# One-click download of all resources (Docker image, toolchain, SDK, toolset, etc.)
bash D2Pro_linux_setup.sh all
```

Directory structure after running `all`:

```
.
├── D2Pro_linux_setup.sh
├── docker_versions.yaml
├── docs/                # Documentation
├── hw_ref_design/       # Hardware reference design
├── image/               # Precompiled firmware image (images.tar.gz)
├── sgs_model_zoo/       # Algorithm model library
├── SourceCode/          # SDK source code (see Chapter 4)
│   ├── boot/
│   ├── kernel/
│   ├── optee/
│   ├── project/
│   └── sdk/
└── tools/               # SDK toolset
    ├── BWLATool/
    ├── CalibrationTool/
    ├── CVTool/
    ├── EmmcTool/
    ├── FilterTableTool/
    ├── FlashTool/
    ├── GenScalerTbl/
    ├── IQTool/
    ├── MakeBin/
    ├── PQTool/
    ├── STRGraphTool/
    ├── SystemTool/
    ├── tftpd/
    ├── ToolChain/        # Cross-compilation toolchain
    ├── UartBurnTool/
    ├── usb_factory_tool/ # USB firmware upgrade tool (USB Factory Tool)
    └── ...
```

**Command reference:**

| Command | Description |
|---------|-------------|
| `bash D2Pro_linux_setup.sh list_version` | View available release version numbers |
| `bash D2Pro_linux_setup.sh all` | Download the latest release version of all resources in one step |
| `bash D2Pro_linux_setup.sh all <version>` | Download all resources of a specific release version in one step |
| `bash D2Pro_linux_setup.sh docker` | Download the latest version of the Docker image |
| `bash D2Pro_linux_setup.sh docker <version>` | Download a specified release version of the Docker image |
| `bash D2Pro_linux_setup.sh sdk_toolchains` | Download the cross-compilation toolchain |
| `bash D2Pro_linux_setup.sh sdk` | Download the latest release version of the SDK source code |
| `bash D2Pro_linux_setup.sh sdk <version>` | Download a specified release version of the SDK source code |
| `bash D2Pro_linux_setup.sh image` | Download the latest release version of the flashing firmware |
| `bash D2Pro_linux_setup.sh image <version>` | Download a specified release version of the flashing firmware |
| `bash D2Pro_linux_setup.sh list_tools` | View the list of available tools |
| `bash D2Pro_linux_setup.sh tools` | Download all tools |
| `bash D2Pro_linux_setup.sh tools <tool_name>` | Download a single tool |
| `bash D2Pro_linux_setup.sh model_zoo` | Download the latest release version of the algorithm model library |
| `bash D2Pro_linux_setup.sh model_zoo <version>` | Download a specified release version of the algorithm model library |
| `bash D2Pro_linux_setup.sh docs` | Download the latest release version of the documentation |
| `bash D2Pro_linux_setup.sh docs <version>` | Download a specified release version of the documentation |
| `bash D2Pro_linux_setup.sh hw_ref_design` | Download hardware reference design materials |
| `bash D2Pro_linux_setup.sh build_image` | Build the system image using the Docker image of the corresponding SDK release version |
| `bash D2Pro_linux_setup.sh build_image <version>` | Build the system image using the Docker image of a specified SDK release version |

**Using the `latest` Parameter:**

Pass `latest` as `<version>` to fetch the latest code under development instead of a pinned release version:

| Command | `latest` behavior |
|---------|-------------------|
| `bash D2Pro_linux_setup.sh all latest` | Download the latest of all resources in one step |
| `bash D2Pro_linux_setup.sh docker latest` | Download the latest Docker image |
| `bash D2Pro_linux_setup.sh sdk latest` | Download the latest SDK source code |
| `bash D2Pro_linux_setup.sh image latest` | Download the latest release version of the flashing firmware (equivalent to omitting `<version>`) |
| `bash D2Pro_linux_setup.sh model_zoo latest` | Download the latest algorithm model library |
| `bash D2Pro_linux_setup.sh docs latest` | Download the latest release version of the documentation (equivalent to omitting `<version>`) |
| `bash D2Pro_linux_setup.sh build_image latest` | Build the system image using the latest Docker image |

---

## 4. SDK Directory Structure

After the download completes, the `SourceCode/` directory structure is as follows:

```
SourceCode/
├── boot/                # U-Boot bootloader
│   ├── cmd/             #   U-Boot commands provided by SGS (estar.c handles system upgrade)
│   ├── configs/         #   Project configuration file (infinity6f_comake_d2pro_defconfig)
│   └── drivers/         #   Peripheral drivers provided by SGS
│
├── kernel/              # Linux kernel
│   ├── arch/            #   Architecture-related code
│   │   └── arm/         #   ARM 32-bit: device tree boot/dts/infinity6f-comake-d2pro.dts and config configs/infinity6f_comake_d2pro_defconfig
│   ├── drivers/         #   Peripheral drivers provided by SGS
│   └── modules/         #   Kernel modules (.ko) generated by the build
│
├── optee/               # OP-TEE trusted execution environment
│   ├── optee_os/        #   TEE OS source code
│   ├── optee_client/    #   Client library
│   └── optee_examples/  #   Examples
│
├── project/             # Build and packaging entry point
│   ├── board/           #   Board-level files (IPL, U-Boot, TF-A, OP-TEE images, partition tables, IQ files, IPU firmware, etc.)
│   ├── configs/         #   defconfig configuration files
│   ├── image/           #   Image configuration files, tools, and scripts (output in output/images/)
│   ├── kbuild/          #   Kernel kbuild integration (kernel_mod_list decides which .ko files are packaged)
│   ├── release/         #   SDK libraries and header files
│   ├── scripts/         #   Kernel kbuild scripts and scripts/sgs tool scripts
│   └── tools/           #   Precompiled toolchains and debug/production tools
│
└── sdk/                 # Contains mi_sdk, sensor driver, demo apps, and other code
    ├── driver/          #   SensorDriver: sensor driver source code
    └── verify/          #   Sample applications and required components
        ├── common/          #   Components required by most sample applications
        ├── prebuild_libs/   #   Third-party/prebuilt libraries required by some samples
        ├── sample_code/     #   Demo code (organized by module under source/i6f)
        └── release_feature/ #   Release feature demos (dla, etc.)
```

---

## 5. Building Firmware

After the download completes, use the script to build with one click:

### 5.1 Linux SDK

```bash
# Build the 32-bit Linux system image
bash D2Pro_linux_setup.sh build_image
```

The `SgsUsbImage_<timestamp>.bin` (e.g., `SgsUsbImage_202612071632.bin`) generated in the `SourceCode/project/image/output/images` directory is the USB upgrade package. See [Firmware Upgrade](#6-firmware-upgrade) for how to create and use it.

---

## 6. Firmware Upgrade

### 6.1 Hardware Wiring

![Development board hardware wiring diagram](mymedia/fig1-6_four_camera_connection.png)

1. Connect the base board J1 Type-C power connector to a 5V/2A power adapter (the kit can only be powered by 5V through base board J1; do not power the board from a computer USB port).
2. Connect one end of a USB data cable to the main board J1 Type-C debug / burning interface and the other end to the PC (main board J1 is for debugging / burning only and cannot power the board).
3. Connect the camera FPC cables to the base board SJ1, SJ2, SJ3, and SJ4 MIPI camera interfaces (with the blue side of the cables facing up; VB base boards have no SJ1).
4. Connect the MIPI screen FPC cable to the base board JP163 MIPI DSI screen interface (insert the gold fingers fully and keep them flush to avoid short circuits).
5. Connect the DMIC cable to the base board J2 DMIC interface (the connector is located on the back of the development board; the blue side of the cable faces up).
6. Connect the left and right channel speakers to the base board ACON4 and ACON5 speaker interfaces, and connect the analog microphone to the base board ACON1 microphone interface.

### 6.2 Serial Connection

The serial port is the most basic debugging method for embedded development. It can be used when there is no network or when the system has not yet booted. The example below uses MobaXterm:

1. Connect the SGS Debug Tool board to the base board CON1 debug serial port (4P 2.0mm, TTL level; the main board CN1 debug serial port can also be used), and connect the Type-A USB port of the Debug Tool board to Windows.

    ![Serial connection diagram](mymedia/fig1-5_uart_debug_connection_en.svg)

2. Open MobaXterm, click Session and then Serial. Choose the Serial Port according to the Device Manager (e.g., COM4) and set Speed (bps) to 115200. Click OK to open the serial connection.

    ![MobaXterm serial configuration](mymedia/mobaxterm.png)

### 6.3 Enter USB Upgrade Mode

Depending on the current state of the eMMC, choose the corresponding method to put the board into USB upgrade mode:

- **Blank chip upgrade**: The flash is in its factory-blank state, with no bootable Boot, Kernel, or other system firmware on the board. The board is in USB download mode by default after power-on (the serial port prints `Start USB Mode`); plug the USB cable into the main board J1 Type-C debug / burning interface, and the PC will recognize the device directly.

- **Non-blank chip upgrade**: Bootable Boot, Kernel, and other system firmware already exist on the flash.

    1. Open a serial console and use the SGS Debug Tool board to connect to the base board CON1 (or main board CN1) debug serial port (baud rate 115200).
    2. Hold down the Enter key on the computer keyboard before powering on the board to enter U-Boot, and type `ufu` to enter USB upgrade mode.

- **Forced upgrade**: If abnormal firmware prevents you from entering the U-Boot console, use the SGS Flash Tool to burn the U-Boot image again through the debug serial port (base board CON1 or main board CN1); after U-Boot is restored, perform the USB upgrade as for a non-blank chip.

### 6.4 Full Firmware Package Upgrade

The USB upgrade package must be created after the full build (Chapter 5) is complete: first make sure that `auto_update.txt`, `scripts/`, and the partition images have been generated under `SourceCode/project/image/output/images/`, then run the following script in the `SourceCode/project` directory (`-f 1` means a full upgrade without interaction). The generated package is located at `SourceCode/project/image/output/images/SgsUsbImage_<timestamp>.bin` (the timestamp is the actual generation time, e.g., `SgsUsbImage_202612071632.bin`):

```bash
cd SourceCode/project
./image/makefiletools/script/make_usb_factory_sgs.sh -f 1 \
    -i IPL.USB_UPD.ext_DDR4_3200_GDAC_BGA2.VOLTAGE_IDAC.DDRTRAIN.bin \
    -u u-boot-nor.bin
```

`-i` selects the IPL file under `board/i6f/boot/usb/upgrade/ipl/` according to the DDR, and `-u` selects the U-Boot file under `board/i6f/boot/usb/upgrade/uboot/` according to the boot medium (D2Pro boots from NOR); `-u` must match the medium of the images being built, otherwise burning will fail.

Open "USB_Factory_Tool_1.0.0.13.exe" (located in the `tools/usb_factory_tool/exe/` directory), select `SgsUsbImage_<timestamp>.bin`, wait until all connected devices have been recognized, and click "Start upgrade" to start the full package upgrade. When the progress bar reaches 100%, the upgrade is complete and the development board automatically reboots into the new system; when finished, click "Stop upgrade" manually to end the operation.

![Full firmware package upgrade](mymedia/s4-1-2_usb_factory_tool_2_en.png)

### 6.5 Single-Partition Upgrade

1. Create the upgrade package without the `-f 1` parameter. When the script prompts `Full or Optional Upgrade ? (Y/N)`, enter `N` and select the partitions to upgrade one by one as prompted.

2. Open "USB_Factory_Tool_1.0.0.13.exe", select this upgrade package, and click "Start upgrade" after the device is recognized; only the selected partitions are upgraded.

3. The tool supports Auto / Manual modes. In Auto mode, no USB device needs to be selected; to upgrade only specified devices, switch to Manual mode, select the devices, and then start the upgrade.

    ![Single-partition upgrade](mymedia/s4-1-2_usb_factory_tool_3_en.png)

### 6.6 Verification

**Linux SDK:** After the upgrade completes, keep the serial terminal connected (baud rate 115200) and power cycle or reset the board; the serial port outputs the U-Boot and Kernel logs in sequence, and when the `/ #` prompt finally appears and Linux user space is entered, the upgrade has succeeded.

> At this point, you have successfully run through the complete development workflow of the Comake Pi D2Pro.

---

## 7. Git Web Platform Usage Guide

### 7.1 Log In to Git Web

1. Open a browser and visit [Git Web](https://git.sigmastar.com.cn:9090/user/login)

2. Enter your login credentials

    ![Enter your login credentials](mymedia/gitweb-login_en.png)

    - **Username**: The email used when registering your Comake account
    - **Password**: Your Comake community account password

3. Click the "Log In" button

> If login fails, please confirm that your Comake community account is activated and that the username and password are entered correctly.

### 7.2 Browse Repositories

After logging in, click "Explore" in the top navigation bar to view all publicly available code repositories. You can also search for a repository name directly using the search bar.

On the repository page you can view:

- File directory and contents
- Commit history
- Tags and Releases
- Branch list

### 7.3 Clone a Repository

On the repository page, click the "Copy URL" button to copy the HTTPS address:

```bash
git clone https://git.sigmastar.com.cn:9090/<namespace>/<repo-name>.git
```

After running it, enter your login credentials:

- **Username**: Your Comake community registration email
- **Password**: Your Comake community account password

### 7.4 Download an Archive

If you prefer not to use the Git command line, you can download the code archive directly: go to the repository page, click "...", then choose Download ZIP or Download TAR.GZ.

![Download archive](mymedia/gitweb-download_en.png)

### 7.5 Update Local Code

When a repository on the platform is updated, run the following in your local repository directory:

```bash
git pull
```

### 7.6 Submit Feedback (Issues)

Issues are your channel for reporting problems to the Sigmastar technical team. You can submit via issues:

- **Bug reports**: Errors in code or documentation
- **Feature suggestions**: Features you'd like added or improved
- **Technical inquiries**: Technical problems encountered during use

#### 7.6.1 Create an Issue

1. Log in and go to the target repository
2. Click the "Issues" tab at the top
3. Click "New Issue"

    ![Create an issue](mymedia/gitweb-issue-1_en.png)

4. Fill in the issue

    - **Title**: A brief summary of the problem (e.g. "XXX sample fails to compile on Linux")
    - **Description**: A detailed description of the problem (refer to the template below)

5. Click the "Create Issue" confirmation button

    ![Fill in the issue](mymedia/gitweb-issue-2_en.png)

#### 7.6.2 Issue Description Template

We recommend filling in the following template so the technical team can quickly locate and address the problem:

```markdown
### Issue Type
<!-- Please choose: Bug report / Feature suggestion / Technical inquiry -->

### Environment Information
- Operating system:
- Code version / Tag:
- Toolchain version (if applicable):

### Problem Description
<!-- Please describe the problem you encountered in detail -->

### Steps to Reproduce (required for Bugs)
1.
2.
3.

### Expected Behavior
<!-- Describe the correct behavior you expect -->

### Actual Behavior
<!-- Describe the behavior you actually observed -->

### Additional Information
<!-- You may attach logs, screenshots, command-line output, etc. -->
```

#### 7.6.3 Tracking Issue Progress

After submitting an issue, you can:

- Communicate with Sigmastar technical staff via comments on the issue page
- When the issue is marked "Closed," it means the problem has been resolved
