pkgname=it5571-fan-dkms
pkgver=1.0
pkgrel=1
pkgdesc='ITE IT5571 EC fan monitor and PWM control driver (DKMS)'
arch=('x86_64')
license=('GPL-2.0-only')
depends=('dkms')
source=('it5571-fan.c'
        'Makefile'
        'dkms.conf')
sha256sums=('0d79bdccb9847344de1d2effd29b2cca4e0fb209b12b68bf89232a11610c24bb'
            '104bbc5e41a08e3628ac0e0d35affb6a0abafe548af039b9b2c2ceecf96bde96'
            'b96c865854371f60a724b00cd027759e3a8a539a4930ad8e0f5152c48d3daa5b')

package() {
  local dest="$pkgdir/usr/src/${pkgname%-dkms}-$pkgver"
  install -Dm644 it5571-fan.c "$dest/it5571-fan.c"
  install -Dm644 Makefile "$dest/Makefile"
  install -Dm644 dkms.conf "$dest/dkms.conf"
}
