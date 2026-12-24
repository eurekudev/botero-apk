# Botero — distribución APK (Guantánamo)

Aplicación móvil de **transporte bajo demanda** orientada a Guantánamo y entorno.  
Este repositorio es **público y solo de distribución**: contiene las **APK firmadas** publicadas en [Releases](https://github.com/eurekudev/botero-apk/releases) y la documentación de versiones.

> **El código fuente no está en este repositorio.**  
> El desarrollo se realiza en un repositorio privado de EurekuDev.

---

## Descargar la última versión

| | |
|---|---|
| **APK** | [botero-gtm.apk](https://github.com/eurekudev/botero-apk/releases/latest/download/botero-gtm.apk) |
| **Todas las versiones** | [Releases](https://github.com/eurekudev/botero-apk/releases) |
| **Notas de versión** | Ver cada release y el [CHANGELOG](./CHANGELOG.md) |

Enlace directo (siempre la última publicada):

```text
https://github.com/eurekudev/botero-apk/releases/latest/download/botero-gtm.apk
```

---

## Qué es Botero

Botero conecta **pasajeros** y **conductores** para solicitar, ofertar y completar viajes de forma sencilla, con mapas offline y flujos pensados para condiciones de red variables.

### Funcionalidades (etapa actual de prueba)

| Área | Descripción |
|------|-------------|
| **Cuenta** | Registro / acceso con teléfono y código OTP |
| **Pasajero** | Solicitar transporte, origen y destino en mapa, precio ofrecido, notas y forma de pago |
| **Conductor** | Disponibilidad, candidatos cercanos, ofertas y ejecución del viaje |
| **Viaje** | Estados de negociación y viaje activo, contacto entre partes, finalización |
| **Reputación** | Calificaciones tras completar el viaje |
| **Mapa** | Mapas offline y estimación de ruta local |
| **Modo dual** | Según el rol con el que se autentique la cuenta |

La lista se irá ampliando; los cambios concretos por versión están en el [CHANGELOG](./CHANGELOG.md).

---

## Requisitos

- **Android** 8.0 (API 26) o superior *(ajustar si el `minSdk` del proyecto difiere)*.
- Conexión a Internet para autenticación, solicitudes y sincronización (el mapa offline cubre parte del uso sin red).
- Permisos que el sistema solicitará según el uso: ubicación, notificaciones, cámara (foto de perfil), almacenamiento/instalación si actualiza desde la propia app en el futuro.

---

## Instalación (primera vez)

1. En el teléfono, permita instalar apps de **fuentes desconocidas** / del navegador o del administrador de archivos (Ajustes → Seguridad o Apps especiales, según el fabricante).
2. Descargue [botero-gtm.apk](https://github.com/eurekudev/botero-apk/releases/latest/download/botero-gtm.apk).
3. Abra el archivo e instale.
4. Otorgue los permisos que la app solicite al usar cada función.

### Actualizar a una versión nueva

1. Descargue de nuevo la APK desde el enlace de **última versión** (mismo nombre de archivo).
2. Instale **sin desinstalar** la anterior: el sistema actualizará la app si la firma es la misma y el `versionCode` es mayor.
3. Si el sistema pide desinstalar, la nueva APK está firmada con otra clave o el paquete no coincide: contacte a soporte antes de borrar datos.

---

## Versiones y releases

Cada publicación en GitHub Releases usa:

- **Tag:** `vX.Y.Z` (ejemplo: `v1.0.0`)
- **Asset obligatorio:** `botero-gtm.apk` (nombre fijo para el enlace `latest`)
- **Notas:** resumen de cambios (alineado con el CHANGELOG)

Convención:

| Cambio | `versionName` | `versionCode` |
|--------|---------------|---------------|
| Correcciones | 1.0.1, 1.0.2… | +1 en cada build |
| Mejoras / funciones | 1.1.0, 1.2.0… | +1 en cada build |
| Cambio mayor | 2.0.0 | +1 en cada build |

El número que ve el usuario es `versionName`. El sistema Android usa `versionCode` (entero creciente) para decidir si una APK es más nueva.

Opcional en cada release: archivo `version.json` con metadatos para comprobación de actualización (ver plantilla en el repositorio cuando se active).

---

## Privacidad (resumen)

Botero trata datos necesarios para el servicio de transporte (cuenta, ubicación en uso, datos del viaje).  
El detalle de tratamiento se comunicará en la app y/o política de privacidad de EurekuDev.  
Este repositorio **no** almacena bases de datos de usuarios: solo artefactos de instalación y documentación.

---

## Soporte

- **Organización:** [EurekuDev](https://github.com/eurekudev)
- **Incidencias de la APK / instalación:** abra un [Issue](https://github.com/eurekudev/botero-apk/issues) en este repositorio (instalación, descarga, versión).
- **Producto / cuenta / viajes:** canal de soporte que indique EurekuDev en la app o en sus canales oficiales.

Al reportar un problema, incluya si es posible: modelo del teléfono, versión de Android, `versionName` de Botero y pasos para reproducir.

---

## Problemas conocidos (etapa de prueba)

- La calidad de la ruta en mapa depende del grafo offline embebido; puede no coincidir siempre con la vía más corta en la ciudad.
- Sin conexión, el acceso a funciones online está limitado; la app informa del estado de red.
- La distribución es por **sideload** (fuera de Google Play): el sistema mostrará avisos de seguridad normales al instalar.

La lista se actualiza en el CHANGELOG y en las notas de cada release.

---

## Aviso legal y sideloading

- Usted instala el software **bajo su responsabilidad**, desde una fuente publicada por EurekuDev.
- Active solo los orígenes de instalación que considere seguros.
- Botero en esta fase se ofrece para **pruebas**; pueden existir errores y cambios de comportamiento entre versiones.
- El código fuente permanece **privado**; este repositorio no otorga licencia de uso del código ni de marcas más allá de la instalación del binario publicado.

---

## Publicación (mantenimiento interno)

No forma parte del uso por el pasajero/conductor. Resumen para el equipo:

1. Compilar APK **release** firmada con el keystore de distribución.
2. Incrementar `versionCode` y `versionName`.
3. Probar instalación limpia y actualización sobre la build anterior.
4. Crear Release con tag `vX.Y.Z`, adjuntar **`botero-gtm.apk`**, actualizar CHANGELOG.
5. Verificar el enlace `latest/download/botero-gtm.apk`.

---

## Licencia

Documentación de este repositorio: uso informativo.  
La aplicación Botero y sus derechos pertenecen a **EurekuDev**. Todos los derechos reservados salvo acuerdo distinto.
