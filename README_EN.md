**English** | [简体中文](README.md)

# NAS Status Display

![NAS Status Display](4.Images/%E4%B8%BB%E5%9B%BE.png)

Watch the project demo video: [https://www.bilibili.com/video/BV1SX4y1n7Np/](https://www.bilibili.com/video/BV1SX4y1n7Np/?share_source=copy_web&vd_source=436a7bd0a2f61a2fa3f365a3d6b4dbe8)

### Project Overview

Because most NAS units do not have a built-in monitor, checking performance and status normally requires logging into the NAS web interface. I built this standalone compact display to show real-time NAS metrics at a glance. Currently supported metrics include: system time, CPU usage, RAM usage, network link speed, upload rate, download rate, HDD temperatures (up to 4 drives), and storage pool capacity (up to 2 volumes). Tested and verified with Synology DSM; other NAS operating systems are welcome to be tested.

**Key Features:**

1. 1.8-inch IPS wide-viewing-angle display—no color shift when viewed from the side.
2. Connects via Wi-Fi and collects NAS metrics over the SNMP protocol.
3. Only needs to be on the same network as the NAS—no wiring between them, so you can place it anywhere.
4. Includes a Windows configuration tool for easily updating Wi-Fi and SNMP parameters.
5. Powered by USB Type-C with an average measured draw of ~0.75 W—very power-efficient.

### Hardware

The hardware consists of a custom PCB, an LCD panel, and a 3D-printed enclosure.

**PCB:**

Front:

![PCB Front View](4.Images/en/pcb_front.png)

Back:

![PCB Back View](4.Images/en/pcb_back.png)

**LCD Panel:**

1.8-inch IPS color dot-matrix LCD with ST7735S controller and 160 × 128 resolution.

Dimensions:

![LCD Dimensions](4.Images/en/lcd_dimensions.png)

Pinout Definition:

![LCD Pinout Table](4.Images/en/lcd_pinout.png)

Purchase link (IPS plug-in FPC version):

[https://item.taobao.com/item.htm?spm=a1z09.2.0.0.20662e8dIoMZwr&id=38700834266&_u](https://item.taobao.com/item.htm?spm=a1z09.2.0.0.20662e8dIoMZwr&id=38700834266&_u)

**3D-Printed Enclosure:**

The enclosure consists of three parts: PCB housing, LCD housing, and main stand.

PCB Housing Exploded Assembly:

![PCB Housing Assembly Animation](4.Images/PCB%E7%94%B5%E8%B7%AF-%E7%BB%84%E5%90%88%20v18~2.gif)

LCD Housing Exploded Assembly:

![LCD Housing Assembly Animation](4.Images/%E6%B6%B2%E6%99%B6%E5%B1%8F-%E7%BB%84%E5%90%88%20v8.gif)

Overall Exploded Assembly:

![Overall Assembly Animation](4.Images/%E6%95%B4%E4%BD%93%E7%BB%84%E5%90%88%20v11.gif)

### Software

The software consists of two parts: the ESP32 firmware and the desktop configuration tool.

**ESP32 Firmware:**

Written in Arduino IDE using the following third-party libraries:
- `TFT_eSPI` (LCD display driver)
- `Arduino_SNMP_Manager` (SNMP communication)

**Configuration Tool:**

Written in PyCharm IDE using the following third-party library:
- `pyserial` (serial port communication)

### Usage Instructions

**Flashing the Firmware:**

1. Connect the device to your computer's USB port using a USB Type-C cable.
2. Install the CH340 USB-to-serial driver.
3. Press and hold both `BOOT` and `Reset` buttons on the PCB, release `Reset` first, then release `BOOT` to enter bootloader mode.
4. After downloading the repository, open the `ESP32烧录` (ESP32 Flashing) folder and open `烧录指令.txt` (Flashing Command) to copy the flash command.
5. Open Windows Terminal inside the `ESP32烧录` directory and paste the copied command.
6. Replace the COM port number in the command with your device's actual COM port.
7. Press Enter to run the command and flash the firmware.

**Display Screens:**

1. **Screensaver Screen**: Shown while the device is not yet connected to Wi-Fi or the NAS.

![Screensaver Screen](4.Images/%E7%95%8C%E9%9D%A2-%E5%BE%85%E6%9C%BA.png)

2. **Main Page 1**: Displays system time, CPU usage, RAM usage, and network metrics.

![Main Page 1 Layout](4.Images/en/ui_main_1.png)

3. **Main Page 2**: Displays temperatures for up to 4 HDDs and capacity for up to 2 storage volumes.

![Main Page 2 Layout](4.Images/en/ui_main_2.png)

4. Press the **BOOT** button to toggle between Main Page 1 and Main Page 2.

**Parameter Configuration:**

1. Connect the device to your computer's USB port using a USB Type-C cable.
2. Install the CH340 driver.
3. Launch the configuration tool (`设参软件`), then select the device's COM port and baud rate (`115200`):

![Config Tool Step 1 - Select Port and Baud](4.Images/en/config_tool_1.png)

4. Click **Open Port**, then click **Connect**. The parameter tabs below become enabled:

![Config Tool Step 2 - Connect](4.Images/en/config_tool_2.png)

5. Click **Read** to load parameters from the device one by one. Each indicator dot turns green once read successfully:

![Config Tool Step 3 - Read Parameters](4.Images/en/config_tool_3.png)

6. Edit parameters as needed and click **Write**. Each indicator dot turns green once written successfully:

![Config Tool Step 4 - Write Parameters](4.Images/en/config_tool_4.png)

7. Click **Save EEPROM** so parameters are persisted in flash memory and retained after power loss:

![Config Tool Step 5 - Save to EEPROM](4.Images/en/config_tool_5.png)

8. Close the tool and reboot the device to apply the new settings.

9. **Required Parameters**:
   - `Wi-Fi SSID` (your Wi-Fi network name)
   - `Wi-Fi Password` (your Wi-Fi password)
   - `SNMP Target IP` (your NAS's LAN IP address)
   - `SNMP Community` (must match the community string configured on your NAS)

10. **Other Parameters**:
    - `SNMP Version`: `0` for SNMPv1, `1` for SNMPv2c.
    - `SNMP Interval`: Polling interval in milliseconds.
    - `Header OID`: Usually requires no changes for Synology NAS.
    - `Page 1 OID`: Network OIDs may need adjustment if your NAS has multiple network interfaces.
    - `Page 2 OID`: Set HDD temperature and storage capacity OIDs to match your NAS. Enter `NULL` for any unused slots—leaving invalid OIDs may cause the entire page read to fail.

**Synology NAS Setup:**

Using Synology DSM as an example (other NAS platforms follow a similar workflow):

1. Log into your NAS web management interface:

![Synology DSM Desktop](4.Images/en/nas_setting_1.png)

2. Open **Control Panel**, then open **Terminal & SNMP**:

![Synology Control Panel - Terminal & SNMP](4.Images/en/nas_setting_2.png)

3. Select the **SNMP** tab and configure it as shown below (enable SNMP service, enable SNMPv1/SNMPv2c, and set the community string, e.g. `public`):

![Synology SNMP Settings](4.Images/en/nas_setting_3.png)

4. Click **Apply** to save the settings.

### SNMP Protocol & Default OIDs

**SNMP Protocol:**

Simple Network Management Protocol (SNMP) is an application-layer TCP/IP protocol used for monitoring and managing network devices. SNMP comes in v1, v2, and v3: v1 and v2 use community strings without user authentication, while v3 adds authentication and encryption. For deeper background, see: [Huawei SNMP Encyclopedia](https://info.support.huawei.com/info-finder/encyclopedia/zh/SNMP.html).

This display currently supports **SNMPv1** and **SNMPv2c**.

**MIB Browser:**

iReasoning MIB Browser lets you query custom SNMP OIDs directly from your computer. If you are unsure of your NAS's OIDs, use it to test and confirm compatibility first: [https://ireasoning.com/mibbrowser.shtml](https://ireasoning.com/mibbrowser.shtml).

**Default Device OIDs:**

- System Date/Time: `.1.3.6.1.2.1.25.1.2.0`
- System Uptime: `.1.3.6.1.2.1.25.1.1.0`
- CPU User Usage: `.1.3.6.1.4.1.2021.11.9.0`
- CPU System Usage: `.1.3.6.1.4.1.2021.11.10.0`
- Total Real Memory: `.1.3.6.1.4.1.2021.4.5.0`
- Available Memory: `.1.3.6.1.4.1.2021.4.6.0`
- Buffer Memory: `.1.3.6.1.4.1.2021.4.14.0`
- Cached Memory: `.1.3.6.1.4.1.2021.4.15.0`
- Network Bandwidth (Link Speed): `.1.3.6.1.2.1.2.2.1.5.3`
- Network Inbound Octets (Download): `.1.3.6.1.2.1.2.2.1.10.3`
- Network Outbound Octets (Upload): `.1.3.6.1.2.1.2.2.1.16.3`
- HDD 1 Temperature: `.1.3.6.1.4.1.6574.2.1.1.6.0`
- HDD 2 Temperature: `.1.3.6.1.4.1.6574.2.1.1.6.1`
- Storage 1 Allocation Unit: `.1.3.6.1.2.1.25.2.3.1.4.52`
- Storage 1 Total Size: `.1.3.6.1.2.1.25.2.3.1.5.52`
- Storage 1 Used Space: `.1.3.6.1.2.1.25.2.3.1.6.52`

### Contributors

1. Lyu Tong (吕桐)
