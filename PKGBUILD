# Maintainer: gonwex <gonwe at qq dot com>

pkgname=perplexity-bin
pkgver=26.12.2
pkgrel=1
_build=26
_sha256=2d02849fc03fc0e2c332417a31f3d5fba9f2d1078457e48a41999396d4e17884
pkgdesc='Perplexity desktop app for Linux (unofficial Arch package)'
arch=('x86_64')
url='https://www.perplexity.ai/hub/products/portable-computer'
license=('LicenseRef-Proprietary')
depends=('alsa-lib' 'at-spi2-core' 'bash' 'bubblewrap' 'cairo' 'dbus' 'expat'
         'libgcc' 'libstdc++' 'glib2' 'glibc' 'gtk3' 'hicolor-icon-theme' 'libcups'
         'libdrm' 'libnotify' 'libsecret' 'libx11' 'libxcb' 'libxcomposite'
         'libxdamage' 'libxext' 'libxfixes' 'libxkbcommon' 'libxrandr'
         'libxss' 'libxtst' 'mesa' 'nspr' 'nss' 'pango' 'psmisc'
         'systemd-libs' 'util-linux-libs' 'vulkan-icd-loader' 'xdg-utils')
optdepends=('libappindicator-gtk3: system tray integration'
            'docker: optional local model runtime'
            'nvidia-container-toolkit: optional NVIDIA local model runtime'
            'xorg-xwayland: Chinese input compatibility on Wayland desktops')
provides=('perplexity')
conflicts=('perplexity')
options=('!strip' '!debug')
source=("perplexity-${pkgver}-${_build}-amd64.deb::https://packages.perplexity.ai/deb/pool/main/p/perplexity/perplexity_${pkgver}%2Bbuild${_build}_amd64.deb"
        'perplexity.sh'
        'LICENSE.upstream')
sha256sums=("${_sha256}"
            '22691a4a1e35211bf91be48da130b577a8a7bac86d4f239f112d478d6130ebef'
            '12926a494164a833b0f62bffa2dd400eb27b63edb3ae230957d7816e099d439e')

package() {
  # Debian payloads can use xz, zstd, or other libarchive-supported compression.
  local -a payloads=("${srcdir}"/data.tar.*)
  if (( ${#payloads[@]} != 1 )) || [[ ! -f "${payloads[0]}" ]]; then
    error 'Expected exactly one Debian data.tar.* payload'
    return 1
  fi
  bsdtar --no-same-owner -xf "${payloads[0]}" -C "${pkgdir}"

  # Debian's postinst enables an Ubuntu-only Docker/NVIDIA installer. Arch
  # manages these optional dependencies separately; do not install that unit.
  rm -rf "${pkgdir}/usr/lib/systemd" "${pkgdir}/lib/systemd"
  rmdir "${pkgdir}/usr/lib" "${pkgdir}/lib" 2>/dev/null || true

  install -Dm755 "${srcdir}/perplexity.sh" "${pkgdir}/usr/bin/perplexity"
  sed -i 's|^Exec=.*|Exec=perplexity %U|' \
    "${pkgdir}/usr/share/applications/perplexity.desktop"
  sed -i 's|^Comment=.*|Comment=Perplexity desktop app (unofficial Arch package)|' \
    "${pkgdir}/usr/share/applications/perplexity.desktop"

  # Arch supports unprivileged user namespaces; keep Chromium's sandbox on.
  chmod 755 "${pkgdir}/opt/Perplexity/chrome-sandbox"
  # Electron's MIT license was renamed from LICENSE.electron.txt to LICENSE.
  local electron_license=LICENSE.electron.txt
  if [[ ! -f "${pkgdir}/opt/Perplexity/${electron_license}" ]]; then
    electron_license=LICENSE
  fi
  chmod 644 "${pkgdir}/opt/Perplexity/${electron_license}" \
    "${pkgdir}/opt/Perplexity/LICENSES.chromium.html"
  install -Dm644 "${srcdir}/LICENSE.upstream" \
    "${pkgdir}/usr/share/licenses/${pkgname}/README"
  ln -s "/opt/Perplexity/${electron_license}" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE.electron.txt"
  ln -s /opt/Perplexity/LICENSES.chromium.html \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSES.chromium.html"
}
