# Lección 15: ESP32 — WiFi, servidor web, Bluetooth y deep sleep

## Objetivo
Aprovechar las capacidades exclusivas del ESP32: conectarse a WiFi, crear un servidor web para controlar LEDs desde el navegador, comunicarse por Bluetooth y ahorrar energía con deep sleep.

---

## Antes de empezar

**Requisitos**: Lecciones 01–14.

**Repaso exprés**:
- El ESP32 tiene WiFi y Bluetooth integrados (Arduino Uno no).
- `#include <Libreria.h>` carga código externo.
- Las clases agrupan datos y métodos: `MiClase objeto; objeto.metodo();`.
- `millis()` permite temporizar sin bloquear.
- `Serial.begin(115200)` abre el monitor serie para depuración.
- Los pines ADC2 (GPIO 0, 2, 4, 12-15, 25-27) **no funcionan** cuando WiFi está activo. Usa ADC1 (GPIO 32-39) para sensores analógicos con WiFi.

---

## Concepto

El ESP32 es mucho más que un Arduino con más pines. Es un microcontrolador con **conectividad inalámbrica** integrada:

- **WiFi Station**: se conecta a tu router como un dispositivo más. Puede acceder a Internet o ser accedido desde tu red local.
- **WiFi Access Point**: crea su propia red WiFi a la que te conectas directamente (sin router).
- **Servidor web**: sirve páginas HTML que puedes abrir en cualquier navegador. Perfecto para interfaces de control.
- **Bluetooth Classic**: comunicación serie inalámbrica (como un cable serie invisible).
- **Deep sleep**: apaga casi todo el chip para consumir microamperios. Se despierta por temporizador, botón o sensor táctil.

Analogía: si Arduino Uno es un teléfono fijo, el ESP32 es un smartphone: hace lo mismo que el fijo y mucho más.

Esta lección tiene **4 secciones** independientes. Puedes hacer solo las que necesites.

---

## Montaje en Wokwi

Para las 4 secciones usamos el mismo circuito simple: un LED en GPIO 23.

```json
{
  "version": 1,
  "author": "Curso ESP32",
  "editor": "wokwi",
  "parts": [
    {"type": "board-esp32-devkit-c-v4", "id": "esp", "top": 0, "left": 0, "attrs": {}},
    {"type": "wokwi-resistor", "id": "r1", "top": 180, "left": 200, "attrs": {"value": "220"}},
    {"type": "wokwi-led", "id": "led1", "top": 130, "left": 230, "attrs": {"color": "red"}}
  ],
  "connections": [
    ["esp:23", "r1:1", "orange", []],
    ["r1:2", "led1:A", "orange", []],
    ["led1:C", "esp:GND.1", "black", []]
  ]
}
```

---

## Sección A: WiFi Station (conectarse a una red)

```cpp
// 15A: Conectarse a WiFi e imprimir la IP
#include <WiFi.h>  // Librería WiFi integrada en el ESP32

const char* SSID = "Wokwi-GUEST";     // Nombre de tu red WiFi
const char* PASSWORD = "";              // Contraseña (vacía en Wokwi)
// En tu casa, cambia a: const char* SSID = "TuRedWiFi";
//                        const char* PASSWORD = "TuContraseña";

void setup() {
  Serial.begin(115200);
  delay(1000);

  Serial.print("Conectando a WiFi");
  WiFi.begin(SSID, PASSWORD);  // Iniciar conexión

  // Esperar hasta estar conectado
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println();
  Serial.println("Conectado!");
  Serial.print("Direccion IP: ");
  Serial.println(WiFi.localIP());  // Mostrar la IP asignada
}

void loop() {
  // La conexión se mantiene automáticamente
}
```

> **En Wokwi**: usa `"Wokwi-GUEST"` como SSID y `""` como contraseña. Es una red simulada que siempre funciona.

---

## Sección B: Servidor web (controlar LED desde el navegador)

