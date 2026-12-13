# Lección 16: Proyecto final integrador — Estación meteorológica con interfaz web

## Objetivo
Integrar todo lo aprendido en un proyecto completo: una estación meteorológica que lee temperatura y humedad con un DHT22, muestra los datos en una página web accesible desde cualquier dispositivo de tu red, e indica alertas con un LED.

---

## Antes de empezar

**Requisitos**: Todas las lecciones anteriores (01–15).

**Repaso exprés**:
- **WiFi**: `WiFi.begin(ssid, password)`, esperar `WL_CONNECTED`, obtener IP con `WiFi.localIP()`.
- **Servidor web**: `WebServer servidor(80)`, definir rutas con `servidor.on()`, responder con `servidor.send()`, atender con `servidor.handleClient()`.
- **DHT22**: `#include <DHT.h>`, crear objeto `DHT dht(pin, DHT22)`, leer con `dht.readTemperature()` y `dht.readHumidity()`.
- **millis()**: temporizar sin bloquear con `if (millis() - anterior >= intervalo)`.
- **Funciones**: organizar el código en bloques reutilizables.

---

## Concepto

Este proyecto combina hardware y software en un sistema completo:

1. **Sensor DHT22** → lee temperatura y humedad del ambiente.
2. **ESP32** → procesa los datos, los almacena y los sirve por WiFi.
3. **Servidor web** → presenta los datos en una página con diseño limpio.
4. **LED de alerta** → se enciende si la temperatura supera un umbral.
5. **millis()** → lee el sensor cada 2 segundos sin bloquear el servidor.

Es el mismo principio de cualquier dispositivo IoT (Internet of Things): sensor → procesamiento → comunicación → visualización.

No te asustes por la cantidad de código. Ya conoces cada pieza individual. Aquí solo las juntamos.

---

## Montaje en Wokwi

**Componentes**:
- 1 × ESP32 DevKit V4
- 1 × DHT22
- 1 × LED rojo (alerta)
- 1 × Resistencia 220 Ω

**Pines**: GPIO 15 (DHT22), GPIO 23 (LED alerta).

```json
{
  "version": 1,
  "author": "Curso ESP32",
  "editor": "wokwi",
  "parts": [
    {"type": "board-esp32-devkit-c-v4", "id": "esp", "top": 0, "left": 0, "attrs": {}},
    {"type": "wokwi-dht22", "id": "dht1", "top": 200, "left": 80, "attrs": {}},
    {"type": "wokwi-resistor", "id": "r1", "top": 180, "left": 320, "attrs": {"value": "220"}},
    {"type": "wokwi-led", "id": "led1", "top": 130, "left": 350, "attrs": {"color": "red"}}
  ],
  "connections": [
    ["dht1:VCC", "esp:3V3", "red", []],
    ["dht1:SDA", "esp:15", "green", []],
    ["dht1:GND", "esp:GND.1", "black", []],
    ["esp:23", "r1:1", "orange", []],
    ["r1:2", "led1:A", "orange", []],
    ["led1:C", "esp:GND.2", "black", []]
  ]
}
```

---

## Código de ejemplo

