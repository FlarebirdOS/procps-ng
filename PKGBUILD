pkgname=procps-ng
pkgver=4.0.5
pkgrel=2
pkgdesc="Utilities for monitoring your system and its processes"
arch=('x86_64')
url="https://sourceforge.net/projects/procps-ng"
license=(
    'GPL-2.0-or-later'
    'LGPL-2.0-or-later'
    'LGPL-2.1-or-later'
)
groups=('base')
depends=(
    'glibc'
    'ncurses'
    'systemd-libs'
)
makepdepensd=(
    'gettext'
    'systemd'
)
options=('!emptydirs')
source=(https://sourceforge.net/projects/procps-ng/files/Production/${pkgname}-${pkgver}.tar.xz)
sha256sums=(c2e6d193cc78f84cd6ddb72aaf6d5c6a9162f0470e5992092057f5ff518562fa)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --docdir=/usr/share/doc/${pkgname}-${pkgver}
        --disable-static
        --disable-kill
        --enable-watch8bit
        --with-systemd
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
