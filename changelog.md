# Changelog

## ESPHome 2026.8 updates

- Updated the SGP40 package from `voc` to `voc_index` for ESPHome 2026.8 compatibility. The old key still validates today, but ESPHome warns it will be removed in 2027.2.0.
- Updated ESP32 RMT LED strip board packages from `rgb_order` to `channel_colors` to avoid the ESPHome 2026.8 deprecation path. The old key is scheduled for removal in 2027.3.0.
- Verified the affected syntax with ESPHome 2026.8.1 targeted config checks.
