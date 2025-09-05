pkgname=liburing
pkgver=2.12
pkgrel=1
pkgdesc="Linux-native io_uring I/O access library"
arch=('x86_64')
url="https://git.kernel.dk/cgit/liburing"
license=(
    'GPL-2.0-only WITH Linux-syscall-note OR MIT'
    'LGPL-2.0-or-later'
    'MIT'
)
source=(https://github.com/axboe/liburing/archive/${pkgname}-${pkgver}/${pkgname}-${pkgname}-${pkgver}.tar.gz)
sha256sums=(f1d10cb058c97c953b4c0c446b11e9177e8c8b32a5a88b309f23fdd389e26370)

build() {
    cd ${pkgname}-${pkgname}-${pkgver}

    local configure_args=(
        --prefix=/usr
        --libdir=/usr/lib64
        --libdevdir=/usr/lib64
        --mandir=/usr/share/man
        --cc="${CHOST}-gcc"
        --cxx="${CHOST}-c++"
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
