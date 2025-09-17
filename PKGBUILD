pkgname=faac
pkgver=1.31.1
pkgrel=1
pkgdesc="Freeware Advanced Audio Coder"
arch=(x86_64)
url="https://www.audiocoding.com/"
license=(
    'GPL-2.0-or-later'
    'GPL-3.0-or-later'
    'LGPL-2.1-or-later'
    'LicenseRef-ISO-MPEG-4'
)
depends=('glibc')
source=(https://github.com/knik0/faac/archive/${pkgname}-${pkgver}/${pkgname}-${pkgname}-${pkgver}.tar.gz)
sha256sums=(3191bf1b131f1213221ed86f65c2dfabf22d41f6b3771e7e65b6d29478433527)

prepare() {
    cd ${pkgname}-${pkgname}-${pkgver}

    autoreconf -fiv
}

build() {
    cd ${pkgname}-${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