```cpp
// =============================================================
// PROYECTO FINAL: Estación Meteorológica con Interfaz Web
// =============================================================
// Combina: WiFi, servidor web, DHT22, millis(), funciones
// =============================================================

#include <WiFi.h>
#include <WebServer.h>
#include <DHT.h>

// --- Configuración WiFi ---
const char* SSID = "Wokwi-GUEST";
const char* PASSWORD = "";

// --- Pines ---
const int PIN_DHT = 15;
const int PIN_LED = 23;

// --- Umbrales ---
const float TEMP_ALERTA = 30.0;  // °C

// --- Objetos ---
DHT dht(PIN_DHT, DHT22);
WebServer servidor(80);

// --- Variables de lectura ---
float temperatura = 0.0;
float humedad = 0.0;
bool lecturaValida = false;

// --- Temporización con millis ---
unsigned long ultimaLectura = 0;
const unsigned long INTERVALO_LECTURA = 2000;  // 2 segundos

// --- Contador de lecturas ---
unsigned long totalLecturas = 0;

// =====================
//  FUNCIONES AUXILIARES
// =====================

// Leer sensor (si ha pasado el intervalo)
void leerSensor() {
  if (millis() - ultimaLectura >= INTERVALO_LECTURA) {
    ultimaLectura = millis();

    float t = dht.readTemperature();
    float h = dht.readHumidity();

    if (!isnan(t) && !isnan(h)) {
      temperatura = t;
      humedad = h;
      lecturaValida = true;
      totalLecturas++;

      // Alerta LED
      digitalWrite(PIN_LED, temperatura > TEMP_ALERTA ? HIGH : LOW);

      // Log por Serial
      Serial.print("[");
      Serial.print(totalLecturas);
      Serial.print("] Temp: ");
      Serial.print(temperatura, 1);
      Serial.print(" C | Hum: ");
      Serial.print(humedad, 1);
      Serial.println(" %");
    } else {
      Serial.println("Error de lectura DHT22");
    }
  }
}

// Generar página HTML principal
String generarPaginaPrincipal() {
  unsigned long segundosActivo = millis() / 1000;
  int horas = segundosActivo / 3600;
  int minutos = (segundosActivo % 3600) / 60;
  int segs = segundosActivo % 60;

  String html = "<!DOCTYPE html><html><head>";
  html += "<meta charset='UTF-8'>";
  html += "<meta name='viewport' content='width=device-width, initial-scale=1'>";
  html += "<meta http-equiv='refresh' content='5'>";  // Auto-refresco cada 5 s
  html += "<title>Estacion Meteo ESP32</title>";
  html += "<style>";
  html += "* {margin:0;padding:0;box-sizing:border-box;}";
  html += "body {font-family:'Segoe UI',Arial,sans-serif;background:#0f0f23;color:#e0e0e0;padding:20px;}";
  html += ".container {max-width:600px;margin:0 auto;}";
  html += "h1 {text-align:center;color:#00d4ff;margin-bottom:20px;font-size:24px;}";
  html += ".card {background:#1a1a3e;border-radius:12px;padding:20px;margin:15px 0;";
  html += "border-left:4px solid #00d4ff;}";
  html += ".card h2 {color:#00d4ff;font-size:16px;margin-bottom:10px;}";
  html += ".valor {font-size:36px;font-weight:bold;}";
  html += ".unidad {font-size:18px;color:#888;}";
  html += ".temp {color:#ff6b6b;}";
  html += ".hum {color:#48dbfb;}";
  html += ".alerta {background:#3d1a1a;border-left-color:#ff6b6b;}";
  html += ".ok {border-left-color:#27ae60;}";
  html += ".info {font-size:12px;color:#666;text-align:center;margin-top:20px;}";
  html += "</style></head><body>";
  html += "<div class='container'>";
  html += "<h1>Estacion Meteorologica</h1>";

  if (lecturaValida) {
    // Tarjeta de temperatura
    html += "<div class='card ";
    html += (temperatura > TEMP_ALERTA) ? "alerta" : "ok";
    html += "'><h2>Temperatura</h2>";
    html += "<span class='valor temp'>" + String(temperatura, 1) + "</span>";
    html += "<span class='unidad'> °C</span>";
    if (temperatura > TEMP_ALERTA) {
      html += "<br><small style='color:#ff6b6b;'>ALERTA: Temperatura alta</small>";
    }
    html += "</div>";

    // Tarjeta de humedad
    html += "<div class='card ok'><h2>Humedad</h2>";
    html += "<span class='valor hum'>" + String(humedad, 1) + "</span>";
    html += "<span class='unidad'> %</span></div>";
  } else {
    html += "<div class='card'><h2>Esperando datos del sensor...</h2></div>";
  }

  // Información del sistema
  html += "<div class='card'><h2>Sistema</h2>";
  html += "<p>Tiempo activo: " + String(horas) + "h " + String(minutos) + "m " + String(segs) + "s</p>";
  html += "<p>Lecturas realizadas: " + String(totalLecturas) + "</p>";
  html += "<p>WiFi RSSI: " + String(WiFi.RSSI()) + " dBm</p>";
  html += "</div>";

  html += "<div class='info'>Auto-refresco cada 5 segundos</div>";
  html += "</div></body></html>";
  return html;
}

// Generar respuesta JSON para API
String generarJSON() {
  String json = "{";
  json += "\"temperatura\":" + String(temperatura, 1) + ",";
  json += "\"humedad\":" + String(humedad, 1) + ",";
  json += "\"alerta\":" + String(temperatura > TEMP_ALERTA ? "true" : "false") + ",";
  json += "\"lecturas\":" + String(totalLecturas) + ",";
  json += "\"uptime\":" + String(millis() / 1000);
  json += "}";
  return json;
}

// --- Manejadores de rutas ---
void handleRaiz() {
  servidor.send(200, "text/html", generarPaginaPrincipal());
}

void handleAPI() {
  servidor.send(200, "application/json", generarJSON());
}

// =====================
//  SETUP Y LOOP
// =====================

void setup() {
  Serial.begin(115200);
  delay(500);

  // Inicializar hardware
  pinMode(PIN_LED, OUTPUT);
  dht.begin();

  Serial.println("=================================");
  Serial.println(" Estacion Meteorologica ESP32");
  Serial.println("=================================");

  // Conectar WiFi
  Serial.print("Conectando a WiFi");
  WiFi.begin(SSID, PASSWORD);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nWiFi conectado!");
  Serial.print("IP: http://");
  Serial.println(WiFi.localIP());

  // Configurar servidor web
  servidor.on("/", handleRaiz);        // Página principal
  servidor.on("/api", handleAPI);       // API JSON
  servidor.begin();
  Serial.println("Servidor web iniciado");
  Serial.println("---------------------------------");

  delay(2000);  // Esperar estabilización DHT22
}

void loop() {
  leerSensor();              // Leer DHT22 cada 2 s (sin bloquear)
  servidor.handleClient();   // Atender peticiones web
}
```

