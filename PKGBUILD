pkgname=ndctl
pkgver=83
pkgrel=1
pkgdesc="Utility library for managing the libnvdimm (non-volatile memory device) sub-system in the Linux kernel"
arch=('x86_64')
url="https://github.com/pmem/ndctl"
license=(
    'GPL-2.0-only'
    'LGPL-2.1-only'
    'CC0-1.0'
    'MIT'
)
depends=(
    'iniparser'
    'json-c'
    'keyutils'
    'kmod'
    'libtraceevent'
    'libtracefs'
    'systemd-libs'
    'util-linux-libs'
)
makedepends=(
    'asciidoctor'
    'bash-completion'
    'cmake'
    'meson'
    'systemd'
    'xmlto'
)
source=(https://github.com/pmem/ndctl/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(dd4b9b9a9dc0a15e980670b6f889e910a80ad60f2309e03bfd9cc6071d14dd30)

prepare() {
    cd ${pkgname}-${pkgver}

    sed -i "s|^modprobedatadir =.*|modprobedatadir = '/usr/lib/modprobe.d/'|" contrib/meson.build
}

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}
}
