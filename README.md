# Streaming de video y detección de rostros con ESP32-CAM

Proyecto de ingeniería 2026 · Tema 2  
**Integrantes:** Edgar Nápoles Tardío, Ernesto Daniel Casanova Pino, Amel Amador Rodríguez  
**Curso:** 2026-2027 · **Universidad:** Universidad Central “Marta Abreu” de Las Villas

## Descripción

Sistema de videovigilancia de bajo costo basado en una **ESP32-CAM (AI-Thinker)** con cámara OV2640.
La placa crea su propia red Wi-Fi (punto de acceso) y sirve una página web donde se ve el video en
tiempo real. Desde esa página se pueden ajustar la cámara y activar la **detección de rostros**.
No necesita router ni internet.

## Video demostrativo

[Enlace al video]

## Componentes

- ESP32-CAM (AI-Thinker, módulo ESP-32S) con cámara OV2640
- Base ESP32-CAM-MB (programación por USB) **o** programador FTDI y cables jumper
- Cable USB y un teléfono o PC con Wi-Fi

## Conexiones

![Montaje](Hardware/diagrama_montaje.png)
![Conexión FTDI](Hardware/diagrama_conexion_FTDI.png)
**Con la base ESP32-CAM-MB:** se inserta la placa en la base y se conecta por USB. No requiere cables.

**Con programador FTDI (jumper del FTDI en 5V):**

| FTDI | ESP32-CAM |
|------|-----------|
| GND  | GND |
| 5V   | 5V |
| TX   | U0R (GPIO3) |
| RX   | U0T (GPIO1) |
| —    | GPIO0 → GND (solo mientras se programa) |

Después de subir el código se quita el puente GPIO0-GND y se pulsa RST.

## Configuración del entorno

1. Instalar [Arduino IDE](https://www.arduino.cc/en/software).
2. En *Archivo → Preferencias → URLs adicionales del gestor de tarjetas* añadir:
   `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`
3. En *Herramientas → Placa → Gestor de tarjetas* instalar **esp32** de Espressif, versión **2.0.17**.
4. Seleccionar:
   - Placa: **AI Thinker ESP32-CAM**
   - Partition Scheme: **Huge APP (3MB No OTA/1MB SPIFFS)**
   - Puerto: el COM de la base o del FTDI

## Cómo subir el código

1. Abrir la carpeta `CameraWebServer/` con Arduino IDE.
2. Compilar y subir.
3. Si aparece el error `No serial data received`, entrar en modo de programación: mantener el
   botón **IO0** de la base, pulsar y soltar **RST**, y soltar IO0 cuando empiece a escribir.
   Si RST no funciona, mantener IO0 mientras se conecta el cable USB.
4. Al terminar, pulsar RST (o reconectar el USB).

## Cómo usarlo

1. Alimentar la ESP32-CAM.
2. En el teléfono o PC, conectarse a la red Wi-Fi **ESP32CAM** (clave `12345678`).
3. Abrir el navegador en **http://192.168.4.1**.
4. Bajar la resolución a **CIF (400x296) o menos**, activar **Face Detection** y pulsar **Start Stream**.
   Debe aparecer un cuadro alrededor de cada rostro.

El nombre de la red y la clave se cambian en el código, en las líneas de `WiFi.softAP(...)`.

## Notas técnicas

- El video se transmite en formato **MJPEG** (secuencia de imágenes JPEG) por HTTP.
- La **detección** de rostros funciona en la ESP32-CAM porque tiene PSRAM.
- El **reconocimiento** facial (identificar a quién pertenece el rostro) no se activa en el ESP32 con el
  ejemplo oficial: solo está habilitado para el ESP32-S3.
- El código parte del ejemplo oficial *CameraWebServer* de Espressif, con dos cambios: modelo de cámara
  `CAMERA_MODEL_AI_THINKER` y modo punto de acceso en lugar de conexión a un router.

## Problemas encontrados y soluciones

| Problema | Solución |
|----------|----------|
| Error `No serial data received` al subir | Entrar en modo de programación con el botón IO0 (el botón RST de la base fallaba) |
| El ejemplo traía el modelo de cámara equivocado | Seleccionar `CAMERA_MODEL_AI_THINKER` |
| No depender de un router ni de ver la IP | Modo punto de acceso con IP fija 192.168.4.1 |

## Estructura del repositorio

```
├── README.md
├── CameraWebServer/ Código fuente de Arduino (comentado)
├── Hardware/        Diagramas de conexión y fotos del montaje
└── docs/            Informe técnico y presentación
```

## Mejoras futuras

- Alarma al detectar una persona
- Guardar fotos en la tarjeta microSD
- Notificaciones al teléfono
- Reconocimiento facial con una placa ESP32-S3

## Créditos

Basado en el ejemplo *CameraWebServer* de [Espressif / arduino-esp32](https://github.com/espressif/arduino-esp32).
