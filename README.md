# **console_detect - Linux ARM64 Device Detection Tool**

A device information detection utility for the dArkOS project. It automatically identifies handheld gaming devices and outputs their hardware configuration information.  Respectfully forked from https://github.com/lcdyk0517/console-detect

## **Features**

- Automatically detects the device model.
- Retrieves screen resolution.
- Identifies joystick configuration (single joystick / dual joysticks / no joystick).
- Retrieves hotkey type.
- Reads screen rotation angle.
- Identifies LED type.
- Retrieves OTG type (auto/manual).
- Retrieves volume button type (ADC/GPIO).
- Detects operating system version (ArkOS4Clone/dArkOS4Clone/NULL).

## **Compilation**

### **Native Compilation (x86_64)**

```bash
make native
# or
make
```

### **ARM64 Cross-Compilation**

```bash
make arm64
# or
make CROSS=1
```

### **Installation**

```bash
sudo make install
```

The program will be installed to `/usr/local/bin/console_detect`.

## **Usage**

### **Basic Usage**

```bash
./console_detect
```

Example output:

```plaintext
========== Device Information ==========
Device Name:       r36s
Screen Resolution: 640 x 480
Joystick Count:    2
Hotkey Type:       happy5
Screen Rotation:   0 degrees
LED Type:          unsupported
OTG Type:          auto
Volume Button:     adc
OS Version:        ArkOS4Clone
=========================================
```

### **Command-Line Options**

| Short Option | Long Option    | Description                                     |
| ------------ | -------------- | ----------------------------------------------- |
| `-h`         | `--help`       | Display help information                        |
| `-j`         | `--json`       | Output in JSON format                           |
| `-s`         | `--shell`      | Output as Shell variables                       |
| `-n`         | `--name`       | Output device name only                         |
| `-r`         | `--resolution` | Output resolution only (format: width x height) |
| `-k`         | `--joystick`   | Output joystick count only                      |
| `-t`         | `--hotkey`     | Output hotkey type only                         |
| `-o`         | `--rotation`   | Output screen rotation angle only               |
| `-l`         | `--led`        | Output LED type only                            |
| `-O`         | `--otg`        | Output OTG type only                            |
| `-v`         | `--volume`     | Output volume button type only                  |
| `-b`         | `--bootini`    | Output device name detected from boot.ini only  |
| `-V`         | `--version`    | Output operating system version only            |

### **Output Format Examples**

#### **JSON Format (**`-j`**)**

```bash
./console_detect -j
```

```json
{
  "device_name": "r36s",
  "screen_width": 640,
  "screen_height": 480,
  "joystick_count": 2,
  "hotkey_type": "happy5",
  "rotation": 0,
  "led_type": "unsupported",
  "otg_type": "auto",
  "volume_type": "adc",
  "os_version": "ArkOS4Clone"
}
```

#### **Shell Variable Format (**`-s`**)**

```bash
./console_detect -s
```

```plaintext
DEVICE_NAME=r36s
SCREEN_WIDTH=640
SCREEN_HEIGHT=480
JOYSTICK_COUNT=2
HOTKEY_TYPE=happy5
SCREEN_ROTATION=0
LED_TYPE=unsupported
OTG_TYPE=auto
VOLUME_TYPE=adc
OS_VERSION=ArkOS4Clone
```

These variables can be used in Shell scripts:

```bash
eval $(./console_detect -s)
echo "Current Device: $DEVICE_NAME"
echo "Resolution: ${SCREEN_WIDTH}x${SCREEN_HEIGHT}"
```

#### **Individual Output Options**

```bash
# Get device name only
./console_detect -n
# Output: r36s

# Get screen resolution only
./console_detect -r
# Output: 640x480

# Get joystick count only
./console_detect -k
# Output: 2

# Get OTG type only
./console_detect -O
# Output: auto

# Get volume button type only
./console_detect -v
# Output: adc

# Get operating system version only
./console_detect -V
# Output: ArkOS4Clone
```

## **Configuration File**

