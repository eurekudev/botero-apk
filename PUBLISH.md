# Guía interna de publicación (Botero APK)

Repo: https://github.com/eurekudev/botero-apk  
Asset fijo: **`botero-gtm.apk`**

## Antes de compilar

1. Keystore de **release** (el mismo en todas las versiones de prueba).
2. En `gradle`:
   - `versionCode` = anterior + 1
   - `versionName` = `X.Y.Z` coherente con el tag
3. Nombre del artefacto al subir: exactamente `botero-gtm.apk`.

## Compilar

```bash
./gradlew :app:assembleRelease
# Ubicar el APK firmado y renombrarlo a botero-gtm.apk si hace falta
```

## Probar

- [ ] Instalación en dispositivo limpio (sin Botero previo)
- [ ] Actualización encima de la versión anterior (sin desinstalar)
- [ ] Login OTP y pantalla home del rol
- [ ] Smoke: crear solicitud o ver candidatos según rol

## Publicar en GitHub

```bash
# Desde una copia local de botero-apk (solo docs; el APK se sube en la UI o gh)
git add README.md CHANGELOG.md version.json
git commit -m "docs: release vX.Y.Z"
git push origin main

gh release create vX.Y.Z ./botero-gtm.apk \
  --title "Botero vX.Y.Z" \
  --notes-file CHANGELOG_SNIPPET.md
```

O desde la web: **Releases → Draft a new release** → tag `vX.Y.Z` → adjuntar `botero-gtm.apk`.

## Tras publicar

1. Abrir: https://github.com/eurekudev/botero-apk/releases/latest/download/botero-gtm.apk  
2. Actualizar `version.json` en `main` (versionCode, versionName, notes, fecha).  
3. Completar sección en `CHANGELOG.md` y vaciar `[Unreleased]` parcialmente.

## Checklist rápido

- [ ] Misma firma que la APK anterior  
- [ ] `versionCode` mayor  
- [ ] Asset llamado `botero-gtm.apk`  
- [ ] Tag `vX.Y.Z`  
- [ ] Changelog de la versión  
- [ ] Enlace `latest` descarga correctamente  
- [ ] `version.json` alineado (si se usa self-update)
