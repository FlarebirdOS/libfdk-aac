pkgname=libfdk-aac
pkgver=2.0.3
pkgrel=1
pkgdesc="Fraunhofer FDK AAC codec library"
arch=('x86_64')
url="https://sourceforge.net/projects/opencore-amr"
license=('FDK-AAC')
depends=('glibc')
makedepends=('git')
source=(git+ssh://git@github.com/mstorsjo/fdk-aac.git#tag=716f4394641d53f0d79c9ddac3fa93b03a49f278)
sha256sums=(8aa7e2f8873d6e286068d1d703b903de93055a43caeaedd2aafa77dec71c871b)

pkgver() {
    cd fdk-aac

    git describe --tags | sed 's/^v//'
}

prepare() {
    cd fdk-aac

    ./autogen.sh
}

build() {
    cd fdk-aac

    local configure_args=(
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd fdk-aac

    make DESTDIR=${pkgdir} install
}