The program reads the device name from `/boot/.console`.

If this file does not exist, it automatically parses the DTB filename from `/boot/boot.ini` to determine the device model, then writes the detected result to the `.console` file.

### **Manually Specifying a Device**

You can manually create the `/boot/.console` file:

```bash
echo "r36s" > /boot/.console
```

## **Operating System Version Detection**

The program reads the `PRETTY_NAME` field from `/etc/os-release` to identify the operating system version:

| `PRETTY_NAME` Value                  | Output         |
| ------------------------------------ | -------------- |
| `Ubuntu 19.10`                       | `ArkOS4Clone`  |
| `Debian GNU/Linux 13 (trixie)`       | `dArkOS4Clone` |
| Other values                         | `NULL`         |
| File does not exist or parsing fails | `Unknown`      |

## **Supported Devices**

The device configuration order matches the `Consoles` list in [dtb_selector.go](https://github.com/lcdyk0517/arkos4clone?utm_source=chatgpt.com), grouped by manufacturer.

**Column definitions:**

- Device ID: Internal device identifier.
- Resolution: Screen resolution category.
- Joysticks: Single, dual, or none.
- Hotkey Type: Hotkey configuration.
- Rotation: Screen rotation in degrees.
- LED Type: LED controller type.
- OTG Type: Automatic or manual.
- Volume Button: Volume button detection type.

### **YMC**

| Device ID | Resolution | Joysticks | Hotkey Type | Rotation | LED Type    | OTG Type | Volume Button |
| --------- | ---------- | --------- | ----------- | -------- | ----------- | -------- | ------------- |
| a10mini   | 480p       | None      | happy5      | 0        | unsupported | auto     |               |
| a10miniv4 | 540p       | None      | happy5      | 180      | unsupported | auto     |               |

### **UDT**

| Device ID | Resolution | Joysticks | Hotkey Type | Rotation | LED Type | OTG Type | Volume Button |
| --------- | ---------- | --------- | ----------- | -------- | -------- | -------- | ------------- |
| r36ultra  | 720p       | Dual      | happy5      | 0        | r36ultra | auto     |               |
| r36ultrax | 768p       | Dual      | happy5      | 0        | ws2812   | auto     |               |

### **AISLPC**

| Device ID | Resolution | Joysticks | Hotkey Type | Rotation | LED Type | OTG Type | Volume Button |
| --------- | ---------- | --------- | ----------- | -------- | -------- | -------- | ------------- |
| k36s      | 480p       | Single    | happy5      | 0        | mcu_led  | auto     |               |
| r36t      | 480p       | Single    | happy5      | 0        | mcu_led  | auto     |               |
| r36tmax   | 720p       | Dual      | happy5      | 0        | mcu_led  | auto     |               |

### **GUSGU**

| Device ID | Resolution | Joysticks | Hotkey Type | Rotation | LED Type | OTG Type | Volume Button |
| --------- | ---------- | --------- | ----------- | -------- | -------- | -------- | ------------- |
| h7        | 768p       | Single    | happy5      | 0        | ws2812   | auto     |               |

### **Lenovo**

| Device ID | Resolution | Joysticks | Hotkey Type | Rotation | LED Type | OTG Type | Volume Button |
| --------- | ---------- | --------- | ----------- | -------- | -------- | -------- | ------------- |
| go2       | 768p       | Single    | happy5      | 0        | ws2812   | auto     |               |

### **MagicX**

| Device ID | Resolution | Joysticks | Hotkey Type | Rotation | LED Type    | OTG Type | Volume Button |
| --------- | ---------- | --------- | ----------- | -------- | ----------- | -------- | ------------- |
| xu10      | 480p       | None      | happy5      | 0        | unsupported | auto     |               |

### **Batlexp**

| Device ID | Resolution | Joysticks | Hotkey Type | Rotation | LED Type    | OTG Type | Volume Button |
| --------- | ---------- | --------- | ----------- | -------- | ----------- | -------- | ------------- |
| g350      | 480p       | Dual      | happy5      | 0        | unsupported | auto     |               |

### **CoolBoy**

| Device ID | Resolution | Joysticks | Hotkey Type | Rotation | LED Type | OTG Type | Volume Button |
| --------- | ---------- | --------- | ----------- | -------- | -------- | -------- | ------------- |
| rs16      | 480p       | Dual      | happy5      | 0        | ws2812   | auto     |               |

### **Kinhank**

| Device ID | Resolution | Joysticks | Hotkey Type | Rotation | LED Type    | OTG Type | Volume Button |
| --------- | ---------- | --------- | ----------- | -------- | ----------- | -------- | ------------- |
| k36       | 480p       | Dual      | happy5      | 0        | unsupported | auto     |               |

### **Anbernic**

| Device ID | Resolution | Joysticks | Hotkey Type | Rotation | LED Type    | OTG Type | Volume Button |
| --------- | ---------- | --------- | ----------- | -------- | ----------- | -------- | ------------- |
| rg351mp   | 480p       | Dual      | select      | 0        | unsupported | auto     |               |
| rg351p    | 320p       | Single    | select      | 270      | unsupported | auto     |               |
| rg351v    | 480p       | Single    | happy5      | 0        | unsupported | auto     |               |

### **RetroBox**

| Device ID | Resolution | Joysticks | Hotkey Type | Rotation | LED Type    | OTG Type | Volume Button |
| --------- | ---------- | --------- | ----------- | -------- | ----------- | -------- | ------------- |
| rp1       | 480p       | Single    | happy5      | 0        | unsupported | auto     |               |

### **Powkiddy**

| Device ID | Resolution | Joysticks | Hotkey Type | Rotation | LED Type    | OTG Type | Volume Button |
| --------- | ---------- | --------- | ----------- | -------- | ----------- | -------- | ------------- |
| rgb10     | 320p       | Single    | select      | 270      | unsupported | auto     |               |
| rgbv10    | 320p       | None      | select      | 270      | unsupported | auto     |               |
| rgb10x    | 480p       | Single    | happy5      | 0        | unsupported | auto     |               |
| rgb10max1 | 854p480    | Dual      | happy5      | 270      | unsupported | auto     |               |
| rgb10max2 | 854p480    | Dual      | happy5      | 270      | unsupported | auto     |               |
| rgb20s    | 480p       | Dual      | happy5      | 0        | unsupported | auto     |               |

### **Clone R36s / Soysauce R36s**

The following DTB variants are not explicitly listed in `dtb_mapping`. During detection, the fallback mechanism in `read_boot_ini` maps them to `r36s` by default:

`rk3326-r36s-type1*` / `rk3326-r36s-type2*` / `rk3326-r36s-type3-panel*` / `rk3326-r36s-type5` / `rk3326-r36s-panel0~4*` / `rk3326-r36s-v21` / `rk3326-r36s-sauce-panel1~5`

| Device ID | Resolution | Joysticks | Hotkey Type | Rotation | LED Type    | OTG Type | Volume Button |
| --------- | ---------- | --------- | ----------- | -------- | ----------- | -------- | ------------- |
| r36s      | 480p       | Dual      | happy5      | 0        | unsupported | auto     |               |

### **GameConsole**

| Device ID   | Resolution | Joysticks | Hotkey Type | Rotation | LED Type    | OTG Type | Volume Button |
| ----------- | ---------- | --------- | ----------- | -------- | ----------- | -------- | ------------- |
| r46h        | 768p       | Dual      | select      | 0        | unsupported | auto     |               |
| r40xxpromax | 768p       | Dual      | happy5      | 0        | unsupported | auto     |               |
| r40xx       | 768p       | Dual      | happy5      | 0        | unsupported | auto     |               |
| r36hpromax  | 768p       | Dual      | happy5      | 0        | unsupported | auto     |               |
| r45h        | 768p       | Dual      | happy5      | 0        | unsupported | auto     |               |
| r36splus    | 720p       | Dual      | happy5      | 0        | unsupported | auto     |               |
| r33s        | 480p       | None      | select      | 0        | unsupported | auto     |               |
| r36xx       | 480p       | Dual      | select      | 0        | unsupported | auto     |               |
| o30s        | 480p       | Dual      | happy5      | 0        | unsupported | auto     |               |
| r36h        | 480p       | Dual      | select      | 0        | unsupported | auto     |               |
| r50s        | 854p480    | Dual      | happy5      | 270      | unsupported | auto     |               |
| r50h        | 720p1280   | Dual      | happy5      | 270      | unsupported | auto     |               |

### **Diium (SZDiiER)**

| Device ID | Resolution | Joysticks | Hotkey Type | Rotation | LED Type    | OTG Type | Volume Button |
| --------- | ---------- | --------- | ----------- | -------- | ----------- | -------- | ------------- |
| dr28s     | 480p       | None      | happy5      | 270      | unsupported | auto     |               |
| d007      | 480p       | Dual      | select      | 0        | dual-gpio   | auto     |               |

### **XiFan HandHelds**

| Device ID | Resolution | Joysticks | Hotkey Type | Rotation | LED Type    | OTG Type | Volume Button |
| --------- | ---------- | --------- | ----------- | -------- | ----------- | -------- | ------------- |
| mymini    | 480p       | Single    | select      | 0        | gpio        | auto     |               |
| mini40    | 720p       | Single    | select      | 0        | gpio        | auto     |               |
| r36max    | 720p       | Dual      | happy5      | 0        | unsupported | auto     |               |
| r36pro    | 480p       | Dual      | happy5      | 0        | unsupported | auto     |               |
| xf35h     | 480p       | Dual      | select      | 0        | mcu_led     | auto     |               |
| rf35h     | 480p       | Dual      | select      | 0        | mcu_led     | auto     |               |
| xf40h     | 720p       | Dual      | select      | 0        | mcu_led     | auto     |               |
| rf40h     | 720p       | Dual      | select      | 0        | mcu_led     | auto     |               |
| dc35v     | 480p       | Dual      | happy5      | 0        | ws2812      | auto     |               |
| dc40v     | 720p       | Dual      | happy5      | 0        | ws2812      | auto     |               |
| xf40v     | 720p       | Dual      | happy5      | 0        | ws2812      | auto     |               |
| xf28      | 480p       | Single    | select      | 90       | ws2812      | auto     |               |
| r36max2   | 768p       | Dual      | happy5      | 0        | ws2812      | manual   |               |
| xf45v     | 768p       | Dual      | happy5      | 0        | ws2812      | manual   |               |
| dc45v     | 768p       | Dual      | happy5      | 0        | ws2812      | manual   |               |
| rf45v     | 768p       | Dual      | happy5      | 0        | ws2812      | manual   |               |
| rf45h     | 768p       | Dual      | happy5      | 0        | ws2812      | manual   |               |
| rf55h     | 720p1280   | Dual      | happy5      | 90       | ws2812      | manual   |               |

### **Other**

| Device ID | Resolution | Joysticks | Hotkey Type | Rotation | LED Type    | OTG Type | Volume Button |
| --------- | ---------- | --------- | ----------- | -------- | ----------- | -------- | ------------- |
| hg36      | 480p       | Dual      | happy5      | 0        | unsupported | auto     |               |
| rx6h      | 480p       | Dual      | select      | 0        | unsupported | auto     |               |
| xgb36     | 480p       | Single    | happy5      | 0        | gpio        | auto     |               |
| t16max    | 720p       | Dual      | happy5      | 0        | unsupported | auto     |               |
| u8        | 800p480    | Dual      | happy5      | 270      | unsupported | auto     |               |
| rg36      | 480p       | Dual      | happy5      | 0        | unsupported | auto     |               |
| rg36pro   | 480p       | Dual      | happy5      | 0        | single-gpio | auto     |               |
| r40s      | 800p480    | Dual      | happy5      | 270      | unsupported | auto     |               |

## **Cleaning Build Files**

```bash
make clean
```

## **License**

MIT License
