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

# Custom Scripts

| Script | Purpose | Details | Notes |
| ------ | ------- | ------- | ----- |
| adb_en.sh | Enable Android Debugging over USB. | | |
| aging_test.sh | | | |
| antenna_switch.sh | | | |
| check_1860_state.sh | | | |
| check_lmi42_state.sh | | | |
| dji_log_control.sh | | | |
| dji_net.sh | | | |
| efuse_dump_check.sh | | | |
| install-recovery.sh | | | |
| in_whitelist.sh | | | |
| lib_test_stress.sh | | | |
| lib_test_utils.sh | | | |
| modem_info.sh | | | |
| panic_tombstone_check.sh | | | |
| parse_logcat.sh | | | |
| part_check.sh | | | |
| quit_offline_liveview.sh | | | |
| recovery_update.sh | | | |
| secure_debug.sh | | | |
| set_time.sh | Set system time | | |
| start_dji_system.sh | DJI Bootup | | |
| start_offline_liveview.sh | Live Video | | |
| test_a9_link.sh | | | |
| test_a9_usb.sh | | | |
| test_cam.sh | | | |
| test_cp_uav.sh | | | |
| test_cpld.sh | | | |
| test_fc.sh | | | |
| test_fc_status.sh | | | |
| test_flash.sh | | | |
| test_get_ssid.sh | | | |
| test_mac_addr.sh | | | |
| test_mp_stage.sh | | | |
| test_ota.sh | | | |
| test_m0.sh | | | |
| test_pair_key.sh | | | |
| test_productsn.sh | | | |
| test_ultra_reset_pin.sh | | | |
| test_wifi_antenna.sh | | | |
| test_wifi_init.sh | | | |
| test_wifi_link.sh | | | |
| wifi_debug.sh | | | |
| wifi_ff_tx.sh | | | |
| wifi_profiled_debug.sh | | | |
| wl_link_judge.sh | | | |


