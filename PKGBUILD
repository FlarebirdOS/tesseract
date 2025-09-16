pkgname=tesseract
pkgver=5.5.1
pkgrel=1
pkgdesc="An OCR program"
arch=('x86_64')
url="https://github.com/tesseract-ocr/tesseract"
license=('APACHE')
depends=(
    'curl'
    'gcc-libs'
    'libarchive'
    'leptonica'
)
makedepends=(
    'icu'
    'pango'
    'python-asciidoc'
)
source=(https://github.com/tesseract-ocr/tesseract/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(a7a3f2a7420cb6a6a94d80c24163e183cf1d2f1bed2df3bbc397c81808a57237)

prepare() {
    cd ${pkgname}-${pkgver}

    ./autogen.sh
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make

    make training

}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    make DESTDIR=${pkgdir} training-install
}
