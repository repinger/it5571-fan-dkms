# Adding a new board entry

Because IT5571 firmware maps registers per board, each supported laptop needs a verified `struct it5571_fan_config` and DMI entry in `it5571-fan.c`:

1. **Collect DMI identifiers**:
   ```sh
   grep . /sys/class/dmi/id/{sys_vendor,product_name,board_name}
   ```
2. **Confirm chip ID and register map** (verify against your board's EC firmware/datasheet or reverse-engineering before writing registers):
   - `sio_port`: Super I/O index port (typically `0x4e` or `0x2e`).
   - `fan_count`: number of fans (`1` to `MAX_FANS`, currently `4`).
   - `dcr_reg[]`: EC I2EC addresses of each fan's PWM duty register (e.g. `{ 0x1804, 0x1805 }`).
   - `tach_reg[]`: EC I2EC addresses of each fan's tachometer **LSB** register (MSB must be at `tach_reg[i] + 1`).
   - `dcr_max`: maximum valid raw duty value (e.g. `0x7f` where higher values wrap).
   - `tach_num`: RPM numerator such that `RPM = tach_num / raw` (e.g. `2156250`).
   - `refresh_ms`: rewrite interval in ms if the EC overwrites DCR in auto mode (e.g. `10`), or `0` if the EC holds manual writes without refreshing.
3. **Add config struct and DMI table entry in `it5571-fan.c`**:
   ```c
   static const struct it5571_fan_config my_board_cfg = {
       .sio_port = 0x4e,
       .fan_count = 2,
       .dcr_reg = { 0x1804, 0x1805 },
       .tach_reg = { 0x181e, 0x1820 },
       .dcr_max = 0x7f,
       .tach_num = 2156250,
       .refresh_ms = 10,
   };
   ```
   Then add an entry before the `{ }` sentinel in `it5571_fan_dmi_table[]`:
   ```c
   {
       .ident = "Vendor Model Name",
       .matches = {
           DMI_MATCH(DMI_SYS_VENDOR, "VENDOR"),
           DMI_MATCH(DMI_PRODUCT_NAME, "PRODUCT"),
           DMI_MATCH(DMI_BOARD_NAME, "BOARD"),
       },
       .driver_data = (void *)&my_board_cfg,
   },
   ```
   Keep the DMI match specific enough to avoid matching unrelated boards with different EC layouts.
4. **Update package metadata and rebuild**:
   - Bump `PACKAGE_VERSION` in `dkms.conf` and `pkgver` in `PKGBUILD` (or bump `pkgrel` for local rebuilds).
   - Update `sha256sums` in `PKGBUILD` using `makepkg -g`.
   - Rebuild and test with `make`, `makepkg -c`, and `sudo pacman -U it5571-fan-dkms-*.pkg.tar*`.
   - Verify `fan*_input` readings, manual `pwm*` response, `pwm*_enable=2` return to EC control, and suspend/resume behavior.
5. **Document the new board** under [Supported systems](../README.md#supported-systems).
