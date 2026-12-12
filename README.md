# Acer Laptops — Insyde BIOS Crisis Recovery Mode Guide

A technical reference and step-by-step guide for recovering bricked or non-booting Acer laptops using **Insyde UEFI Crisis Recovery Mode**.

> Currently covering the **Acer Nitro V Series (`V15` / `V16` / `V16S` / `V17` — AMD & Intel)**, structured to expand to additional Acer laptop models and series over time.

> [!NOTE]
> **Verification Status:** Only **`ANV16-41` (`JH6FHx64.fd`)** has been physically verified on hardware so far. All other Crisis Recovery filenames in this guide were extracted directly from each BIOS image's PEI (`PcdPeim`) recovery table and are expected to work, though they have not yet been hardware-tested.

---

## Table of Contents

1. [Supported Models & Crisis Recovery Filenames](#1-supported-models--crisis-recovery-filenames)
   - [Acer Nitro V Series (V15 / V16 / V16S / V17)](#acer-nitro-v-series-v15--v16--v16s--v17)
2. [Extracting the BIOS Image (`.fd` / `.bin`) from Acer's `.exe`](#2-extracting-the-bios-image-fd--bin-from-acers-exe)
   - [Method A: Standard Extraction Using 7-Zip](#method-a-standard-extraction-using-7-zip)
   - [Method B: Special Case — Insyde Single-Package (H2OFFT) `.exe` (`-extrfd`)](#method-b-special-case--insyde-single-package-h2offt-exe--extrfd)
3. [Preparing the Crisis Recovery USB](#3-preparing-the-crisis-recovery-usb)
4. [Triggering Crisis Recovery Mode](#4-triggering-crisis-recovery-mode)
5. [FAQ & Troubleshooting](#5-faq--troubleshooting)
6. [Contributing, Community & Verification Reports](#6-contributing-community--verification-reports)
7. [Disclaimer](#7-disclaimer)

---

## 1. Supported Models & Crisis Recovery Filenames

### Acer Nitro V Series (V15 / V16 / V16S / V17)

#### AMD Variants

| Model / Folder | Source BIOS File | BVDT / Platform ID | Crisis Recovery Filename | Status |
| :--- | :--- | :--- | :--- | :--- |
| **ANV15-41** | `ZYT.fd` | `V1.52` / `ZYT1` | `ZYT.fd` | ⏳ Not verified (firmware-extracted) |
| **ANV15-42** | `ZYTA.fd` | `V1.26` / `ZYTA` | `ZYTA.fd` | ⏳ Not verified (firmware-extracted) |
| **ANV15-A31** | `ZKB.fd` | `V1.05` / `ZKB` | `ZKB.fd` | ⏳ Not verified (firmware-extracted) |
| **ANV16-41** | `abobios.bin` | `V1.05` / `JH6FH` | `JH6FHx64.fd` | **✅ Verified (hardware-tested)** |
| **ANV16-42** | `KH62H.bin` / `KH62H_1.11.bin`<br>`KH62K.bin` | `V1.11–V1.15` / `KH62H` (Phoenix)<br>`V1.15` / `KH62K` (Strix/Krackan) | `KH62Hx64.fd`<br>`KH62Kx64.fd` | ⏳ Not verified (firmware-extracted) |
| **ANV16-61** | `KH62H.bin`<br>`KH62K.bin` | `V1.15` / `KH62H` (Phoenix)<br>`V1.15` / `KH62K` (Strix/Krackan) | `KH62Hx64.fd`<br>`KH62Kx64.fd` | ⏳ Not verified (firmware-extracted) |
| **ANV16-A31** | `ZKPf.fd`<br>`ZKP2f.fd` | `V1.05` / `ZKP`<br>`V1.05` / `ZKP2` (Phoenix) | `ZKP.fd`<br>`ZKP2.fd` | ⏳ Not verified (firmware-extracted) |
| **ANV16S-41** | `ZPQf.fd`<br>`ZPQ2f.fd` | `V1.14` / `ZPQ` (Strix/Krackan)<br>`V1.14` / `ZPQ2` (Phoenix) | `ZPQ.fd`<br>`ZPQ2.fd` | ⏳ Not verified (firmware-extracted) |
| **ANV16S-61** | `ZPQf.fd`<br>`ZPQ2f.fd` | `V1.14` / `ZPQ` (Strix/Krackan)<br>`V1.14` / `ZPQ2` (Phoenix) | `ZPQ.fd`<br>`ZPQ2.fd` | ⏳ Not verified (firmware-extracted) |
| **ANV17-41** | `KH62H.bin`<br>`KH62K.bin` | `V1.15` / `KH62H` (Phoenix)<br>`V1.15` / `KH62K` (Strix/Krackan) | `KH62Hx64.fd`<br>`KH62Kx64.fd` | ⏳ Not verified (firmware-extracted) |
| **ANV17-61** | `KH62H.bin`<br>`KH62K.bin` | `V1.15` / `KH62H` (Phoenix)<br>`V1.15` / `KH62K` (Strix/Krackan) | `KH62Hx64.fd`<br>`KH62Kx64.fd` | ⏳ Not verified (firmware-extracted) |

#### Intel Variants

| Model / Folder | Source BIOS File | BVDT / Platform ID | Crisis Recovery Filename | Status |
| :--- | :--- | :--- | :--- | :--- |
| **ANV15-51** | `ZYPf.fd`<br>`ZYQf.fd` | `V1.53` / `ZYP` (32 MB ROM)<br>`V1.53` / `ZYQ` (16 MB ROM) | `ZYP.fd`<br>`ZYQ.fd` | ⏳ Not verified (firmware-extracted) |
| **ANV15-52** | `ZYPf.fd`<br>`ZYQf.fd` | `V1.53` / `ZYP` (32 MB ROM)<br>`V1.53` / `ZYQ` (16 MB ROM) | `ZYP.fd`<br>`ZYQ.fd` | ⏳ Not verified (firmware-extracted) |
| **ANV16-71** | `abobios.bin` | `V1.11` / `KH62T` | `KH62TX64.fd` | ⏳ Not verified (firmware-extracted) |
| **ANV16-72** | `ZPI_V1_50.fd` | `V1.50` / `ZPI` | `ZPI.fd` | ⏳ Not verified (firmware-extracted) |
| **ANV16S-71** | `abobios.bin` | `V1.06` / `KH63U` | `KH63UX64.fd` | ⏳ Not verified (firmware-extracted) |
| **ANV17-I31** | `ME_BIOS.bin` | `Sportswagon-V1.11` / `Sportswagon_RTH` | `Crisis.bin` | ⏳ Not verified (firmware-extracted) |

---

## 2. Extracting the BIOS Image (`.fd` / `.bin`) from Acer's `.exe`

Acer distributes BIOS updates as Windows `.exe` packages inside a `.zip` archive. For Crisis Recovery, you do **not** run the installer—you need to extract the underlying **`.fd` or `.bin` firmware image** (matching the **Source BIOS File** column in the tables above).

### Method A: Standard Extraction Using 7-Zip

1. Download the official BIOS `.zip` package for your exact model from the Acer Support website and extract it.
2. Install **[7-Zip](https://www.7-zip.org/)** if you do not already have it.
3. Right-click the BIOS update `.exe` file → **7-Zip** → **Extract to `"<folder_name>\"`** (or **Open archive**).
4. Open the extracted folder and locate the **`.fd`** or **`.bin`** BIOS image file listed in the **Source BIOS File** column for your model.
   - If the `.fd` or `.bin` file is visible right away, proceed directly to [Section 3: Preparing the Crisis Recovery USB](#3-preparing-the-crisis-recovery-usb).
   - If you **do not** see any `.fd` or `.bin` file and instead see PE sections (`.text`, `.rsrc`, `.data`, `[0]`, `CERTIFICATE`), follow **Method B** below.

---

### Method B: Special Case — Insyde Single-Package (H2OFFT) `.exe` (`-extrfd`)

When you open certain Insyde BIOS `.exe` files with 7-Zip and only see raw PE executable sections (`.text`, `.rsrc`, `.data`, `.rdata`, `.pdata`, `[0]`, `CERTIFICATE`) instead of the BIOS image, the file is an **Insyde Single-Package (H2OFFT)** executable with the firmware embedded inside:

![7-Zip showing PE sections inside an Insyde Single-Package BIOS executable](assets/7zip-pe-sections.png)

In this case, you can extract the `.fd` / `.bin` files directly **without flashing anything** using the `-extrfd` flag.

#### 1. Open PowerShell as Administrator
1. Press the **Windows** key (or open the Start Menu) and type `PowerShell`.
2. Right-click **Windows PowerShell** (or **Windows Terminal**) and select **Run as administrator**.
3. Click **Yes** when prompted by User Account Control (UAC).

#### 2. Navigate to the Folder Containing the BIOS `.exe`
1. Open **File Explorer** and locate the folder containing the **original single-file BIOS `.exe`** (do **not** use the folder you extracted with 7-Zip).
2. Click the address bar at the top and copy the full folder path (or right-click the folder and select **Copy as path**).
3. In the Administrator PowerShell window, run `cd` followed by the copied path in quotes:

```powershell
cd "C:\Path\To\Your\BIOS\Folder"
```
*(Example: `cd "C:\Users\YourName\Downloads\BIOS"`)*

#### 3. Create the Output Folder and Extract the BIOS Image
Run the following commands, replacing `BIOS_Flasher.exe` with your actual BIOS `.exe` filename:

```powershell
mkdir .\extracted_fd -Force
.\BIOS_Flasher.exe -extrfd .\extracted_fd
```

- **Generic format:** `.\<BIOS_EXE_NAME>.exe -extrfd .\extracted_fd`
- **Safe to run:** The `-extrfd` switch **only unpacks** the embedded `.fd` / `.bin` files into the `extracted_fd` folder—it does **not** start a BIOS flash.

#### 4. Find Your Extracted Files
Once the command finishes, open the **`extracted_fd`** folder inside your BIOS directory to find your extracted **`.fd`** or **`.bin`** firmware file(s).

> [!TIP]
> If a relative path (`.\extracted_fd`) gives an error on certain H2OFFT versions, specify the full output path instead:
> ```powershell
> .\BIOS_Flasher.exe -extrfd "C:\Path\To\Your\BIOS\Folder\extracted_fd"
> ```

---

## 3. Preparing the Crisis Recovery USB

> [!IMPORTANT]
> **Do not strip headers or modify the BIOS image.**  
> Every binary listed in the tables above starts with `MZ` and contains the Insyde `$_IFLASH_BIOSIMG` + `$_IFLASH_BIOSCER` capsule required by `CrisisRecoveryPei` and `FirmwareAuthenticationPei`. Copy and rename the source `.fd` / `.bin` file **directly** to the exact **Crisis Recovery Filename** shown in the table.

1. **Format the USB Drive:** Format a USB flash drive using the **MBR** partition scheme with a single **FAT32** primary partition.
2. **Rename the BIOS Image:** Copy your extracted `.fd` or `.bin` file and rename it to the exact **Crisis Recovery Filename** for your model from [Section 1](#1-supported-models--crisis-recovery-filenames).
3. **Place in the Root Directory:** Place the renamed file(s) directly in the **root directory** of the FAT32 USB drive (`\` — **not** inside any subfolder).
4. **No Extra Flasher Files Needed:** Utility files such as `H2OFFT-Wx64.exe`, `.dll`, `.sys`, `InterToolx64.efi`, or `platform.ini` are **not** used during Crisis Recovery and do not need to be copied to the USB drive.

### Dual-Image Packages (`KH62H`/`KH62K`, `ZKP`/`ZKP2`, `ZPQ`/`ZPQ2`, `ZYP`/`ZYQ`) — Recommended Approach

Some BIOS packages contain **two** separate firmware images for different motherboard/SoC revisions or SPI ROM sizes:
- Rename **each** file to its own corresponding Crisis Recovery filename (**never swap names** between the two images) and place **both** files side-by-side in the USB root directory (for example: `KH62Hx64.fd` + `KH62Kx64.fd`, `ZKP.fd` + `ZKP2.fd`, `ZPQ.fd` + `ZPQ2.fd`, or `ZYP.fd` + `ZYQ.fd`).
- Because `FatPei` / `PcdPeim` looks up only the single hardcoded filename matching your specific motherboard revision and ignores other files, placing both files on the USB will likely work automatically without needing to identify your board revision beforehand.

---

## 4. Triggering Crisis Recovery Mode

> [!WARNING]
> **Never interrupt power during BIOS recovery.** Make sure the AC adapter is firmly connected and the battery has sufficient charge before starting.

1. Plug in the **AC power adapter** and ensure the battery has **>25% charge**.
2. **Power off** the laptop completely (hold the Power button for ~10 seconds if the system is stuck/unresponsive).
3. Insert the prepared **FAT32 Crisis Recovery USB** drive into a USB-A port on the laptop.
4. Press and hold **`Fn + Esc`**, then press the **Power** button while continuing to hold **`Fn + Esc`**.
5. Release **`Fn + Esc`** once the **USB drive activity LED starts blinking** (fans may also spin up to full speed).
6. **Wait without interrupting power** until the recovery flash completes and the laptop reboots automatically.

---

## 5. FAQ & Troubleshooting

### My Acer Nitro has a black screen / no POST after a BIOS update. Will Crisis Recovery fix it?
In most failed-flash cases, yes—as long as the UEFI **Boot Block / PEI** region on the SPI flash chip is still intact, Insyde Crisis Recovery (`Fn + Esc`) can re-flash the BIOS from a FAT32 USB drive without needing an external SPI programmer. If the laptop shows zero power response, fans never react, and the USB drive is never polled even after trying different ports/drives, hardware SPI reprogramming may be required.

### Why does 7-Zip only show `.text`, `.rsrc`, `.data`, `[0]`, and `CERTIFICATE` instead of a `.fd` or `.bin` file?
That means Acer packaged the update as an **Insyde Single-Package (H2OFFT)** executable rather than a self-extracting archive. Do not use the files extracted by 7-Zip—follow [Method B (`-extrfd`)](#method-b-special-case--insyde-single-package-h2offt-exe--extrfd) to unpack the real `.fd` / `.bin` firmware image safely via PowerShell without triggering a flash.

### The USB activity LED isn't blinking when holding `Fn + Esc`. What should I check?
* **Partition style & filesystem:** Verify the USB drive uses **MBR** (not GPT) with a single **FAT32** primary partition (not exFAT or NTFS). Smaller-capacity **USB 2.0** flash drives (4 GB – 32 GB) tend to be the most reliable with UEFI `FatPei`.
* **Exact filename & path:** Double-check that the file is in the **root directory (`\`)** of the USB drive—not inside a folder—and that Windows File Explorer didn't accidentally create a double extension (e.g., `JH6FHx64.fd.bin`).
* **Try another USB-A port:** Test each USB-A port on the laptop; some ports initialize earlier during PEI recovery than others.
* **Power & key timing:** Ensure the **AC adapter is plugged in**, battery charge is **>25%**, the laptop is completely powered off (hold Power for ~10 s first), and **`Fn + Esc` is held down before** pressing the Power button.

### Should I strip the `MZ` header or edit the `.fd` / `.bin` file before copying it to the USB?
**No.** Keep the extracted file completely untouched. `CrisisRecoveryPei` and `FirmwareAuthenticationPei` expect the original Insyde capsule (`MZ` header + `$_IFLASH_BIOSIMG` + `$_IFLASH_BIOSCER`)—only rename the file to the exact **Crisis Recovery Filename** listed for your model.

### My BIOS download contains two firmware images (`KH62H`/`KH62K`, `ZKP`/`ZKP2`, `ZPQ`/`ZPQ2`, `ZYP`/`ZYQ`). Which one should I use?
You do not need to guess your motherboard revision beforehand. Rename **each** file to its own matching Crisis Recovery filename (never swap names between the two) and copy **both files side-by-side** to the FAT32 USB root directory. `FatPei` / `PcdPeim` will read only the filename hardcoded for your board and ignore the other.

---

## 6. Contributing, Community & Verification Reports

If you successfully tested Crisis Recovery on one of the `Not verified` models above—or want to add support for another Acer laptop series—feel free to open a **GitHub Issue / Pull Request** or share your results in the community discussion thread with:

- **Exact laptop model** (e.g., `ANV16-42`, `PHN16-71`, etc.)
- **BIOS version & source filename**
- **Confirmed Crisis Recovery filename and test result**

**Community Discussion:**
- Reddit Thread & User Reports: **[Acer Nitro V Crisis Recovery Guide Discussion](<[REDDIT_POST_URL](https://www.reddit.com/r/AcerNitro/comments/1yj3bid/guide_how_to_unbrick_acer_nitro_v15_v16_v16s_v17/)>)**

---

## 7. Disclaimer

All firmware analyses and instructions in this repository are provided strictly for educational and recovery purposes **"AS IS"**, without warranty of any kind. Performing BIOS recovery carries inherent risk if power is interrupted or an incorrect image is used. The authors and contributors assume no responsibility for hardware damage or data loss. Proceed at your own risk.