### Línea por línea (lo nuevo)

- **Estructura del programa**: separamos en funciones claras: `leerSensor()`, `generarPaginaPrincipal()`, `generarJSON()`, y los manejadores. Esto hace que `loop()` sea limpio y legible.
- **`millis()` para el sensor**: leemos cada 2 s sin `delay()`, así el servidor sigue respondiendo mientras tanto.
- **`<meta http-equiv='refresh' content='5'>`**: la página web se recarga sola cada 5 segundos para mostrar datos actualizados.
- **Endpoint `/api`**: devuelve datos en JSON, útil para conectar con apps o herramientas externas.
- **CSS inline**: el estilo va dentro del HTML para no necesitar archivos externos. No es lo más limpio, pero funciona perfecto para un microcontrolador.

---

## Errores típicos

### 1. Bloquear el loop con delay()
**Error**: poner `delay(2000)` en loop para esperar entre lecturas.
**Síntoma**: la página web tarda mucho en cargar (hasta 2 s por petición).
**Solución**: usa `millis()` para temporizar. El `loop()` debe girar rápido para que `handleClient()` responda a tiempo.

### 2. Concatenar mucho HTML con String
**Error**: construir páginas HTML enormes con muchas concatenaciones de String.
**Síntoma**: el ESP32 se reinicia por falta de memoria (stack overflow).
**Solución**: para páginas más grandes, usa `servidor.sendContent()` para enviar en trozos, o usa F() macro. Para este proyecto, el tamaño es manejable.

### 3. No inicializar el sensor antes de leer
**Error**: olvidar `dht.begin()` o no esperar los 2 s iniciales.
**Síntoma**: las primeras lecturas son siempre NaN.
**Solución**: llama a `dht.begin()` en setup y añade `delay(2000)` al final de setup antes de entrar en loop.

---

## Retos

### Fácil

**Reto 1 — Fahrenheit en la web**: Añade la temperatura en Fahrenheit a la página web, debajo de la Celsius.
- *Resultado esperado*: "25.0 °C / 77.0 °F" en la tarjeta de temperatura.
<details><summary>Pista</summary>

calcula `tempF = temperatura * 9.0 / 5.0 + 32.0` y añádelo al HTML.

</details>

**Reto 2 — Umbral configurable**: Añade una ruta `/umbral?valor=35` que permita cambiar el umbral de alerta desde el navegador.
- *Resultado esperado*: al visitar esa URL, el umbral cambia y se refleja en las alertas.
<details><summary>Pista</summary>

usa `servidor.arg("valor")` para obtener el parámetro y `.toFloat()` para convertirlo.

</details>

### Medio

**Reto 3 — Historial de lecturas**: Guarda las últimas 10 lecturas en un array. Muestra una tabla en la página web con el historial.
- *Resultado esperado*: una tabla con 10 filas mostrando temperatura y humedad recientes.
<details><summary>Pista</summary>

usa un array circular: `float histTemp[10]` con un índice que vuelve a 0 al llegar a 10 (operador `%`).

</details>

