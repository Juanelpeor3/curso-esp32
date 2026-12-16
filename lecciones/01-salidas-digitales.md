# Lección 01: Salidas digitales (LED y parpadeo)

## Objetivo
Aprender a encender y apagar un LED con el ESP32, entender la estructura básica de un programa en Arduino IDE (`setup` y `loop`) y conocer las funciones `pinMode()`, `digitalWrite()` y `delay()`.

---

## Antes de empezar

**Requisitos**: Ninguno. Esta es la primera lección.

**Repaso exprés**: No necesitas saber nada previo. Solo ten abierto Wokwi (wokwi.com) o Arduino IDE. Si nunca has programado, no te preocupes: vamos paso a paso.

---

## Concepto

Imagina un interruptor de luz. Solo tiene dos estados: encendido o apagado. Eso es una **salida digital**: un pin del ESP32 que puede estar en **HIGH** (encendido, 3,3 V) o **LOW** (apagado, 0 V). No hay punto intermedio.

Un programa de Arduino tiene dos partes obligatorias:
- **`setup()`**: se ejecuta **una sola vez** al encender la placa. Aquí configuras los pines.
- **`loop()`**: se ejecuta **en bucle infinito** después de setup. Aquí va la lógica que se repite.

Para controlar un pin:
1. **`pinMode(pin, OUTPUT)`** — le dices al ESP32 que ese pin será una salida.
2. **`digitalWrite(pin, HIGH)`** — enciende el pin (3,3 V).
3. **`digitalWrite(pin, LOW)`** — apaga el pin (0 V).
4. **`delay(milisegundos)`** — pausa el programa. `delay(1000)` = 1 segundo.

> **ESP32 vs Arduino Uno**: el ESP32 trabaja a **3,3 V** (no a 5 V). Los LEDs funcionan igual, pero si conectas componentes de 5 V directamente, puedes dañar el ESP32.

---

## Montaje en Wokwi

**Componentes**:
- 1 × ESP32 DevKit V4
- 1 × LED rojo
- 1 × Resistencia 220 Ω (protege el LED de exceso de corriente)

**Pines**: GPIO 23 (salida para el LED). Es un pin seguro y de uso general.

**Circuito**: ESP32 GPIO 23 → Resistencia 220 Ω → LED (ánodo +) → LED (cátodo −) → GND.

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
// Lección 01: Parpadeo de un LED externo en GPIO 23
// Este es tu primer programa. ¡Bienvenido!

const int PIN_LED = 23;  // Número del pin donde conectamos el LED

// setup() se ejecuta UNA SOLA VEZ al encender la placa
void setup() {
  pinMode(PIN_LED, OUTPUT);  // Configurar GPIO 23 como salida
}

// loop() se ejecuta EN BUCLE INFINITO después de setup()
void loop() {
  digitalWrite(PIN_LED, HIGH);  // Encender el LED (3,3 V en el pin)
  delay(1000);                  // Esperar 1000 ms (1 segundo)
  digitalWrite(PIN_LED, LOW);   // Apagar el LED (0 V en el pin)
  delay(1000);                  // Esperar otro segundo
}
```

### Línea por línea

- **`const int PIN_LED = 23;`**: creamos un nombre (`PIN_LED`) para el número 23. `const` significa que no va a cambiar. Así no tienes que recordar números sueltos.
- **`void setup() { ... }`**: función obligatoria. `void` significa que no devuelve nada. Las llaves `{ }` encierran el código que contiene.
- **`pinMode(PIN_LED, OUTPUT)`**: le decimos al ESP32: "el pin 23 va a ser una salida". Sin esto, el pin no sabría qué hacer.
- **`void loop() { ... }`**: función obligatoria. Todo lo que pongas aquí se repite para siempre.
- **`digitalWrite(PIN_LED, HIGH)`**: pone 3,3 V en el pin 23 → el LED se enciende.
- **`delay(1000)`**: pausa de 1000 milisegundos = 1 segundo. Durante esta pausa, el ESP32 no hace nada más.
- **`digitalWrite(PIN_LED, LOW)`**: pone 0 V en el pin 23 → el LED se apaga.

> **LED integrado**: muchas placas ESP32 tienen un LED en GPIO 2. Puedes probarlo cambiando `PIN_LED` a 2 (sin necesitar componentes externos).

---

## Errores típicos

### 1. Olvidar `pinMode()`
**Error**: usar `digitalWrite()` sin haber configurado el pin con `pinMode()`.
**Síntoma**: el LED no enciende o tiene un brillo muy tenue.
**Solución**: siempre pon `pinMode(pin, OUTPUT);` en `setup()` antes de usar `digitalWrite()`.

### 2. Conectar el LED sin resistencia
**Error**: conectar el LED directamente entre el pin y GND, sin resistencia.
**Síntoma**: el LED brilla mucho al principio pero puede quemarse. En Wokwi no se quema, pero en la placa real sí.
**Solución**: siempre usa una resistencia de 220 Ω–330 Ω en serie con el LED.

### 3. Confundir el ánodo y el cátodo del LED
**Error**: conectar el LED al revés (cátodo al pin, ánodo a GND).
**Síntoma**: el LED nunca enciende.
**Solución**: el ánodo (+) es la pata más larga. En Wokwi, el pin "A" es el ánodo y "C" el cátodo. La corriente va de A a C.

---

## Retos

### Fácil

**Reto 1 — Parpadeo rápido**: Modifica el código para que el LED parpadee 4 veces por segundo (encendido 125 ms, apagado 125 ms).
- *Resultado esperado*: el LED parpadea muy rápido.
<details><summary>Pista</summary>

cambia los dos `delay(1000)` por `delay(125)`.

</details>

**Reto 2 — LED siempre encendido**: Haz que el LED esté siempre encendido, sin parpadear.
- *Resultado esperado*: el LED se queda fijo.
<details><summary>Pista</summary>

solo necesitas `digitalWrite(PIN_LED, HIGH)` una vez. ¿En qué función lo pondrías para que se ejecute solo una vez?

</details>

**Reto 3 — LED integrado**: Cambia el código para usar el LED integrado de la placa (GPIO 2) en vez del externo.
- *Resultado esperado*: el LED azul de la placa parpadea (en Wokwi se ve junto al chip).
<details><summary>Pista</summary>

cambia `const int PIN_LED = 23;` a `const int PIN_LED = 2;`. No necesitas circuito externo.

</details>

### Medio

**Reto 4 — Patrón SOS**: Haz que el LED transmita "SOS" en Morse: tres parpadeos cortos (200 ms), tres largos (600 ms), tres cortos (200 ms). Pausa de 2 segundos y repite.
- *Resultado esperado*: reconoces el patrón ···−−−··· (punto-punto-punto raya-raya-raya punto-punto-punto).
<details><summary>Pista</summary>

necesitas 9 pares de `digitalWrite/delay`. Corto = 200 ms encendido + 200 ms apagado. Largo = 600 ms encendido + 200 ms apagado.

</details>

**Reto 5 — Dos LEDs alternos**: Añade un segundo LED verde en GPIO 22 (con su resistencia). Haz que cuando uno esté encendido, el otro esté apagado, alternándose cada segundo.
- *Resultado esperado*: los LEDs se turnan: rojo ON / verde OFF, luego rojo OFF / verde ON.
<details><summary>Pista</summary>

necesitas un segundo `pinMode` en setup. En loop, cuando un LED está en HIGH, el otro está en LOW.

</details>
<details><summary>Pista 2</summary>

Si no funciona añade `#include <Arduino.h>` al principio del archivo

