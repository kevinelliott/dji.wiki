# Hardware Specifications

| Component | Purpose | Details | Notes |
| --------  | ------- | ------- | ----- |
| Atheros AR6004 | Wifi | [Spec Sheet](https://wikidevi.com/files/Atheros/specsheets/AR6004.pdf), [Data Sheet](https://developer.qualcomm.com/download/sd600/single-chip-2x2-80211-abgn-mimo-macbbradio-datasheet.pdf) | Dual-band power-efficient 802.11a/b/g/n WLAN 2.4ghz and 5ghz |
| Leadcore LC1860 | Camera, LTE (optional support) | [Spec Sheet](https://en.wikipedia.org/wiki/Leadcore_Technology) | Camera processing SoC. Looks to support LTE for optional external LTE transceiver. |
| Realtek RTL8723BS | Wifi, Bluetooth | [Spec Sheet](https://wikidevi.com/wiki/Realtek_RTL8723BS_Combo_Module_(SDIO)) | Single-band 802.11b/g/n WLAN, Bluetooth 4.0 BLE, FM Radio (SDR?) |

# Firmware Specifications

| Component | Purpose | Details | Notes |
| --------  | ------- | ------- | ----- |
| Android 4.4 | Operating System | | Used as a base OS for easy embedded support and low-power |
| Custom Scripts | Feature integration | | A variety of in-house scripts are integrating with different components, managing the system, updating components, or otherwise ensuring the system is running correctly |

# Scripts

Command | Purpose
------ | -------
adb_en.sh | Enable Android Debugging over USB.
aging_temp_monitor.sh	| Factory aging test temperature monitor.
aging_test.sh	| Factory aging test.
antenna_switch.sh | Switch between SDR and WIFI modes.
athsoftap.sh | Setup the Atheros wifi.
bmgr | Start Android bmgr.
camera-AP-308.cts | Show the camera preview at 1920x1088.
camera_stress.cts | Factory stress test for the camera.
check_1860_state.sh | Evaluate the state of the Leadcore 1860.
check_lmi42_state.sh | Evaluate the state of the LMI42.
dji_log_control.sh | DJI log control management.
dji_net.sh | Setup LMI42 network.
dji_vision_log_check.sh | Legacy?
efuse_dump_check.sh | Compare OTP dump to OTP reference.
efuse_enck.sh | Check EFUSE encryption.
efuse_step1.sh | Check OTP.
efuse_step2.sh | Does nothing now. Legacy.
factory_out_test.sh | Factory out test. Not used anymore. Legacy.
get_test_result.sh | Utility for determining if a test passes or not.
ime | Start Android ime.
input | Start Android input. (Why?)
in_whitelist.sh | Check against the whitelist.
lib_env.sh | Setup some common global variables.
lib_test.sh | Support routines for tests.
lib_test_cases.sh | Support routines for tests.
lib_test_stress.sh | Support routines for tests.
lib_test_utils.sh | Support routines for tests.
load_wifi_modules.sh | Load wifi driver kernel modules.
modem_info.sh | LMI42 modem support functionality.
monkey | Starts Android monkey.
nr.cl | OpenCL: Noise reduction algorithm. (TYPOS!)
otp_flag.sh | OTP flag commands.
panic_tombstone_check.sh | Panic/tombstone check support.
parse_logcat.sh | Logging for various services/modules.
part_check.sh | Check partitions and mounts.
pm | Start Android power management.
quit_offline_liveview.sh | Quit the quality test mode for live view.
recovery_update.sh | Ensure the recovery image is up to date.
secure_debug.sh | Enable secure debug (DJI backdoor).
set_country_code.sh | Store the country code.
set_test_result.sh | Factory test result output.
set_time.sh | Set the system time.
setup_usb_serial.sh | Set up Android Debugger USB.
start_dji_system.sh | Main DJI system startup procedure.
start_offline_liveview.sh	| Start the quality set mode for live view.
stress_test.sh | Factory stress test.
svc | Start Android svc.
test_a9.sh | Diagnostic test: A9. (Android?)
test_a9_link.sh | Diagnostic test: A9 YUV, SD card, image sensor, etc.
test_a9_usb.sh | Diagnostic test: Ping computer from device.
test_boardsn.sh | Diagnostic test: Board serial number.
test_cam.sh | Diagnostic test: Camera.
test_cp_reset.sh | Diagnostic test: CP test reset.
test_cp_uav.sh | Diagnostic test: CP test.
test_cpld.sh | Diagnostic test: CPLD. (?)
test_enck.sh | Diagnostic test: Encrypt check.
test_fc.sh | Diagnostic test: Fly control.
test_fc_status.sh | Diagnostic test: Fly control status.
test_fc_usb.sh | Diagnostic test: Support for USB flight control.
test_flash.sh | Diagnostic test: Flash test. No longer used. Legacy.
test_get_psk.sh | Diagnostic test: WIFI PSK (not yet implemented).
test_get_ssid.sh | Diagnostic test: WIFI SSID (not yet implemented).
test_glass_key.sh | Diagnostic test: Glass key (does not exist; was mentioned in dji_sys binary).
test_m0.sh | Diagnostic test: M0. (?)
test_mac_addr.sh | Diagnostic test: WIFI MAC address.
test_mem.sh | Diagnostic test: Memory.
test_mp_stage.sh | Diagnostic test: MP stage. (?)
test_multi_enc.sh | Diagnostic test: Multi-encode.
test_ota.sh | Diagnostic test: Verify OTA image.
test_pair_key.sh | Diagnostic test: Pair key test.
test_productsn.sh | Diagnostic test: Product serial number.
test_sdr.sh | Diagnostic test: SDR network connection.
test_switch_gpio.sh | Diagnostic test: GPIO switch.
test_thermal.sh | Diagnostic test: Temperature of 1860, A9, PA.
test_uav.scr | Diagnostic test: Network speed tests.
test_ultra_reset_pin.sh	| Diagnostic test: Some kind of GPIO pin reset test. (?)
test_wifi.sh | Diagnostic test: Wifi.
test_wifi_antenna.sh | Diagnostic test: Wifi signal strength.
test_wifi_init.sh | Diagnostic test: Init wifi for test.
test_wifi_link.sh | Diagnostic test: Wifi link.
wifi_debug.sh | Capture wifi debugging output.
wifi_ff_tx.sh | Start wifi fixed frequency transmit.
wifi_profiled_debug.sh | Capture profiled wifi log.
wl_link_judge.sh | Determine if board supports WIFI/SDR hardware switch.


# Binaries

Command | Purpose
------ | -------
test_opencl_nr | Diagnostic test: OpenCL-based noise reduction.