**Reto 4 — Sensación térmica**: Calcula y muestra el índice de calor (heat index) usando `dht.computeHeatIndex()`. Añádelo como una tercera tarjeta en la web.
- *Resultado esperado*: tres tarjetas: Temperatura, Humedad, Sensación térmica.
<details><summary>Pista</summary>

`float heatIndex = dht.computeHeatIndex(temperatura, humedad, false);` — el `false` indica Celsius.

</details>

**Reto 5 — Página de estadísticas**: Crea una ruta `/stats` que muestre: temperatura mín/máx, humedad mín/máx, número de lecturas y tiempo activo.
- *Resultado esperado*: una segunda página con estadísticas acumuladas.
<details><summary>Pista</summary>

mantén variables `tempMin`, `tempMax`, `humMin`, `humMax` y actualízalas en cada lectura.

</details>

### Difícil

**Reto 6 — Gráfico ASCII por API**: Crea un endpoint `/api/grafico` que devuelva un gráfico de texto con las últimas 20 lecturas de temperatura. Cada línea es una barra: `25.3 |████████████`.
- *Resultado esperado*: un gráfico visual en texto plano.
<details><summary>Pista</summary>

guarda un array de las últimas 20 lecturas. Mapea cada temperatura a un número de caracteres `█`. Usa `servidor.send(200, "text/plain", texto)`.

</details>

**Reto 7 — Modo automático con LED RGB**: Añade 2 LEDs más (verde en GPIO 22, azul en GPIO 21). El sistema cambia de color según la temperatura: azul (< 20 °C), verde (20–30 °C), rojo (> 30 °C). La web muestra el estado del color actual.
- *Resultado esperado*: los LEDs cambian según la temperatura y la web lo refleja.
<details><summary>Pista</summary>

apaga los 3 LEDs y enciende solo el del rango actual. Pasa el color como variable a `generarPaginaPrincipal()`.

</details>

**Reto 8 — OTA (Over-The-Air) + Deep Sleep**: Cuando no hay clientes web conectados durante 60 segundos, entra en deep sleep 30 s. Al despertar, reconecta WiFi y sigue sirviendo.
- *Resultado esperado*: el sistema ahorra energía cuando nadie lo usa.
<details><summary>Pista</summary>

usa una variable `ultimaPeticion = millis()` que se actualiza en cada `handleClient()`. Usa `RTC_DATA_ATTR` para mantener datos entre despertares.

</details>

---

## Mini test

**1.** ¿Por qué usamos `millis()` en vez de `delay()` para leer el sensor?

a) Porque `delay()` no funciona con WiFi  
b) Para que el servidor web siga respondiendo mientras esperamos entre lecturas  
c) Porque `millis()` es más preciso  
d) Porque el DHT22 lo requiere  

**2.** ¿Qué hace `<meta http-equiv='refresh' content='5'>` en el HTML?

a) Cierra la página después de 5 segundos  
b) Refresca la página automáticamente cada 5 segundos  
c) Establece el tamaño de fuente a 5  
d) Conecta el WiFi cada 5 segundos  

**3.** ¿Qué ruta del servidor devuelve datos en formato JSON?

a) `/`  
b) `/html`  
c) `/api`  
d) `/json`  

**4.** ¿Cuántas lecturas por segundo puede hacer el DHT22 como máximo?

a) 100  
b) 10  
c) 1 cada 2 segundos (0.5 lecturas/s)  
d) 1000  

**5.** ¿Qué ocurre si no llamas a `servidor.handleClient()` en loop()?

a) El servidor funciona igual  
b) Nadie puede acceder a la página web  
c) Se desconecta el WiFi  
d) El sensor deja de leer  

<details><summary>Respuestas</summary>

1. **b**  —  2. **b**  —  3. **c**  —  4. **c**  —  5. **b**

</details>

---

## Siguiente paso

**¡Felicidades! Has completado el curso.** Ahora sabes:
- Programar en C++ para ESP32
- Controlar LEDs, leer botones, sensores analógicos y digitales
- Usar PWM, interrupciones, comunicación serie
- Conectar por WiFi y crear servidores web
- Organizar código con funciones, structs y clases

**¿Y ahora qué?**
- Monta el proyecto en hardware real con tu ESP32 DevKit.
- Añade más sensores (luz, presión, movimiento).
- Crea una app móvil que se comunique con la API JSON.
- Envía datos a la nube (ThingSpeak, Firebase, MQTT).
- Explora FreeRTOS (el ESP32 tiene dual core y soporta tareas concurrentes).

¡El límite es tu imaginación!
