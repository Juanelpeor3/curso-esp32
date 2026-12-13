# Lección 07: Monitor serie y depuración

## Objetivo
Dominar la comunicación serie (`Serial`) para enviar mensajes al PC, leer datos del usuario y depurar tus programas como un profesional.

---

## Antes de empezar

**Requisitos**: Lecciones 01–02 (mínimo). Recomendadas 03–05.

**Repaso exprés**:
- `setup()` se ejecuta una vez; `loop()` se repite.
- Las variables guardan datos: `int numero = 10;`, `String texto = "Hola";`.
- `const` define valores que no cambian.
- El ESP32 usa **115200 baudios** como velocidad serie estándar (Arduino Uno usa 9600).

---

## Concepto

Imagina que tu ESP32 es un submarino. Está bajo el agua (ejecutando código) y no puedes ver qué hace. El **monitor serie** es un periscopio: te permite mirar dentro, ver valores de variables y enviar órdenes desde la superficie.

La comunicación serie envía datos bit a bit por un cable (el USB). Tu ESP32 y tu PC se ponen de acuerdo en una velocidad (baudios = bits por segundo). Si uno habla a 115200 y el otro escucha a 9600, verás caracteres basura.

Funciones principales:
- `Serial.begin(velocidad)` — inicia la comunicación.
- `Serial.print(dato)` — envía texto sin salto de línea.
- `Serial.println(dato)` — envía texto CON salto de línea.
- `Serial.available()` — ¿hay datos esperando ser leídos?
- `Serial.read()` — lee un byte recibido.
- `Serial.readStringUntil('\n')` — lee una línea completa.

---

## Montaje en Wokwi

**Componentes**:
- 1 × ESP32 DevKit V4
- 1 × LED rojo + resistencia 220 Ω (para controlar desde el monitor serie)

**Pines**: GPIO 23 (LED). El monitor serie usa los pines internos TX/RX (no necesitas conectar nada extra).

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

## Código de ejemplo

```cpp
// Lección 07: Monitor serie — enviar y recibir datos
// Escribe "on" o "off" en el monitor serie para controlar el LED

const int PIN_LED = 23;

void setup() {
  // Iniciar comunicación serie a 115200 baudios
  // En ESP32 SIEMPRE usa 115200 (no 9600 como en Arduino Uno)
  Serial.begin(115200);

  pinMode(PIN_LED, OUTPUT);

  // Esperar a que el monitor serie esté listo (útil en ESP32)
  delay(1000);

  // --- Enviar datos al PC ---
  Serial.println("=== Monitor Serie - Leccion 07 ===");
  Serial.println("Escribe 'on' para encender el LED");
  Serial.println("Escribe 'off' para apagar el LED");
  Serial.println();  // Línea en blanco

  // Mostrar información de depuración
  Serial.print("Pin del LED: ");   // print() NO salta de línea
  Serial.println(PIN_LED);          // println() SÍ salta de línea

  // Imprimir distintos tipos de datos
  int temperatura = 25;
  float voltaje = 3.3;
  Serial.print("Temperatura: ");
  Serial.print(temperatura);
  Serial.println(" C");

  Serial.print("Voltaje ESP32: ");
  Serial.print(voltaje, 1);  // El segundo parámetro indica decimales
  Serial.println(" V");
}

void loop() {
  // --- Recibir datos del PC ---
  // ¿Hay datos disponibles en el buffer serie?
  if (Serial.available() > 0) {
    // Leer toda la línea hasta el salto de línea
    String comando = Serial.readStringUntil('\n');
    comando.trim();  // Eliminar espacios y caracteres invisibles

    Serial.print("Recibido: '");
    Serial.print(comando);
    Serial.println("'");

    // Procesar el comando
    if (comando == "on") {
      digitalWrite(PIN_LED, HIGH);
      Serial.println(">> LED ENCENDIDO");
    } else if (comando == "off") {
      digitalWrite(PIN_LED, LOW);
      Serial.println(">> LED APAGADO");
    } else {
      Serial.println(">> Comando no reconocido. Usa 'on' o 'off'.");
    }
  }
}
```

### Línea por línea

- **`Serial.begin(115200)`**: abre la comunicación a 115200 baudios. En Wokwi y Arduino IDE, el monitor serie debe estar configurado a la misma velocidad. En ESP32, 115200 es el estándar.
- **`Serial.print()` vs `Serial.println()`**: `print` escribe en la misma línea; `println` añade un salto al final. Puedes encadenarlos para construir mensajes: `print("X: ")` + `println(valor)`.
- **`Serial.print(voltaje, 1)`**: el segundo argumento en `print` indica cuántos decimales mostrar para un `float`.
- **`Serial.available()`**: devuelve cuántos bytes hay esperando en el buffer de entrada. Si es > 0, hay datos por leer.
- **`Serial.readStringUntil('\n')`**: lee todos los caracteres hasta encontrar un salto de línea. Devuelve un `String`.
- **`.trim()`**: elimina espacios en blanco, `\r` y `\n` al inicio y final del String. Importante porque algunos terminales envían `\r\n`.

> **Diferencia ESP32 vs Arduino Uno**: el ESP32 imprime mensajes de arranque automáticos a 115200 baudios al reiniciarse. Si tu monitor está a 9600, verás basura al inicio. Siempre usa 115200.

---

## Errores típicos

