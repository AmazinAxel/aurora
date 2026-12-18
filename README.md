# Aurora

Put this in a `AuroraSettings.h` file in the project root and modify it to suit your needs:

```c
#pragma once

#include <stdint.h>

// Wifi for NTP syncing
#define WIFI_SSID ""
#define WIFI_PASSWORD ""

// NTP
#define NTP_TOTAL_TIMEOUT_MS 20000
#define NTP_SERVER "pool.ntp.org"

// Watch
#define MINUTES_AHEAD 2
#define TZ_OFFSET_MINUTES (-480) // UTC-8 PST
#define DST_OFFSET_MINUTES 60
#define PRESET_VISIBLE_SECONDS 6
#define FULL_REFRESH_INTERVAL 180
#define BATTERY_VISIBLE_BELOW 50

// Drift
#define DRIFT_MAX_PPM 500.0f
#define DRIFT_EMA_ALPHA 0.25f
#define DRIFT_MIN_INTERVAL_SEC 3600

// Buttons
#define HOLD_DURATION_MS 500
#define DEBOUNCE_MS 40

// Pomodoro
#define ALERT_PULSE_ON_MS 400
#define ALERT_REPEAT_SEC 5
#define ALERT_MAX_DURATION_SEC 300

struct PomodoroPreset {
  uint16_t focus_minutes;
  uint16_t break_minutes;
};

static const PomodoroPreset POMODORO_PRESETS[] = {
  {25, 5},
  {30, 5},
  {50, 10},
  {90, 20},
};

#define POMODORO_PRESET_COUNT \
  (sizeof(POMODORO_PRESETS) / sizeof(POMODORO_PRESETS[0]))
```

Then just run `pio run -t upload`
