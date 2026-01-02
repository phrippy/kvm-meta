# Maintainer: Serhii Hordiienko <phrippy2@gmail.com>

pkgname=kvm-meta
pkgver=1.0
pkgrel=2
pkgdesc="Meta package for KVM/QEMU virtualization stack on Arch Linux"
arch=(any)
url="https://wiki.archlinux.org/title/KVM"
license=('GPL')

depends=(
  qemu-full
  libvirt
  virt-manager
  dnsmasq
  bridge-utils
  ebtables
  iptables-nft
)

provides=(kvm-stack)
conflicts=()
replaces=()

package() {
  mkdir -p "$pkgdir"
}