```cpp
// 15B: Servidor web para encender/apagar un LED
#include <WiFi.h>
#include <WebServer.h>  // Librería de servidor web integrada

const char* SSID = "Wokwi-GUEST";
const char* PASSWORD = "";
const int PIN_LED = 23;

WebServer servidor(80);  // Crear servidor en puerto 80 (HTTP estándar)

// Función que genera la página HTML
String generarHTML(bool estadoLed) {
  String html = "<!DOCTYPE html><html><head>";
  html += "<meta charset='UTF-8'>";
  html += "<meta name='viewport' content='width=device-width, initial-scale=1'>";
  html += "<title>ESP32 Control</title>";
  html += "<style>";
  html += "body{font-family:Arial;text-align:center;margin-top:50px;background:#1a1a2e;color:#eee;}";
  html += "h1{color:#e94560;}";
  html += ".btn{display:inline-block;padding:20px 40px;margin:10px;font-size:20px;";
  html += "border:none;border-radius:10px;cursor:pointer;color:white;}";
  html += ".on{background:#27ae60;} .off{background:#e74c3c;}";
  html += ".estado{font-size:24px;margin:20px;}";
  html += "</style></head><body>";
  html += "<h1>Control ESP32</h1>";
  html += "<div class='estado'>LED: ";
  html += estadoLed ? "<b style='color:#27ae60'>ENCENDIDO</b>" : "<b style='color:#e74c3c'>APAGADO</b>";
  html += "</div>";
  html += "<a href='/on'><button class='btn on'>Encender</button></a>";
  html += "<a href='/off'><button class='btn off'>Apagar</button></a>";
  html += "</body></html>";
  return html;
}

// Manejar la página principal
void handleRaiz() {
  bool estado = digitalRead(PIN_LED);
  servidor.send(200, "text/html", generarHTML(estado));
}

// Manejar encendido
void handleOn() {
  digitalWrite(PIN_LED, HIGH);
  servidor.send(200, "text/html", generarHTML(true));
  Serial.println("LED encendido desde web");
}

// Manejar apagado
void handleOff() {
  digitalWrite(PIN_LED, LOW);
  servidor.send(200, "text/html", generarHTML(false));
  Serial.println("LED apagado desde web");
}

void setup() {
  Serial.begin(115200);
  pinMode(PIN_LED, OUTPUT);

  // Conectar WiFi
  WiFi.begin(SSID, PASSWORD);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nWiFi conectado!");
  Serial.print("Abre en tu navegador: http://");
  Serial.println(WiFi.localIP());

  // Configurar rutas del servidor
  servidor.on("/", handleRaiz);      // Página principal
  servidor.on("/on", handleOn);       // URL para encender
  servidor.on("/off", handleOff);     // URL para apagar

  servidor.begin();  // Iniciar el servidor
  Serial.println("Servidor web iniciado");
}

void loop() {
  servidor.handleClient();  // Atender peticiones de los navegadores
}
```

### Línea por línea (Sección B)

- **`WebServer servidor(80)`**: crea un servidor web en el puerto 80 (el estándar para HTTP).
- **`servidor.on("/on", handleOn)`**: cuando alguien visita `http://IP/on`, se ejecuta la función `handleOn`.
- **`servidor.send(200, "text/html", html)`**: responde con código 200 (OK), tipo HTML, y el contenido.
- **`servidor.handleClient()`**: DEBE estar en `loop()`. Revisa si hay clientes conectados y los atiende.
- **`generarHTML()`**: construye una página HTML con botones. No necesitas saber HTML a fondo; es un String con formato especial.

---

## Sección C: Bluetooth Serial

```cpp
// 15C: Bluetooth Serial — controlar LED desde el móvil
// NOTA: Wokwi NO soporta Bluetooth. Este código es para placa real.
// Usa una app como "Serial Bluetooth Terminal" en Android.

#include <BluetoothSerial.h>  // Librería Bluetooth integrada

const int PIN_LED = 23;
BluetoothSerial BT;  // Crear objeto Bluetooth

void setup() {
  Serial.begin(115200);
  pinMode(PIN_LED, OUTPUT);

  BT.begin("ESP32-MiPlaca");  // Nombre visible en Bluetooth
  Serial.println("Bluetooth iniciado. Busca 'ESP32-MiPlaca' en tu movil.");
}

void loop() {
  // Recibir datos por Bluetooth (igual que Serial)
  if (BT.available()) {
    char c = BT.read();
    Serial.print("BT recibido: ");
    Serial.println(c);

    if (c == '1') {
      digitalWrite(PIN_LED, HIGH);
      BT.println("LED encendido");
    } else if (c == '0') {
      digitalWrite(PIN_LED, LOW);
      BT.println("LED apagado");
    }
  }

  // También puedes enviar desde Serial a Bluetooth
  if (Serial.available()) {
    char c = Serial.read();
    BT.write(c);
  }
}
```

