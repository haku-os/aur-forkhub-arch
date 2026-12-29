pkgname=forkhub
pkgver=0.1.3
pkgrel=1
_commit='723d8be7ae4db833918a1aef111505f5a64fee20'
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
sha256sums=('41cdf4d031ba46171bcd529007f91ae1a922ba7c7235c54036c502afe32055ad')

package() {
  local source_dir="${srcdir}/aur-${pkgname}-${_commit}"
  make -C "${source_dir}" DESTDIR="${pkgdir}" PREFIX=/usr install
  install -Dm644 "${source_dir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
