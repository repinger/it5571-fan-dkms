# it5571-fan DKMS

Out-of-tree DKMS package for the `it5571-fan` hwmon driver (ITE IT5571 EC fan RPM monitoring and PWM control via Super I/O I2EC indirect window).

## Supported systems

Requires Linux 5.17 or newer with matching kernel headers installed.

DMI-matched boards:
- Lenovo IdeaPad Pro 5 14IRH8 (`83AL`, board `LNVNB161216`)

Load with `force=1` only for testing unmatched IT5571 boards whose register map is known to match `0x4e` / `DCR2` (`0x1804`) / `DCR3` (`0x1805`) / tach `0x181e`, `0x1820`.

## Arch Linux package

```sh
makepkg -c
sudo pacman -U it5571-fan-dkms-1.0-1-x86_64.pkg.tar*
```

`70-dkms-install.hook` registers, builds, and installs the module for all kernels with headers installed. The driver exports `MODULE_DEVICE_TABLE(dmi, ...)`, so udev auto-loads it on matched hardware without an `/etc/modules-load.d/` entry.

If you edit `it5571-fan.c`, `Makefile`, or `dkms.conf`, update `sha256sums` in `PKGBUILD` (e.g. from `makepkg -g`) before rebuilding.

## DKMS install (manual)

```sh
sudo cp -r . /usr/src/it5571-fan-1.0
sudo dkms add -m it5571-fan -v 1.0
sudo dkms build -m it5571-fan -v 1.0
sudo dkms install -m it5571-fan -v 1.0
sudo modprobe it5571-fan
```

To load automatically on systems without DMI modalias loading:

```sh
echo it5571-fan | sudo tee /etc/modules-load.d/it5571-fan.conf
```

## DKMS remove

```sh
sudo modprobe -r it5571-fan
sudo dkms remove -m it5571-fan -v 1.0 --all
sudo rm -rf /usr/src/it5571-fan-1.0
```

## Standalone build

```sh
make
make KVER=7.3.10-arch1-1
make clean
```

## Usage

```sh
H=$(grep -l '^it5571_fan$' /sys/class/hwmon/hwmon*/name | xargs dirname)

# Manual mode (0 = off, 255 = full)
echo 1 | sudo tee "$H/pwm1_enable" "$H/pwm2_enable"
echo 128 | sudo tee "$H/pwm1" "$H/pwm2"

# Read RPM
cat "$H/fan1_input" "$H/fan2_input"

# Return to automatic EC control
echo 2 | sudo tee "$H/pwm1_enable" "$H/pwm2_enable"
```

## Documentation

- [Architecture](docs/architecture.md)
- [Adding a new board entry](docs/adding-a-board.md)