</details>

### Difícil

**Reto 6 — Efecto respiración falsa**: Simula un efecto de "respiración" usando solo digital (sin PWM): enciende el LED 10 ms y apaga 90 ms (brillo bajo), luego 50 ms/50 ms (medio), luego 90 ms/10 ms (alto), y vuelve a bajar. Repite en bucle.
- *Resultado esperado*: el LED parece cambiar de brillo suavemente (es una ilusión óptica).
<details><summary>Pista</summary>

usa un bucle `for` (lo verás en la lección 04, pero puedes adelantarte): `for (int i = 0; i < 10; i++) { digitalWrite(PIN_LED, HIGH); delay(i); digitalWrite(PIN_LED, LOW); delay(10 - i); }`.

</details>

**Reto 7 — Tres LEDs en secuencia**: Añade un tercer LED azul en GPIO 21. Haz una secuencia: rojo → verde → azul → apagados, cada uno encendido 500 ms.
- *Resultado esperado*: los LEDs se encienden uno tras otro, como un semáforo.
<details><summary>Pista</summary>

en loop, enciende uno, espera, apágalo, enciende el siguiente, espera, apágalo, etc.

</details>
<details><summary>Pista 2</summary>

Si no funciona añade `#include <Arduino.h>` al principio del archivo

</details>
---

## Mini test

**1.** ¿Cuántas veces se ejecuta `setup()`?

a) Infinitas  
b) Ninguna  
c) Una sola vez al encender la placa  
d) Dos veces  

**2.** ¿A cuánto voltaje pone el ESP32 un pin en HIGH?

a) 5 V  
b) 0 V  
c) 3,3 V  
d) 12 V  

**3.** ¿Qué hace `delay(500)`?

a) Enciende un LED durante 500 segundos  
b) Pausa el programa durante 500 milisegundos (medio segundo)  
c) Configura el pin 500  
d) Envía un dato al monitor serie  

**4.** ¿Para qué sirve la resistencia en serie con el LED?

a) Para que brille más  
b) Para limitar la corriente y no quemar el LED  
c) Para cambiar el color  
d) No sirve para nada  

**5.** ¿Qué ocurre si no pones `pinMode(23, OUTPUT)` antes de usar `digitalWrite(23, HIGH)`?

a) Funciona perfectamente  
b) El pin queda en un estado indefinido; el LED puede no encender o tener brillo tenue  
c) El ESP32 se apaga  
d) Solo afecta al monitor serie  

<details><summary>Respuestas</summary>

1. **c**  —  2. **c**  —  3. **b**  —  4. **b**  —  5. **b**

</details>

---

## Siguiente paso

Continúa con la **Lección 02: Variables, tipos de datos y constantes**. Aprenderás a usar variables para guardar información (como el pin del LED o el tiempo de espera) y a cambiar el comportamiento del programa fácilmente.
