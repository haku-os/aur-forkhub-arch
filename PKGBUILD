pkgname=forkhub
pkgver=0.1.2
pkgrel=1
_commit='62e4f4e469e843bc2a57780b65be0920215cf7ac'
pkgdesc='Declarative CLI and systemd timer for auditing and syncing Git repository/fork fleets'
arch=('any')
url='https://github.com/haku-os/aur-forkhub'
license=('MIT')
options=('!debug')
depends=('bash' 'git' 'systemd')
optdepends=(
  'github-cli: autenticación y operaciones con GitHub (gh)'
  'jq: parseo JSON de estado de forks'
)
backup=(
  'etc/forkhub/repos.d/alexsh-quickshell-dots.conf'
  'etc/forkhub/repos.d/clavis-fish-theme.conf'
  'etc/forkhub/repos.d/craftzdog.conf'
  'etc/forkhub/repos.d/herdr-sessionizer.conf'
  'etc/forkhub/repos.d/key-cli.conf'
  'etc/forkhub/repos.d/liquidbird.conf'
  'etc/forkhub/repos.d/mpv.conf'
  'etc/forkhub/repos.d/my_zsh_prompt.conf'
  'etc/forkhub/repos.d/niri-edge.conf'
  'etc/forkhub/repos.d/nvim2k.conf'
  'etc/forkhub/repos.d/nyxuri.conf'
  'etc/forkhub/repos.d/obsidian-violet.conf'
  'etc/forkhub/repos.d/omarchy.conf'
  'etc/forkhub/repos.d/quickshell-classic.conf'
  'etc/forkhub/repos.d/quickshell-upstream.conf'
  'etc/forkhub/repos.d/quickshell.conf'
  'etc/forkhub/repos.d/rvim.conf'
  'etc/forkhub/repos.d/skills.conf'
  'etc/forkhub/repos.d/wallpaper-collection.conf'
)
source=(
  "${pkgname}-${_commit}.tar.gz::${url}/archive/${_commit}.tar.gz"
)
sha256sums=('1a21f32612a551dd4a2a15d650cc1d418a2e4fc3b01db10e52fef10b01db5ad0')

package() {
  local source_dir="${srcdir}/aur-${pkgname}-${_commit}"
  make -C "${source_dir}" DESTDIR="${pkgdir}" PREFIX=/usr install
  install -Dm644 "${source_dir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
