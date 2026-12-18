# Maintainer: You <you@example.com>
pkgname=yasumi
pkgver=1.0.0
pkgrel=3
pkgdesc="Sane-break style tray app: timed full-screen break seizure for Wayland (Hyprland)"
arch=('x86_64')
url="https://github.com/legen07/yasumi"
license=('GPL-3.0-or-later')
depends=(
    'qt6-base'
    'qt6-declarative'
    'qt6-wayland'
    'wayland'
)
makedepends=(
    'qt6-base'
    'qt6-declarative'
    'qt6-wayland'
)
source=("$pkgname-$pkgver.tar.gz::https://github.com/legen07/yasumi/archive/v$pkgver.tar.gz")
sha256sums=('e25463ee8f4a01e7c790c94e3dcc4af951d4dc6d7a7da3fa49d378167d52cda3')
# $srcdir is the upstream src/ folder, so extract by hand in build() instead of
# letting makepkg spill the whole tag tree over the real sources.
noextract=("$pkgname-$pkgver.tar.gz")

build() {
    cd "$srcdir"
    # The tag tarball carries committed build/ objects; never let make reuse them.
    rm -rf build
    mkdir build
    tar xzf "$pkgname-$pkgver.tar.gz" -C build --strip-components=1
    cd build
    qmake6 yasumi.pro
    make -j"$(nproc)"
}

package() {
    cd "$srcdir/build"
    # qmake honors INSTALL_ROOT as the staging prefix (not DESTDIR)
    make install INSTALL_ROOT="$pkgdir"
}