> **Importante**: Wokwi no simula Bluetooth. Este ejemplo es para cuando tengas la placa real. La API es casi idéntica a `Serial`: `BT.begin()`, `BT.available()`, `BT.read()`, `BT.println()`.

---

## Sección D: Deep Sleep (ahorro de energía)

```cpp
// 15D: Deep sleep con despertar por temporizador
// El ESP32 duerme 5 segundos, se despierta, parpadea y vuelve a dormir

const int PIN_LED = 23;
const int TIEMPO_DORMIDO = 5;  // Segundos

// Factor de conversión de segundos a microsegundos
const uint64_t FACTOR_US = 1000000;

void setup() {
  Serial.begin(115200);
  pinMode(PIN_LED, OUTPUT);
  delay(500);

  Serial.println("Despierto!");

  // Parpadear 3 veces para indicar que está activo
  for (int i = 0; i < 3; i++) {
    digitalWrite(PIN_LED, HIGH);
    delay(200);
    digitalWrite(PIN_LED, LOW);
    delay(200);
  }

  Serial.print("Entrando en deep sleep por ");
  Serial.print(TIEMPO_DORMIDO);
  Serial.println(" segundos...");

  // Configurar temporizador de despertar
  esp_sleep_enable_timer_wakeup(TIEMPO_DORMIDO * FACTOR_US);

  // Entrar en deep sleep
  Serial.flush();           // Asegurar que el mensaje se envíe
  esp_deep_sleep_start();   // ¡Aquí el ESP32 se "apaga"!

  // NADA después de esta línea se ejecuta
  Serial.println("Esto nunca se imprime");
}

void loop() {
  // En deep sleep, loop() nunca se ejecuta.
  // Al despertar, el ESP32 se reinicia y ejecuta setup() de nuevo.
}
```

### Línea por línea (Sección D)

- **`esp_sleep_enable_timer_wakeup(microsegundos)`**: configura el temporizador de despertar. Recibe el tiempo en microsegundos (1 segundo = 1.000.000 µs).
- **`esp_deep_sleep_start()`**: el ESP32 entra en modo de bajo consumo. Solo consume ~10 µA. Al despertar, se **reinicia completamente** (ejecuta `setup()` de nuevo).
- **`Serial.flush()`**: espera a que se envíen todos los datos pendientes antes de dormir.
- **`loop()` está vacío**: porque el programa nunca llega ahí. Al despertar, vuelve a `setup()`.

Otros modos de despertar (no incluidos en el ejemplo):
- **Touch**: `esp_sleep_enable_touchpad_wakeup()` — despierta al tocar un pin táctil.
- **Externo**: `esp_sleep_enable_ext0_wakeup(pin, nivel)` — despierta cuando un pin cambia de nivel.

---

## Errores típicos

### 1. Olvidar `servidor.handleClient()` en loop()
**Error**: configurar todo el servidor web pero no llamar a `handleClient()`.
**Síntoma**: la página web nunca carga, el navegador da timeout.
**Solución**: `servidor.handleClient()` DEBE estar en `loop()`. Es lo que atiende las peticiones.

### 2. Usar ADC2 con WiFi activo
**Error**: leer `analogRead(25)` (ADC2) después de conectar WiFi.
**Síntoma**: siempre devuelve 0 o valores sin sentido.
**Solución**: si usas WiFi, usa SOLO pines ADC1 (GPIO 32–39) para lecturas analógicas.

### 3. No esperar a que WiFi se conecte
**Error**: intentar usar `WiFi.localIP()` antes de que la conexión se establezca.
**Síntoma**: la IP es 0.0.0.0.
**Solución**: usa el bucle `while (WiFi.status() != WL_CONNECTED)` antes de cualquier operación de red.

---

## Retos

### Fácil

**Reto 1 — Mostrar info WiFi**: Después de conectarte, muestra por Serial: nombre de la red, IP, fuerza de señal (RSSI) y dirección MAC.
- *Resultado esperado*: "Red: Wokwi-GUEST, IP: 10.x.x.x, RSSI: -45 dBm, MAC: AA:BB:CC:DD:EE:FF".
<details><summary>Pista</summary>

usa `WiFi.SSID()`, `WiFi.localIP()`, `WiFi.RSSI()`, `WiFi.macAddress()`.

