# Automation Alias → Entity-ID Map

Reference file mapping each automation alias in `automations.yaml` to its
resolved `automation.*` entity. Generated 2026-08-08 from a live
`states.automation` template render.

## Mapping

| Alias | Entity ID | State |
|---|---|---|
| Pet Feeder Schedule | automation.pet_feeder_schedule | on |
| Calc Energy | automation.calc_energy | off |
| Set Tarrif through out year | automation.set_tarrif_through_out_year | off |
| Car unplugged after 9:30 while home | automation.car_not_plugged_in | on |
| Wake Up William | automation.wake_up_william | on |
| Car not fully charged at 6:00 | automation.grace_charge_top_up | on |
| Memory Above 40% | automation.memory_above_12 | off |
| Media Player DHC 60.7 Main Change State | automation.integra_main_change_state | off |
| Watchdog - Reconnect Client WiFi (MAC) | automation.reconnect_client_wifi_mac | on |
| Watchdog - Unified MAC Lookup and Reconnect | automation.watchdog_unified_mac_lookup_and_reconnect | on |
| Command - Sofabaton Dispatcher | automation.command_sofabaton_dispatcher | off |
| Watchdog - Boiling Water Extended Heating | automation.watchdog_boiling_water_extended_heating | on |
| Override - Pet Feeder (Subscriber) | automation.override_pet_feeder_subscriber | on |
| Bridge Export: Universal Controller Command | automation.bridge_export_universal_controller_command | off |
| Media: - Pre warm and Auto Power Off on No Presence | automation.media_matrix_pre_warm_and_auto_power_off_on_no_presence | off |
| Media: Living Room Art Mode Handshake | automation.media_living_room_art_mode_handshake | off |
| Media: Sofabaton Command Handler | automation.media_command_handler | on |
| Media: Living Room Sync Engine V6.2 (Unified) | automation.media_living_room_sync_engine_v6_unified_2 | off |
| Media: Global Scrubber & Automation Translator V1.0 | automation.media_global_scrubber_automation_translator_v1_0 | on |
| Media: Apple TV Sticky State Fixer | automation.atv_sticky_state_fixer | off |
| Media: Stub Override if media playing | automation.media_stub_override_if_media_playing | off |
| Sync Person Sensor | automation.sync_person_sensor | off |
| Media: Apple TV Sticky State Fixer (V2) | automation.media_apple_tv_sticky_state_fixer_v2 | on |
| Media - Living Room Art Mode Handshake V2.0 | automation.media_living_room_art_mode_handshake_v2_0 | off |
| Media: Living Room Sync Engine V6.5 (Unified) | automation.media_living_room_sync_engine_v6_5_unified | on |
| Media - Living Room Art Mode Handshake V2.5 | automation.media_living_room_art_mode_handshake_v2_5 | off |
| Discovery Generator v1 | automation.discovery_generator_v1 | off |
| Person Telemetry for Lighting Controller | automation.person_telemetry_for_lighting_controller | on |
| Energy Publisher Update Values | automation.energy_publisher_update_values | on |
| System - Sync Meda Playing | automation.system_sync_meda_playing | on |
| Bridge - UCC Importer | automation.bridge_ucc_importer | off |
| Sync Alectra Tariff from OEB | automation.sync_alectra_tariff_from_oeb | on |
| Media: Stub Override if media playing (V2.0) | automation.media_stub_override_if_media_playing_v2_0 | on |
| Watch Music Playback | automation.watch_music_playback | on |
| Bridge Import: Universal Controller Command | automation.bridge_import_universal_controller_command | unavailable |

## Unmapped Aliases

- **Powder Room Fan Running** — alias present in `automations.yaml` (line 389)
  but no matching `states.automation` entity. Likely YAML-defined, disabled,
  or renamed in the entity registry. Needs investigation before relying on it.
