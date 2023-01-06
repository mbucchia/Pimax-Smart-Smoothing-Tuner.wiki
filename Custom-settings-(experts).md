## NOTE: This is for advanced users only. You might be looking for [Using presets (easy)](home#using-presets-easy) instead.

You may tweak settings manually in the registry. The settings describe how the frame times are manipulated before being passed on to the Pimax software. All settings are located in the registry, under `HKEY_LOCAL_MACHINE\SOFTWARE\Pimax-Tuner`, and modifications take effect immediately (no need to restart the application). All values are stored as DWORD 32-bit, and beware to select Decimal when inputting new values:

<img alt="image" src="https://user-images.githubusercontent.com/69611560/211058692-26bb19cd-c167-46c1-951f-ce8c7def9b3b.png">

The available settings are:

| Setting name | Unit | Description |
| --- | --- | --- |
| `frame_time_reference_refresh_rate` | Hz | The reference refresh rate for the settings. If the current running refresh rate of the headset is different from this reference, all settings will be transposed from the reference refresh rate to the actual refresh rate. |
| `frame_time_override_offset` | microseconds | A positive or negative offset (bias) to apply to the frame times. |
| `frame_time_absolute_floor_us` | microseconds | The absolute minimum frame time value. All values below this threshold will be clamped back up to `frame_time_absolute_floor_us`. |
| `frame_time_absolute_ceil_us` | microseconds | The absolute maximum frame time value. All values above this threshold will be clamped back down to `frame_time_absolute_ceil_us`. |
| `frame_time_keepout_lower_us` | microseconds | The lower boundary of the keep-out zone. Any value between `frame_time_keepout_lower_us` and `frame_time_keepout_upper_us` will be "pushed out" to either `frame_time_keepout_lower_us` if the last good value was below `frame_time_keepout_lower_us` or `frame_time_keepout_upper_us` is the last good value was above `frame_time_keepout_upper_us`. Requires `frame_time_keepout_upper_us` to be set as well. |
| `frame_time_keepout_upper_us` | microseconds | The lower boundary of the keep-out zone. Any value between `frame_time_keepout_lower_us` and `frame_time_keepout_upper_us` will be "pushed out" to either `frame_time_keepout_lower_us` if the last good value was below `frame_time_keepout_lower_us` or `frame_time_keepout_upper_us` is the last good value was above `frame_time_keepout_upper_us`. Requires `frame_time_keepout_lower_us` to be set as well. |
| `frame_time_pulldown_lower_us` | microseconds | The lower boundary of the pull-down zone. Any value between `frame_time_pulldown_lower_us` and `frame_time_pulldown_upper_us` will be "pulled down" back to `frame_time_pulldown_lower_us`. Requires `frame_time_pulldown_upper_us` to be set as well. |
| `frame_time_pulldown_upper_us` | microseconds | The upper boundary of the pull-down zone. Any value between `frame_time_pulldown_lower_us` and `frame_time_pulldown_upper_us` will be "pulled down" back to `frame_time_pulldown_lower_us`. Requires `frame_time_pulldown_lower_us` to be set as well. |
| `frame_time_pullup_lower_us` | microseconds | The lower boundary of the pull-up zone. Any value between `frame_time_pullup_lower_us` and `frame_time_pullup_upper_us` will be "pulled up" back to `frame_time_pullup_upper_us`. Requires `frame_time_pullup_upper_us` to be set as well. |
| `frame_time_pullup_upper_us` | microseconds | The upper boundary of the pull-up zone. Any value between `frame_time_pullup_lower_us` and `frame_time_pullup_upper_us` will be "pulled up" back to `frame_time_pullup_upper_us`. Requires `frame_time_pullup_lower_us` to be set as well. |
| `frame_time_filter_length` | number of samples | The length of the median filter to apply. |

The processing of the frame times is applied in the following order:

1. Biasing with `frame_time_override_offset`.
2. Absolute clamping with `frame_time_absolute_floor_us` and `frame_time_absolute_ceil_us`.
3. Keep-out zone defined with `frame_time_keepout_lower_us` and `frame_time_keepout_upper_us`.
4. Pull-done zone defined with `frame_time_pulldown_lower_us` and `frame_time_pulldown_upper_us`.
5. Pull-up zone defined with `frame_time_pullup_lower_us` and `frame_time_pullup_upper_us`.
6. Median filtering of length `frame_time_filter_length`.

Any missing setting will skip the entire processing stage (for example, if `frame_time_keepout_lower_us` is not specified, stage 3 will be skipped).

In order to understand the frame times and how the processing is being applied, it may be useful to log the frame times and the outcome of the processing. You may create a registry key `frame_time_log_to_csv` and set its value to 1 to begin recording frame times at any time. Setting the value back to 0 (or deleting it) will stop recording. The recordings are stored in the `%LocalAppData%` folder, with the name `pvr_stats_YYYYmmdd_HHMMSS.csv`, with the date/time corresponding to when the recording started.

The following values are recorded:

| Column | Unit | Description |
| --- | --- | --- |
| `time` | seconds | The absolute time from the Pimax client API. |
| `client_fps` | FPS | The current frame rate measured by the Pimax compositor. |
| `openvr_client_render_ms` | milliseconds | The raw frame time, before any processing by the tuner. |
| `adjusted` | milliseconds | The processed frame time, after all processing by the tuner is completed. |

You may import these values in plotting tools to create charts and analyze the behavior of your application/the Pimax software, or observe the outcome of the processing with your settings. Here is an example created from such data:

![image](https://user-images.githubusercontent.com/69611560/211065496-82137ce7-2ba1-471d-8e90-96bcbe87e19f.png)
_Initial analysis of the "transition from 1/2 to 1/3" scenario._
