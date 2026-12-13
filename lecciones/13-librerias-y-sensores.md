# Lección 13: Librerías y sensores

## Objetivo
Aprender a instalar y usar librerías externas para conectar sensores reales al ESP32: sensor de temperatura/humedad DHT22, ultrasonidos HC-SR04 y pantalla LCD I2C.

---

## Antes de empezar

**Requisitos**: Lecciones 01–09.

**Repaso exprés**:
- `setup()` y `loop()` son el esqueleto de todo programa Arduino.
- `digitalRead()` y `analogRead()` leen datos del mundo exterior.
- Las funciones organizan código: `void miFuncion(parametros) { ... }`.
- `Serial.begin(115200)` y `Serial.println()` muestran datos en el monitor serie.
- El ESP32 opera a 3,3 V. Los pines GPIO 6–11 no se usan. Los GPIO 34–39 son solo de entrada.
- PWM en ESP32 usa `ledcSetup()`, `ledcAttachPin()`, `ledcWrite()`.

---

## Concepto

Imagina que necesitas medir la temperatura. Podrías diseñar toda la electrónica y escribir el protocolo de comunicación desde cero... o puedes usar un **sensor** (el hardware) con una **librería** (el software que alguien ya escribió para ese sensor).

Una **librería** es un paquete de código reutilizable. Se incluye con `#include` al inicio del programa. Alguien ya resolvió la parte difícil (el protocolo de comunicación, el cálculo, etc.) y tú solo llamas a funciones simples como `dht.readTemperature()`.

Analogía: una librería es como una app de tu móvil. No necesitas saber cómo funciona el GPS internamente; solo abres la app de mapas y te dice dónde estás.

**Cómo se usa**:
1. Incluir la librería: `#include <NombreLibreria.h>`
2. Crear un objeto: `NombreLibreria miObjeto(parametros);`
3. Inicializarlo en `setup()`: `miObjeto.begin();`
4. Usarlo en `loop()`: `miObjeto.leer();`

En Wokwi, las librerías más comunes ya están disponibles. En Arduino IDE, se instalan desde **Herramientas → Administrar librerías**.

---

## Montaje en Wokwi

Vamos a usar **dos circuitos** en esta lección. Empieza con el primero (DHT22).

### Circuito A: DHT22 (temperatura y humedad)

**Componentes**:
- 1 × ESP32 DevKit V4
- 1 × DHT22
- 1 × LED (indicador de temperatura alta)
- 1 × Resistencia 220 Ω

**Pines**: GPIO 15 (DHT22 data), GPIO 23 (LED).

```json
{
  "version": 1,
  "author": "Curso ESP32",
  "editor": "wokwi",
  "parts": [
    {"type": "board-esp32-devkit-c-v4", "id": "esp", "top": 0, "left": 0, "attrs": {}},
    {"type": "wokwi-dht22", "id": "dht1", "top": 180, "left": 100, "attrs": {}},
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

### Circuito B: HC-SR04 (ultrasonidos — distancia)

**Pines**: GPIO 5 (TRIG), GPIO 18 (ECHO).

```json
{
  "version": 1,
  "author": "Curso ESP32",
  "editor": "wokwi",
  "parts": [
    {"type": "board-esp32-devkit-c-v4", "id": "esp", "top": 0, "left": 0, "attrs": {}},
    {"type": "wokwi-hc-sr04", "id": "sr04", "top": 180, "left": 150, "attrs": {}}
  ],
  "connections": [
    ["sr04:VCC", "esp:5V", "red", []],
    ["sr04:TRIG", "esp:5", "blue", []],
    ["sr04:ECHO", "esp:18", "green", []],
    ["sr04:GND", "esp:GND.1", "black", []]
  ]
}
```

> **Nota hardware real**: el HC-SR04 funciona a 5 V. El pin ECHO devuelve 5 V, pero los pines del ESP32 son de 3,3 V. En la placa real necesitas un **divisor de tensión** (dos resistencias) en el pin ECHO. En Wokwi no hace falta.

---

## Código de ejemplo

### Ejemplo A: DHT22

```cpp
// Lección 13A: Leer temperatura y humedad con DHT22
// Librería necesaria: DHT sensor library (en Wokwi ya disponible)

#include <DHT.h>  // Incluir la librería DHT

const int PIN_DHT = 15;    // Pin de datos del DHT22
const int PIN_LED = 23;    // LED de alerta
const float TEMP_ALERTA = 30.0;  // Temperatura de alerta (°C)

// Crear el objeto DHT: pin y tipo de sensor
DHT dht(PIN_DHT, DHT22);