### 1. Velocidad incorrecta en el monitor serie
**Error**: poner `Serial.begin(115200)` en el código pero dejar el monitor serie de Wokwi/Arduino IDE a 9600 baudios.
**Síntoma**: se ven caracteres basura (ÿÿÿ, símbolos raros) en lugar de texto legible.
**Solución**: comprueba que la velocidad del monitor serie coincida con `Serial.begin()`. En ESP32, usa siempre 115200.

### 2. Olvidar `Serial.begin()` en `setup()`
**Error**: usar `Serial.println()` sin haber llamado a `Serial.begin()`.
**Síntoma**: no aparece nada en el monitor serie.
**Solución**: siempre pon `Serial.begin(115200);` al inicio de `setup()`.

### 3. Comparar strings sin `.trim()`
**Error**: el usuario escribe "on" pero el terminal envía "on\r\n".
**Síntoma**: `comando == "on"` nunca es true porque el string incluye caracteres invisibles.
**Solución**: llama a `comando.trim()` antes de comparar.

---

## Retos

### Fácil

**Reto 1 — Eco**: Todo lo que escribas en el monitor serie se repite de vuelta con el prefijo "Eco: ".
- *Resultado esperado*: escribes "hola", aparece "Eco: hola".
<details><summary>Pista</summary>

lee con `Serial.readStringUntil('\n')`, concatena con `"Eco: " + comando` y envía con `println`.

</details>

**Reto 2 — Contador automático**: Sin leer nada del usuario, imprime un contador que sube cada segundo: "Conteo: 1", "Conteo: 2", etc.
- *Resultado esperado*: números incrementándose en el monitor serie.
<details><summary>Pista</summary>

usa una variable global `int contador = 0;`, incrementa en `loop()` y espera con `delay(1000)`.

</details>

### Medio

**Reto 3 — Calculadora básica**: El usuario escribe un número. El programa lo multiplica por 2 y lo muestra. Ejemplo: escribes "7", aparece "7 x 2 = 14".
- *Resultado esperado*: multiplica cualquier número entero que envíes.
<details><summary>Pista</summary>

convierte el String a entero con `.toInt()`.

</details>

**Reto 4 — Control de velocidad de parpadeo**: El usuario escribe un número (milisegundos). El LED parpadea a esa velocidad hasta que el usuario envíe otro número.
- *Resultado esperado*: escribes "200" y el LED parpadea rápido; escribes "2000" y parpadea lento.
<details><summary>Pista</summary>

guarda el valor en una variable global `int intervalo`. En el loop, usa ese intervalo para el delay. Revisa `Serial.available()` en cada ciclo.

</details>

**Reto 5 — Tabla de multiplicar**: El usuario escribe un número y el programa imprime su tabla de multiplicar del 1 al 10.
- *Resultado esperado*: escribes "5", aparece "5 x 1 = 5", "5 x 2 = 10", ..., "5 x 10 = 50".
<details><summary>Pista</summary>

convierte a entero y usa un bucle `for` del 1 al 10.

</details>

### Difícil

**Reto 6 — Monitor de depuración avanzado**: Crea un sistema de comandos: "status" muestra el estado del LED y el tiempo desde el arranque (millis), "toggle" cambia el LED, "help" muestra los comandos disponibles.
- *Resultado esperado*: un mini menú interactivo por el puerto serie.
<details><summary>Pista</summary>

usa una cadena de `if/else if` para cada comando. `millis()` te da el tiempo en ms desde el arranque.

</details>

**Reto 7 — Juego de adivinar**: El ESP32 elige un número aleatorio entre 1 y 100. El usuario envía intentos por el monitor serie. El programa responde "más alto", "más bajo" o "¡acertaste en N intentos!".
- *Resultado esperado*: un juego interactivo completo.
<details><summary>Pista</summary>

usa `random(1, 101)` para generar el número. Llama a `randomSeed(analogRead(34))` en setup para que sea distinto cada vez.

</details>

---

## Mini test

**1.** ¿A cuántos baudios debes configurar el monitor serie para ESP32?

a) 9600  
b) 115200  
c) 4800  
d) Da igual  

**2.** ¿Cuál es la diferencia entre `Serial.print()` y `Serial.println()`?

a) No hay diferencia  
b) `println` es más rápido  
c) `println` añade un salto de línea al final  
d) `print` solo envía números  

**3.** ¿Qué devuelve `Serial.available()`?

a) El último dato recibido  
b) `true` o `false`  
c) El número de bytes esperando en el buffer de entrada  
d) La velocidad en baudios  

**4.** Si ves caracteres basura en el monitor serie, ¿cuál es la causa más probable?

a) El cable USB está roto  
b) La velocidad (baudios) no coincide entre el código y el monitor  
c) El ESP32 no tiene WiFi  
d) Falta una resistencia  

**5.** ¿Para qué sirve `.trim()` en un String?

a) Para convertirlo a mayúsculas  
b) Para hacerlo más corto  
c) Para eliminar espacios y caracteres invisibles al inicio y final  
d) Para dividirlo en partes  

<details><summary>Respuestas</summary>

1. **b**  —  2. **c**  —  3. **c**  —  4. **b**  —  5. **c**

</details>

---

## Siguiente paso

Continúa con la **Lección 08: Entradas analógicas**. Ahora que dominas el monitor serie, podrás ver en tiempo real los valores que lee el ADC del ESP32 al girar un potenciómetro.