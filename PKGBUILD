pkgname=kdeplasma-addons
pkgver=6.5.0
pkgrel=1
pkgdesc="All kind of addons to improve your Plasma experience"
arch=('x86_64')
url="https://kde.org/plasma-desktop"
license=('LGPL-2.0-or-later')
groups=('plasma')
depends=(
    'gcc-libs'
    'glibc'
    'icu'
    'kauth'
    'kcmutils'
    'kconfig'
    'kcoreaddons'
    'kdbusaddons'
    'kdeclarative'
    'kglobalaccel'
    'kholidays'
    'ki18n'
    'kiconthemes'
    'kio'
    'kirigami'
    'kirigami-addons'
    'kitemmodels'
    'kjobwidgets'
    'knewstuff'
    'knotifications'
    'kpackage'
    'krunner'
    'kservice'
    'ksvg'
    'kunitconversion'
    'kwidgetsaddons'
    'kwin'
    'kwindowsystem'
    'kxmlgui'
    'libplasma'
    'plasma-workspace'
    'plasma5support'
    'qt6-qt5compat'
    'qt6-qtbase'
    'qt6-qtdeclarative'
    'qt6-qtquick3d'
    'sonnet'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'networkmanager-qt'
    'qt6-qtwebengine'
)
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(cc0a5d48307d5110c013c08b2ec382aaba9f66c370c8e4ab46ec71ab6693b90b)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