void setup() {
  Serial.begin(115200);
  pinMode(PIN_LED, OUTPUT);

  dht.begin();  // Inicializar el sensor

  Serial.println("=== Sensor DHT22 ===");
  delay(2000);  // El DHT22 necesita 2 s para estabilizarse
}

void loop() {
  // Leer temperatura y humedad
  float temperatura = dht.readTemperature();  // En grados Celsius
  float humedad = dht.readHumidity();         // En porcentaje

  // Verificar si la lectura fue exitosa
  if (isnan(temperatura) || isnan(humedad)) {
    Serial.println("Error al leer el sensor DHT22!");
    delay(2000);
    return;  // Salir de loop() y volver a intentar
  }

  // Mostrar valores
  Serial.print("Temperatura: ");
  Serial.print(temperatura, 1);
  Serial.print(" C  |  Humedad: ");
  Serial.print(humedad, 1);
  Serial.println(" %");

  // Alerta de temperatura alta
  if (temperatura > TEMP_ALERTA) {
    digitalWrite(PIN_LED, HIGH);
    Serial.println(">> ALERTA: Temperatura alta!");
  } else {
    digitalWrite(PIN_LED, LOW);
  }

  delay(2000);  // DHT22 necesita mínimo 2 s entre lecturas
}
```

### Ejemplo B: HC-SR04 (ultrasonidos)

```cpp
// Lección 13B: Medir distancia con HC-SR04
// No necesita librería externa: se usa pulseIn()

const int PIN_TRIG = 5;
const int PIN_ECHO = 18;

void setup() {
  Serial.begin(115200);
  pinMode(PIN_TRIG, OUTPUT);
  pinMode(PIN_ECHO, INPUT);

  Serial.println("=== Sensor Ultrasonidos HC-SR04 ===");
}

void loop() {
  // 1. Enviar pulso ultrasónico
  digitalWrite(PIN_TRIG, LOW);
  delayMicroseconds(2);           // Asegurar estado bajo
  digitalWrite(PIN_TRIG, HIGH);
  delayMicroseconds(10);          // Pulso de 10 microsegundos
  digitalWrite(PIN_TRIG, LOW);

  // 2. Medir el tiempo que tarda el eco en volver
  long duracion = pulseIn(PIN_ECHO, HIGH);  // Microsegundos

  // 3. Calcular distancia
  // Velocidad del sonido = 343 m/s = 0.0343 cm/µs
  // Ida y vuelta → dividir entre 2
  float distancia = duracion * 0.0343 / 2.0;

  Serial.print("Distancia: ");
  Serial.print(distancia, 1);
  Serial.println(" cm");

  delay(200);
}
```

### Línea por línea

**DHT22**:
- **`#include <DHT.h>`**: incluye la librería. Las librerías se ponen entre `< >` o `" "`.
- **`DHT dht(PIN_DHT, DHT22)`**: crea un "objeto" llamado `dht` de tipo `DHT`. Le pasas el pin y el modelo de sensor. Es como configurar una herramienta antes de usarla.
- **`dht.begin()`**: inicializa el sensor. Siempre en `setup()`.
- **`dht.readTemperature()`** y **`dht.readHumidity()`**: funciones de la librería que leen los datos.
- **`isnan()`**: comprueba si un valor es "Not a Number" (lectura fallida). Es una función estándar de C++.
- **`return`** dentro de `loop()`: sale de la función y vuelve a empezar el ciclo.

**HC-SR04**:
- **`delayMicroseconds(10)`**: pausa de 10 millonésimas de segundo. Mucho más preciso que `delay()`.
- **`pulseIn(PIN_ECHO, HIGH)`**: mide cuántos microsegundos el pin permanece en HIGH. Es la forma estándar de leer el eco del sensor.
- **Cálculo**: el sonido va a 343 m/s. Recorre ida y vuelta, así que dividimos entre 2.

---

## Errores típicos

### 1. No esperar entre lecturas del DHT22
**Error**: leer el DHT22 cada 100 ms.
**Síntoma**: devuelve `nan` (Not a Number) o valores incorrectos.
**Solución**: el DHT22 necesita mínimo 2 segundos entre lecturas. Usa `delay(2000)` o controla con `millis()`.

### 2. Olvidar `#include`
**Error**: usar `DHT dht(...)` sin poner `#include <DHT.h>` arriba.
**Síntoma**: error de compilación `'DHT' was not declared in this scope`.
**Solución**: siempre incluye la librería antes de usarla. En Wokwi, está disponible automáticamente. En Arduino IDE, instálala desde el Gestor de librerías.

### 3. Conectar HC-SR04 a 3,3 V
**Error**: alimentar el HC-SR04 con el pin 3V3 del ESP32.
**Síntoma**: no funciona o da lecturas erróneas. El HC-SR04 necesita 5 V.
**Solución**: conecta VCC del HC-SR04 al pin 5V (VIN) del ESP32. Y en hardware real, pon un divisor de tensión en ECHO.

