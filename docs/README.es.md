# Luma Control

Agrupa notificaciones y ajusta el brillo de la pantalla.

**[Cómo empezar](#compilar)** · [English](../README.md) · [Contacto](https://github.com/Santiagoc57/LumaPanel/issues/new?title=Contacto%20%7C%20Luma%20Control) · [![CI](https://github.com/Santiagoc57/LumaPanel/actions/workflows/build.yml/badge.svg)](https://github.com/Santiagoc57/LumaPanel/actions/workflows/build.yml)

**Primera prueba.** Instala la app de Android y revisa los permisos de cada función. Prueba la agrupación con notificaciones ficticias antes de dar acceso en tu teléfono habitual.

<img src="assets/social-preview.png" width="480" alt="Luma Control · Android · Notifications">

La persiana de Android está llena y es igual en todos los teléfonos; su brillo adaptativo aprende lento y cambia de
opinión todo el tiempo. **Luma Panel** la reemplaza por una más limpia que agrupa las notificaciones, te deja
responder, posponer y ocultar, y pone la música, el brillo y los botones a un deslizar. **Luma Control** sigue una
curva de brillo que dibujas una vez. Las dos viven en el mismo APK (paquete `com.lumacontrol.android`).

> [!NOTE]
> Hecha para un Motorola edge+ 2022 con Android 14; funciona en otros teléfonos, pero algunos trucos del panel
> dependen de esa capa. También es parte del [monorepo Luma](https://github.com/Santiagoc57/LumaBright).

## Funciones

### Luma Panel (notificaciones)

| Función | Descripción |
| --- | --- |
| **Persiana propia** | Baja desde la franja superior y el panel sigue tu dedo. Reemplaza la del sistema solo cuando de verdad está abierta, así no estorba con los avisos emergentes. |
| **Nuevas y Anteriores** | Notificaciones separadas en *Nuevas* y *Anteriores*, apiladas por ráfagas, con una píldora «en curso» para llamadas y temporizadores. |
| **Gestos** | Deslizar corto → opciones (posponer, silenciar, ocultar, ajustes); deslizar largo → descartar. |
| **Respuestas sugeridas** | Las de Android, luego las de la app y luego reglas en español. |
| **Recordar después** | Devuelve una notificación a la hora que elijas. |
| **Borrar todo** | Las que no se pueden borrar se ocultan dentro de Luma. |
| **Botones rápidos** | Wi‑Fi, Bluetooth, datos, ubicación, avión, linterna, billetera y perfiles en páginas; al instante con Shizuku, por Ajustes si no. |
| **Tarjeta de música** | Tarjeta grande con la portada difuminada y botones grandes; en YouTube, fila de velocidad. |
| **Widgets y botones** | *Luma Eventos* (hasta tres tarjetas de vidrio con música y velocidad), widget del panel y botones en Ajustes rápidos. |
| **Notas** | «📌 Fijar en Luma» desde cualquier texto seleccionado o Compartir: la nota queda en el panel y en el widget hasta que la quites. |
| **Capturas** | Deslizar tres dedos hacia abajo (Shizuku) y una tarjeta para recortar, compartir o mandar a la papelera. |
| **Atenuador nocturno** | Capa negra o ámbar para cuando el brillo mínimo sigue siendo mucho. |
| **Modo banco** | Apaga el servicio de accesibilidad del panel por 10 minutos para que abran las apps de bancos y vuelve solo. Sin el permiso de adb, una notificación avisa para activarlo. |

### Luma Control (brillo)

| Función | Descripción |
| --- | --- |
| **Tu propia curva de lux** | La luz se filtra y se convierte en brillo con interpolación logarítmica, límite de velocidad y banda muerta, para que nunca parpadee. |
| **Automático o fijo** | Seguir la luz o mantener un porcentaje dentro de tus límites. Perfiles **dormir** (No molestar + 5 %) y **cine** (vibración + 9 %). |
| **Detener seguro** | Al detener se restaura el modo anterior; *Recuperar brillo automático* lo arregla si Android cerró la app. |
| **Bienvenida y ayuda** | Un recorrido animado la primera vez, cómo se usa, qué pasa con tus datos, pasarle la app a alguien y un botón para borrar todo. |

### Luma Audio

| Función | Descripción |
| --- | --- |
| **Más bajo o más alto** | Ganancia global de −30 a +12 dB delante de todo el audio, por defecto solo con audífonos Bluetooth, para que el volumen más bajo por fin sea bajo. Un limitador evita que se sature al subir. |
| **Recuerda** | Restaura el volumen de audífonos que dejaste; se ajusta en vivo desde su notificación. |

## Cómo funciona

```mermaid
flowchart LR
  subgraph app["APK de Luma Control"]
    panel["PanelService<br/>(servicio de accesibilidad)<br/>franja · ventana del panel · botones"]
    notif["NotifListener<br/>historial · pilas · respuestas"]
    bright["BrightnessService<br/>sensor de luz → curva"]
    audio["BtVolume<br/>DynamicsProcessing en la sesión 0"]
  end
  notif --> panel
  sh["Shizuku (opcional)<br/>botones al instante · captura con 3 dedos"] --> panel
  clima["Luma Clima<br/>WeatherProvider (misma firma)"] --> panel
  panel --> widget["Widgets · botones rápidos"]
  bright --> sys["Settings.System<br/>SCREEN_BRIGHTNESS"]
```

El servicio de accesibilidad solo se usa para dibujar el panel y pulsar los interruptores que tocas. El control de
brillo no necesita internet ni root. Solo se conecta para ver si hay versión nueva.

## Compilar

Necesitas JDK 21, el SDK de Android 34 y Gradle 8.7.

```bash
git clone https://github.com/Santiagoc57/LumaPanel.git
cd LumaPanel
gradle :app:assembleDebug
```

El APK queda en `app/build/outputs/apk/debug/app-debug.apk`. Cada push compila en GitHub Actions (artefacto
`LumaPanel-APK`). Para firmar siempre con la misma clave, guarda los secretos `LUMA_KEYSTORE_B64` y
`LUMA_KEYSTORE_PASSWORD`; sin ellos se usa la clave de depuración. La clave **nunca** se guarda en el repositorio.

## Primera vez

1. Concede *Modificar ajustes del sistema*, toca **Activar control** y elige Automático o Fijo.
2. Para el panel, activa *Luma Panel* en Ajustes › Accesibilidad y permite el acceso a notificaciones.
3. Opcional: instala [Shizuku](https://shizuku.rikka.app) para botones al instante y la captura con tres dedos.
4. En teléfonos que cierran apps en segundo plano: Ajustes › Aplicaciones › Luma Control › Batería ›
   *Sin restricciones*.

## Estructura

```text
app/src/main/java/com/lumacontrol/android/
  PanelService            el panel: ventanas, botones, música, notificaciones, velocidad de YouTube
  NotifListener           historial y autolimpieza
  PanelSettingsActivity   ajustes con buscador y secciones
  EventsWidget, PanelWidget, LumaWidget, *Tile   widgets y botones de Ajustes rápidos
  BrightnessService, Curve, MainActivity        control de brillo
  BtVolume, AudioActivity                       Luma Audio
  Extras, ThreeFinger, Shot*Activity            atenuador y capturas
  PinActivity, ReminderReceiver                 notas y recordatorios
  Sh                                            comandos por Shizuku
  BankMode                                      modo banco
  WelcomeActivity, HelpActivity                 bienvenida, ayuda y compartir
```

## Créditos

La separación *Nuevas / Anteriores*, las pilas y la píldora «en curso» se inspiran en
[Chronotif](https://github.com/nagarete/chronotif) de nagarete (GPL-3.0). No se copió código.
API de [Shizuku](https://github.com/RikkaApps/Shizuku) (Apache 2.0). Licencia del código: [MIT](../LICENSE).

## Contacto y colaboración

¿Te interesa Luma Control o quieres colaborar? [No dudes en contactarme por GitHub](https://github.com/Santiagoc57/LumaPanel/issues/new?title=Contacto%20%7C%20Luma%20Control).

[Reporta un error](https://github.com/Santiagoc57/LumaPanel/issues/new?template=bug.md) o [propón una mejora](https://github.com/Santiagoc57/LumaPanel/issues/new?template=feature.md). Para empezar, prueba la guía y envía una corrección con el paso que te generó dudas.

Los reportes son públicos. Omite datos personales y credenciales. Si te resultó útil, puedes dejar una estrella o [ver mis otros proyectos](https://github.com/Santiagoc57?tab=repositories).
