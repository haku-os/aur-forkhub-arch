# aur-forkhub-arch

Paquete Arch Linux para `haku-os/aur-forkhub`.

## Antes de publicar

1. Hacer push de `haku-os/aur-forkhub` y fijar `_commit` en `PKGBUILD`.
2. Actualizar `sha256sums` (`updpkgsums`).
3. Generar `.SRCINFO` (`makepkg --printsrcinfo > .SRCINFO`).