---

## Retos

### Fácil

**Reto 1 — Fahrenheit**: Modifica el ejemplo del DHT22 para mostrar la temperatura también en Fahrenheit.
- *Resultado esperado*: "Temperatura: 25.0 C / 77.0 F".
<details><summary>Pista</summary>

la fórmula es `F = C * 9.0 / 5.0 + 32.0`. O usa `dht.readTemperature(true)` que devuelve directamente en Fahrenheit.

</details>

**Reto 2 — Distancia en metros**: Modifica el HC-SR04 para mostrar la distancia en metros con 2 decimales además de centímetros.
- *Resultado esperado*: "Distancia: 45.3 cm (0.45 m)".
<details><summary>Pista</summary>

divide los centímetros entre 100.0.

</details>

### Medio

**Reto 3 — Alarma de proximidad**: Usa el HC-SR04 y un LED. Si la distancia es menor a 20 cm, el LED parpadea rápido. Si es menor a 10 cm, se queda fijo. Si es mayor a 20 cm, apagado.
- *Resultado esperado*: el LED reacciona a la cercanía de tu mano (en Wokwi, mueve el slider del sensor).
<details><summary>Pista</summary>

usa `if/else if/else` con los rangos de distancia.

</details>

**Reto 4 — Sensación térmica**: Con el DHT22, calcula el índice de calor usando `dht.computeHeatIndex(temp, hum, false)`. Muestra temperatura, humedad y sensación térmica.
- *Resultado esperado*: tres valores en cada lectura.
<details><summary>Pista</summary>

`computeHeatIndex` recibe temperatura en Celsius si el tercer parámetro es `false`.

</details>

**Reto 5 — Registro de máximos**: Registra la temperatura máxima y mínima desde que arrancó el programa. Muéstralas junto con la lectura actual.
- *Resultado esperado*: "Actual: 25.3 C | Min: 24.1 C | Max: 27.8 C".
<details><summary>Pista</summary>

inicializa `tempMin = 100.0` y `tempMax = -40.0`. Actualiza en cada lectura válida.

</details>

### Difícil

**Reto 6 — Sensor combinado con LCD**: Muestra la temperatura y humedad del DHT22 en una pantalla LCD I2C (16×2). Línea 1: temperatura. Línea 2: humedad.
- *Resultado esperado*: la pantalla muestra los datos actualizados cada 2 segundos.
<details><summary>Pista</summary>

usa `#include <LiquidCrystal_I2C.h>`, crea `LiquidCrystal_I2C lcd(0x27, 16, 2)`. El ESP32 usa SDA=GPIO 21, SCL=GPIO 22 por defecto. En Wokwi, usa el LCD con `attrs: {"pins": "i2c"}`.

</details>

**Reto 7 — Radar de distancia**: Lee el HC-SR04 continuamente y dibuja una "barra" en el monitor serie que representa la distancia (0–100 cm). Usa caracteres `=` para la barra.
- *Resultado esperado*: una barra visual que crece y decrece al mover un objeto.
<details><summary>Pista</summary>

mapea la distancia a un número de caracteres (ej. 50 cm = 25 caracteres si cada uno representa 2 cm). Usa un bucle `for` para imprimir.

</details>

---

## Mini test

**1.** ¿Qué hace `#include <DHT.h>`?

a) Descarga la librería de Internet  
b) Incluye el código de la librería DHT para poder usarla  
c) Crea un sensor DHT  
d) Configura el pin del sensor  

**2.** ¿Cuánto tiempo mínimo hay que esperar entre lecturas del DHT22?

a) 100 ms  
b) 500 ms  
c) 2 segundos  
d) 10 segundos  

**3.** ¿Qué mide `pulseIn(pin, HIGH)`?

a) El voltaje del pin  
b) La temperatura  
c) El tiempo (en microsegundos) que el pin permanece en HIGH  
d) La distancia en centímetros  

**4.** ¿A qué voltaje funciona el HC-SR04?

a) 3,3 V  
b) 1,8 V  
c) 5 V  
d) 12 V  

**5.** ¿Qué devuelve `isnan(valor)`?

a) El valor absoluto  
b) `true` si el valor no es un número válido  
c) `false` siempre  
d) El valor redondeado  

<details><summary>Respuestas</summary>

1. **b**  —  2. **c**  —  3. **c**  —  4. **c**  —  5. **b**

</details>

---

## Siguiente paso

Continúa con la **Lección 14: Estructuras y clases básicas**. Cuando tengas varios sensores y LEDs, organizar todo con clases hará tu código mucho más limpio.
