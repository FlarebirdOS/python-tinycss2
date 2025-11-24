pkgname=python-tinycss2
pkgver=1.4.0
pkgrel=1
pkgdesc="Low-level CSS parser for Python"
arch=('x86_64')
url="https://pypi.python.org/pypi/tinycss2"
license=('BSD-3-Clause')
depends=('python-webencodings')
makedepends=(
    'python-build'
    'python-installer'
    'python-flit-core'
)
_css_tests_commit=43e65b244133f17eb8a4d4404d5774672b94824f
source=(https://pypi.io/packages/source/t/tinycss2/tinycss2-${pkgver}.tar.gz
    https://github.com/SimonSapin/css-parsing-tests/archive/${_css_tests_commit}/css-parsing-tests-${_css_tests_commit}.tar.gz)
sha256sums=(10c0972f6fc0fbee87c3edb76549357415e94548c1ae10ebccdea16fb404a9b7
    5ce8e00cb8e66bde6cad50e6c12463600d94cbe2d6ec2dbb746ebcbff2ecf9d4)

prepare() {
    cd ${pkgname#*-}-${pkgver}

    cp ${srcdir}/css-parsing-tests-${_css_tests_commit}/* tests/css-parsing-tests/
}

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build -nw
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
