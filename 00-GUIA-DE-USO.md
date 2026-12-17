# Guía de uso del curso

Esta guía te explica cómo preparar tu entorno para seguir las lecciones: primero en el simulador Wokwi y después en la placa real.

---

## 1. Wokwi: tu laboratorio virtual

[Wokwi](https://wokwi.com) es un simulador gratuito de Arduino y ESP32 que funciona en el navegador. No necesitas instalar nada para empezar a practicar.

### Crear un proyecto nuevo

1. Ve a [https://wokwi.com](https://wokwi.com).
2. Haz clic en **"Start a new project"** (o "Nuevo proyecto").
3. Elige **ESP32** como plataforma.
4. Selecciona **"ESP32 DevKit V4"** como placa.
5. Verás dos pestañas principales:
   - **sketch.ino** — aquí va tu código C++.
   - **diagram.json** — aquí va la descripción del circuito.

### Cómo usar el diagram.json de las lecciones

Cada lección incluye un bloque `diagram.json` listo para copiar y pegar. Para usarlo:

1. En tu proyecto de Wokwi, haz clic en la pestaña **diagram.json** (junto a sketch.ino).
2. **Selecciona todo** el contenido existente (Ctrl+A).
3. **Pega** el diagram.json de la lección (Ctrl+V).
4. Haz clic en la vista del circuito (pestaña principal) para ver los componentes.
5. Si algo no aparece, recarga la página.

### Cómo usar el código de las lecciones

1. Haz clic en la pestaña **sketch.ino**.
2. Selecciona todo (Ctrl+A) y pega el código de la lección (Ctrl+V).
3. Pulsa el botón verde **▶ Play** para compilar y simular.
4. Si hay errores, aparecerán en rojo abajo. Léelos con calma.

### Trucos útiles en Wokwi

- **Monitor serie**: aparece automáticamente en la parte inferior cuando tu código usa `Serial`. Si no lo ves, haz clic en la pestaña "Serial Monitor".
- **Pausar/Reanudar**: usa el botón de pausa para detener la simulación y examinar el estado.
- **Cambiar valores en tiempo real**: puedes girar potenciómetros y pulsar botones mientras la simulación corre.
- **Guardar**: Wokwi guarda automáticamente en tu cuenta. Si no tienes cuenta, copia tu código y diagram.json a un archivo local como respaldo.
- **Compartir**: cada proyecto tiene una URL única que puedes compartir para pedir ayuda.

---

## 2. Estructura de un proyecto en Wokwi

Un proyecto de Wokwi tiene dos archivos esenciales:

### sketch.ino (el código)
```cpp
void setup() {
  // Se ejecuta una vez al encender la placa
}

void loop() {
  // Se ejecuta en bucle infinito
}
```

### diagram.json (el circuito)
```json
{
  "version": 1,
  "author": "Curso ESP32",
  "editor": "wokwi",
  "parts": [
    {
      "type": "board-esp32-devkit-c-v4",
      "id": "esp",
      "top": 0,
      "left": 0,
      "attrs": {}
    }
  ],
  "connections": []
}
```

**parts** es la lista de componentes. Cada uno tiene:
- `type`: tipo de componente (ver tabla abajo).
- `id`: nombre único que tú eliges (ej. "led1", "btn1").
- `top` y `left`: posición en píxeles (no afecta al funcionamiento, solo al aspecto visual).
- `attrs`: atributos (color del LED, valor de resistencia, etc.).

**connections** es la lista de cables. Cada cable es un array:
```json
["componente1:pin", "componente2:pin", "color", []]
```
El cuarto elemento (array vacío `[]`) es para puntos intermedios del cable; déjalo vacío.

### Componentes comunes y sus pines

| Componente       | type en Wokwi              | Pines                                    | attrs comunes                |
|------------------|----------------------------|------------------------------------------|------------------------------|
| ESP32 DevKit V4  | `board-esp32-devkit-c-v4`  | `2`, `4`, `23`, `3V3`, `GND.1`, `GND.2` | —                            |
| LED              | `wokwi-led`                | `A` (ánodo +), `C` (cátodo −)           | `"color": "red"`             |
| Resistencia      | `wokwi-resistor`           | `1`, `2`                                 | `"value": "220"`        |
| Pulsador         | `wokwi-pushbutton`         | `1.l`, `2.l`, `1.r`, `2.r`              | `"color": "green"`           |
| Potenciómetro    | `wokwi-potentiometer`      | `GND`, `SIG`, `VCC`                     | —                            |
| Buzzer           | `wokwi-buzzer`             | `1` (+), `2` (−)                         | —                            |
| Servo            | `wokwi-servo`              | `PWM`, `V+`, `GND`                      | —                            |
| DHT22            | `wokwi-dht22`              | `VCC`, `SDA`, `NC`, `GND`               | —                            |
| Ultrasonidos     | `wokwi-hc-sr04`            | `VCC`, `TRIG`, `ECHO`, `GND`            | —                            |
| LCD 16x2 (I2C)   | `wokwi-lcd1602`            | `VCC`, `GND`, `SDA`, `SCL`              | `"pins": "i2c"`              |

### Pines del ESP32 en Wokwi

En las conexiones, los pines del ESP32 se referencian así:
- GPIO: `"esp:2"`, `"esp:4"`, `"esp:23"`, etc. (solo el número).
- Alimentación: `"esp:3V3"`, `"esp:5V"`, `"esp:VIN"`.
- Masa: `"esp:GND.1"`, `"esp:GND.2"`.

### Pines del pulsador

El pulsador tiene 4 patas en forma de H:
```
  1.l ---- 1.r
       ||          ← al pulsar se conectan 1 con 2
  2.l ---- 2.r
```
- `1.l` y `1.r` están siempre conectados entre sí (mismo conductor).
- `2.l` y `2.r` están siempre conectados entre sí (mismo conductor).
- Al pulsar, se conectan 1 con 2.

Conexión típica con `INPUT_PULLUP`: un lado a GPIO, el otro a GND.

---

## 3. Pines seguros del ESP32

No todos los pines del ESP32 son iguales. Esta tabla te ayuda a elegir:

| Pines       | ¿Se puede usar? | Notas                                                  |
|-------------|-----------------|--------------------------------------------------------|
| GPIO 0      | Con cuidado     | Strapping pin (boot). Tiene pullup interno. Evítalo.  |
| GPIO 1      | No recomendado  | TX del puerto serie (Serial). Usarlo rompe el monitor.|
| GPIO 2      | Sí              | LED integrado en muchas placas. Strapping pin.        |
| GPIO 3      | No recomendado  | RX del puerto serie (Serial).                         |
| GPIO 4      | Sí              | Uso general. Perfecto para LEDs, sensores, etc.       |
| GPIO 5      | Sí (cuidado)    | Strapping pin. Funciona bien como salida.             |
| GPIO 6–11   | **NO**          | Conectados a la memoria flash. Usarlos cuelga la placa.|
| GPIO 12     | Sí (cuidado)    | Strapping pin. Si está en HIGH al arrancar, falla el boot.|
| GPIO 13–15  | Sí              | GPIO 15 es strapping pin pero funciona bien.          |
| GPIO 16–33  | Sí              | Los más seguros para uso general.                     |
| GPIO 34–39  | Solo entrada    | No tienen pullup interno. No sirven como salida.      |

**Regla de oro**: para las lecciones, usa preferentemente GPIO 4, 5, 13–33 como salidas y GPIO 34–39 como entradas.

---

## 4. Diferencias clave entre ESP32 y Arduino Uno

| Característica      | Arduino Uno         | ESP32 DevKit V4         |
|---------------------|---------------------|-------------------------|
| Voltaje lógico      | 5 V                 | **3,3 V**               |
| Velocidad (CPU)     | 16 MHz              | 240 MHz (dual core)     |
| RAM                 | 2 KB                | 520 KB                  |
| Flash               | 32 KB               | 4 MB                    |
| ADC                 | 10 bits (0–1023)    | **12 bits (0–4095)**    |
| PWM                 | `analogWrite()`     | **`ledcWrite()`** (API LEDC) |
| WiFi                | No (necesita módulo)| **Integrado**           |
| Bluetooth           | No                  | **BT Classic + BLE**    |
| Pines solo entrada  | No tiene            | **GPIO 34–39**          |
| Pines prohibidos    | No tiene            | **GPIO 6–11**           |
| Baudrate recomendado| 9600                | **115200**              |

---

## 5. Pasar de Wokwi a la placa real

Cuando domines un ejercicio en el simulador, puedes montarlo en tu ESP32 físico.

### Instalar Arduino IDE

1. Descarga Arduino IDE desde [https://www.arduino.cc/en/software](https://www.arduino.cc/en/software).
2. Instálalo normalmente.

### Añadir soporte para ESP32

1. Abre Arduino IDE → **Archivo** → **Preferencias**.
2. En "Gestor de URLs adicionales de tarjetas", pega:
   ```
   https://espressif.github.io/arduino-esp32/package_esp32_index.json
   ```
3. Ve a **Herramientas** → **Placa** → **Gestor de tarjetas**.
4. Busca "esp32" e instala **"esp32 by Espressif Systems"**.
5. Selecciona tu placa: **Herramientas** → **Placa** → **ESP32 Dev Module**.

### Conectar la placa

1. Conecta el ESP32 al PC con un cable USB (que lleve datos, no solo carga).
2. En **Herramientas** → **Puerto**, selecciona el puerto COM que aparezca (ej. COM3, COM5).
3. Si no aparece ningún puerto, puede que necesites instalar el driver CH340 o CP2102 (busca el chip que tiene tu placa cerca del USB).

### Subir código

1. Copia el código del sketch.ino de Wokwi a Arduino IDE.
2. Pulsa el botón **→ (Subir)**.
3. Cuando veas "Connecting...", puede que tengas que mantener pulsado el botón **BOOT** de la placa durante 2-3 segundos.
4. Cuando diga "Done uploading", suelta el botón y pulsa **EN** (reset) si es necesario.

### Montar el circuito

1. Usa una **protoboard** (placa de pruebas) para conectar los componentes.
2. Sigue el mismo esquema de pines que el diagram.json.
3. **Importante**: el ESP32 trabaja a 3,3 V. No conectes sensores de 5 V directamente a los pines GPIO sin un divisor de tensión o level shifter.
4. Conecta siempre GND del ESP32 con GND de los componentes externos.
5. Usa resistencias de 220 Ω–330 Ω para los LEDs.

### Diferencias entre simulador y placa real

| Aspecto              | Wokwi (simulador)          | Placa real                       |
|----------------------|----------------------------|----------------------------------|
| Velocidad            | Puede ir más lento         | Tiempo real                      |
| Errores de cableado  | No existen                 | Causa principal de fallos        |
| Sensores             | Valores ideales            | Ruido, tolerancias, calibración  |
| WiFi                 | Simulado (limitado)        | WiFi real, necesitas red         |
| Alimentación         | Ilimitada                  | Cuidado con el consumo de corriente |
| Depuración           | Fácil (pausa, inspección)  | Monitor serie + paciencia        |

---

## 6. Convenciones del curso

- **Colores de cables** en los diagramas:
  - 🔴 Rojo = alimentación (3,3 V o 5 V)
  - ⚫ Negro = masa (GND)
  - 🟢 Verde / 🔵 Azul / 🟠 Naranja = señales (GPIO)

- **Código**: todo el código usa el estilo de Arduino IDE (funciones `setup()` y `loop()`).

- **Comentarios**: el código está comentado en español. Las líneas nuevas de cada lección llevan comentarios explicativos.

- **Nomenclatura de pines**: siempre usamos el número GPIO, no el número físico del pin en la placa.

---

## 7. Si algo no funciona

### En Wokwi
1. Revisa que el diagram.json no tenga errores de sintaxis (comas, comillas).
2. Comprueba que los nombres de pines coincidan con la tabla de arriba.
3. Recarga la página si los componentes no aparecen.
4. Mira la consola de errores (parte inferior) para mensajes del compilador.

### En la placa real
1. ¿El cable USB lleva datos? Algunos cables solo cargan.
2. ¿Seleccionaste el puerto y la placa correctos en Arduino IDE?
3. ¿Mantuviste BOOT al subir el código?
4. ¿Las conexiones de GND están bien? Un GND suelto causa comportamiento errático.
5. ¿Estás usando un pin prohibido (GPIO 6–11) o solo de entrada (GPIO 34–39) como salida?

---

¡Listo! Con esta guía puedes empezar cualquier lección del curso. Si es tu primera vez, ve a la **Lección 01: Salidas digitales**.