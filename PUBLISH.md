# Publicar una APK (equipo)

Repo: https://github.com/eurekudev/botero-apk  
Archivo en cada release: **`botero-gtm.apk`** (nombre fijo)

## Compilar y probar

1. Mismo keystore de release siempre.
2. Subir `versionCode` (+1) y `versionName`.
3. Probar instalación limpia y actualización sobre la build anterior.
4. Renombrar el APK a `botero-gtm.apk`.

## Subir a GitHub

1. Releases → *Draft a new release*
2. Tag: `vX.Y.Z` (ej. `v1.0.1`)
3. Adjuntar `botero-gtm.apk`
4. Notas claras para el usuario (qué mejora, en lenguaje simple)
5. Publicar y comprobar:  
   https://github.com/eurekudev/botero-apk/releases/latest/download/botero-gtm.apk

6. Actualizar `version.json` y, si aplica, una línea en `CHANGELOG.md`.

## Política: solo las últimas 5 versiones

Los **APK no van en el historial de Git** (no hacer `git add *.apk`).  
Solo viven en **GitHub Releases**.

Para que no se acumulen descargas antiguas:

1. Deja **como máximo 5 releases** publicados.
2. Borra el release más viejo: Release → *Delete* (elimina tag opcionalmente).
3. El repo de código (`README`, etc.) **casi no crece**: borrar un release no reescribe todo el historial de Git.

Comando orientativo (requiere `gh` autenticado):

```bash
# Listar releases
gh release list --repo eurekudev/botero-apk

# Borrar uno antiguo (ejemplo)
gh release delete v0.9.0 --repo eurekudev/botero-apk --yes
```

Automatizar “dejar solo 5” es opcional (script o Action manual); no es obligatorio.

## Checklist

- [ ] Misma firma  
- [ ] versionCode mayor  
- [ ] Nombre `botero-gtm.apk`  
- [ ] Enlace *latest* funciona  
- [ ] ≤ 5 releases activos (borrar sobrantes)
