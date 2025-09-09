pkgname=xorg-xwininfo
pkgver=1.1.6
pkgrel=1
pkgdesc="Command-line utility to print information about windows on an X server"
arch=('x86_64')
url="https://xorg.freedesktop.org/"
license=('MIT')
groups=('xorg-apps' 'xorg')
depends=('libxcb')
makedepends=(
    'libx11'
    'xorg-util-macros'
)
source=(https://www.x.org/pub/individual/app/${pkgname#*-}-${pkgver}.tar.xz)
sha256sums=(3518897c17448df9ba99ad6d9bb1ca0f17bc0ed7c0fd61281b34ceed29a9253f)

build() {
    cd ${pkgname#*-}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname#*-}-${pkgver}

    make DESTDIR=${pkgdir} install
}
