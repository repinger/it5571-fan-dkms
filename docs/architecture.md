# Architecture

1. **Probe & matching**: On module load, `it5571_fan_init()` looks up the system in `it5571_fan_dmi_table` via `dmi_first_match()`. If no entry matches and `force=1` is passed, it warns and falls back to `ideapad_pro_5_14irh8_cfg`; otherwise it returns `-ENODEV`.
2. **Chip verification**: `it5571_fan_check_chip()` reads Super I/O registers `0x20`/`0x21` at `cfg->sio_port` and requires chip ID `0x5571`.
3. **I2EC register access**: Reads and writes go through the Super I/O I2EC indirect window (`0x2e`/`0x2f` selecting I2EC registers `0x11` addr hi, `0x10` addr lo, `0x12` data). Every transaction guards the 2-byte I/O port range with `request_muxed_region()`/`release_region()`.
4. **Tachometer reading**: `i2ec_read_tach()` reads the 16-bit counter at `tach_reg[i]` (LSB) and `tach_reg[i] + 1` (MSB) using an MSB-LSB-MSB re-read loop to avoid torn reads. RPM is `0` for `0` or `0xffff`, otherwise `cfg->tach_num / raw`.
5. **PWM scaling**: hwmon exposes `0..255` on `pwmN`; the driver converts to/from the EC's `0..cfg->dcr_max` scale with `DIV_ROUND_CLOSEST()` and clamps readback values to `dcr_max`.
6. **Manual vs. automatic mode (`pwmN_enable`)**:
   - `2` (default): automatic EC control; `pwmN` reads come from the live DCR register.
   - `1`: manual control; writes update DCR immediately. Switching from `2` to `1` before any `pwmN` write seeds the target from the current DCR so fan speed does not jump. Writing `pwmN` while in auto mode caches the value for the next switch to manual.
7. **Periodic refresh**: Boards whose EC firmware overwrites DCR registers set `refresh_ms > 0`. A delayed workqueue (`it5571_fan_refresh()`) rewrites active manual channels every `refresh_ms` ms and stops once all channels return to `2`.
8. **Suspend, resume & unload**: Suspend cancels the refresh work synchronously (`cancel_delayed_work_sync()`); resume restarts it if any channel is still manual. Unbind/unload cancels the work via `devm_delayed_work_autocancel()` so the EC reclaims control.
9. **hwmon registration**: Registers a single platform device (`it5571_fan`) and exposes `fan1..N_input` (0444) plus `pwm1..N` and `pwm1..N_enable` (0644), up to `MAX_FANS` (4), gated by `cfg->fan_count`.