</details>

**Reto 2 — Página personalizada**: Modifica el servidor web para que muestre tu nombre y la hora desde el arranque (millis/1000 segundos) en la página.
- *Resultado esperado*: la página muestra "Servidor de [tu nombre] - Activo: 45 s".
<details><summary>Pista</summary>

añade el valor de `millis()/1000` al HTML dentro de `generarHTML()`.

</details>

### Medio

**Reto 3 — Dos LEDs desde la web**: Añade un segundo LED (GPIO 22) y contrólalo independientemente desde la página web. Dos pares de botones ON/OFF.
- *Resultado esperado*: cada LED tiene sus propios botones en la web.
<details><summary>Pista</summary>

añade rutas `/led1on`, `/led1off`, `/led2on`, `/led2off` con `servidor.on()`.

</details>

**Reto 4 — Sensor en la web**: Muestra la lectura de un potenciómetro (GPIO 34) en la página web. La página se auto-refresca cada 2 segundos.
- *Resultado esperado*: al girar el potenciómetro, la web muestra el valor actualizado.
<details><summary>Pista</summary>

añade `<meta http-equiv='refresh' content='2'>` en el `<head>` del HTML para auto-refresco.

</details>

**Reto 5 — Contador de despertares**: Usa deep sleep con timer de 3 segundos. Cada vez que despierte, incrementa un contador y muéstralo por Serial. Pista: las variables normales se pierden al dormir.
- *Resultado esperado*: "Despertar #1", "Despertar #2", etc.
<details><summary>Pista</summary>

usa `RTC_DATA_ATTR int contador = 0;` — el atributo `RTC_DATA_ATTR` guarda la variable en memoria RTC que sobrevive al deep sleep.

</details>

### Difícil

**Reto 6 — API REST**: Crea un endpoint `/api/status` que devuelva datos en formato JSON: `{"led": true, "uptime": 45, "rssi": -50}`. Otro endpoint `/api/toggle` que cambie el LED y devuelva el nuevo estado.
- *Resultado esperado*: puedes consultar el estado desde cualquier herramienta HTTP (navegador, curl, app).
<details><summary>Pista</summary>

usa `servidor.send(200, "application/json", jsonString)`. Construye el JSON como String.

</details>

**Reto 7 — Deep sleep con botón**: Configura deep sleep que se despierte cuando se pulse un botón en GPIO 14 (ext0 wakeup). Al despertar, enciende el LED 2 segundos y vuelve a dormir.
- *Resultado esperado*: el ESP32 duerme indefinidamente hasta que pulsas el botón.
<details><summary>Pista</summary>

usa `esp_sleep_enable_ext0_wakeup(GPIO_NUM_14, 0)` — el 0 significa que despierta cuando el pin está en LOW.

</details>

---

## Mini test

**1.** ¿Qué librería se usa para WiFi en ESP32?

a) `#include <ESP8266WiFi.h>`  
b) `#include <WiFi.h>`  
c) `#include <Internet.h>`  
d) `#include <Wireless.h>`  

**2.** ¿Qué ocurre cuando el ESP32 entra en deep sleep?

a) Solo se apaga la pantalla  
b) Se reinicia completamente al despertar (ejecuta setup de nuevo)  
c) Sigue ejecutando loop pero más lento  
d) Se desconecta del USB  

**3.** ¿Para qué sirve `servidor.handleClient()` en loop()?

a) Para conectarse a WiFi  
b) Para atender las peticiones HTTP de los navegadores  
c) Para enviar emails  
d) Para medir la señal WiFi  

**4.** ¿Qué red WiFi funciona en Wokwi?

a) Cualquier red real  
b) Solo redes de 5 GHz  
c) `"Wokwi-GUEST"` con contraseña vacía  
d) No hay WiFi en Wokwi  

**5.** ¿Qué atributo preserva una variable durante deep sleep?

a) `volatile`  
b) `const`  
c) `static`  
d) `RTC_DATA_ATTR`  

<details><summary>Respuestas</summary>

1. **b**  —  2. **b**  —  3. **b**  —  4. **c**  —  5. **d**

</details>

---

## Siguiente paso

Continúa con la **Lección 16: Proyecto final integrador**. Combinarás WiFi, sensores, servidor web y todo lo aprendido en un proyecto completo: una estación meteorológica con interfaz web.
