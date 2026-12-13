# Lección 12: Interrupciones

## Objetivo
Aprender a usar interrupciones de hardware para responder instantáneamente a eventos externos (como pulsar un botón) sin depender de que el programa esté comprobando constantemente.

---

## Antes de empezar

**Requisitos**: Lecciones 01–11.

**Repaso exprés**:
- `millis()` permite temporizar sin bloquear, pero dependes de que `loop()` se ejecute rápido.
- `digitalRead()` lee el estado de un pin, pero solo cuando el programa llega a esa línea.
- `INPUT_PULLUP` mantiene un pin en HIGH cuando no hay nada conectado; pulsado = LOW.
- `volatile` es una palabra clave de C++ que veremos en esta lección.

---

## Concepto

Imagina que estás cocinando (tu programa en loop). Puedes mirar la puerta cada 5 segundos para ver si alguien llamó (eso es `digitalRead` en loop), o puedes instalar un **timbre** que suena cuando alguien llama y te avisa inmediatamente, sin importar lo que estés haciendo.

Una **interrupción** es ese timbre. Cuando ocurre un evento en un pin (un botón se pulsa, una señal cambia), el ESP32 **detiene lo que está haciendo**, ejecuta una función especial (llamada **ISR** — Interrupt Service Routine) y luego **vuelve exactamente donde estaba**.

Ventajas:
- **Respuesta instantánea**: no depende de cuánto tarde loop().
- **No se pierde ningún evento**: aunque el programa esté haciendo otra cosa.

Restricciones de una ISR:
- Debe ser **muy corta** (microsegundos, no milisegundos).
- **No usar `delay()`** dentro de una ISR.
- **No usar `Serial.println()`** dentro de una ISR.
- Las variables compartidas con loop() deben ser **`volatile`**.

> **ESP32 vs Arduino Uno**: en Arduino Uno, solo los pines 2 y 3 soportan interrupciones. En ESP32, **TODOS los pines GPIO** pueden usarse como interrupción.

---

## Montaje en Wokwi

**Componentes**:
- 1 × ESP32 DevKit V4
- 1 × Pulsador (GPIO 14)
- 1 × LED rojo (GPIO 23) + resistencia 220 Ω

```json
{
  "version": 1,
  "author": "Curso ESP32",
  "editor": "wokwi",
  "parts": [
    {"type": "board-esp32-devkit-c-v4", "id": "esp", "top": 0, "left": 0, "attrs": {}},
    {"type": "wokwi-pushbutton", "id": "btn1", "top": 190, "left": 100, "attrs": {"color": "green"}},
    {"type": "wokwi-resistor", "id": "r1", "top": 190, "left": 300, "attrs": {"value": "220"}},
    {"type": "wokwi-led", "id": "led1", "top": 140, "left": 330, "attrs": {"color": "red"}}
  ],
  "connections": [
    ["esp:14", "btn1:1.l", "blue", []],
    ["btn1:2.l", "esp:GND.1", "black", []],
    ["esp:23", "r1:1", "orange", []],
    ["r1:2", "led1:A", "orange", []],
    ["led1:C", "esp:GND.2", "black", []]
  ]
}
```

---

## Código de ejemplo

```cpp
// Lección 12: Interrupciones — toggle de LED con respuesta instantánea
// Al pulsar el botón, el LED cambia de estado inmediatamente

const int PIN_BOTON = 14;
const int PIN_LED = 23;

// volatile: le dice al compilador que esta variable puede cambiar
// en cualquier momento (desde la ISR), así que no la optimice
volatile bool botonPulsado = false;

bool estadoLed = false;

// --- ISR (Interrupt Service Routine) ---
// IRAM_ATTR: en ESP32, la ISR debe estar en la RAM interna (IRAM)
// para ejecutarse rápidamente. Sin esto, puede fallar.
void IRAM_ATTR manejarInterrupcion() {
  botonPulsado = true;  // Solo activar una bandera, nada más
}

void setup() {
  Serial.begin(115200);
  pinMode(PIN_BOTON, INPUT_PULLUP);
  pinMode(PIN_LED, OUTPUT);

  // Configurar la interrupción
  // digitalPinToInterrupt() convierte el número de pin al número de interrupción
  // FALLING = se dispara cuando el pin pasa de HIGH a LOW (momento de pulsar)
  attachInterrupt(digitalPinToInterrupt(PIN_BOTON), manejarInterrupcion, FALLING);

  Serial.println("=== Leccion 12: Interrupciones ===");
  Serial.println("Pulsa el boton para cambiar el LED");
}

void loop() {
  // Comprobar la bandera en loop (no en la ISR)
  if (botonPulsado) {
    botonPulsado = false;         // Resetear la bandera
    delay(50);                     // Antirrebote simple

    estadoLed = !estadoLed;
    digitalWrite(PIN_LED, estadoLed);

    Serial.print("LED: ");
    Serial.println(estadoLed ? "ENCENDIDO" : "APAGADO");
  }

  // Simulamos una tarea larga: incluso con delay, el botón responde
  // porque la interrupción se dispara sin importar qué esté haciendo loop()
  delay(100);
}
```

### Línea por línea

- **`volatile bool botonPulsado`**: `volatile` indica que esta variable puede cambiar fuera del flujo normal (desde una ISR). Sin `volatile`, el compilador podría optimizar y no releer su valor real.
- **`void IRAM_ATTR manejarInterrupcion()`**: la función ISR. `IRAM_ATTR` es específico de ESP32: coloca la función en la RAM interna para acceso rápido. En Arduino Uno no hace falta.
- **`attachInterrupt(digitalPinToInterrupt(PIN_BOTON), manejarInterrupcion, FALLING)`**: conecta la interrupción. Tres parámetros:
  1. Número de interrupción (usa `digitalPinToInterrupt()` para convertir).
  2. Función a ejecutar (la ISR).
  3. Modo de disparo:
     - `FALLING` — de HIGH a LOW (ideal para botones con pullup).
     - `RISING` — de LOW a HIGH.
     - `CHANGE` — cualquier cambio.
     - `LOW` — mientras está en LOW.
     - `HIGH` — mientras está en HIGH (solo ESP32).
- **Patrón bandera**: la ISR solo activa `botonPulsado = true`. El trabajo real (toggle, Serial) se hace en `loop()`. Esto mantiene la ISR ultrarrápida.

---

## Errores típicos

### 1. Hacer demasiado dentro de la ISR
**Error**: poner `Serial.println()`, `delay()` o cálculos largos dentro de la ISR.
**Síntoma**: el ESP32 se reinicia (crash), se cuelga, o el Serial se corrompe.
**Solución**: la ISR solo debe activar una bandera (`volatile bool`). Todo lo demás va en `loop()`.

### 2. Olvidar `volatile`
**Error**: declarar `bool botonPulsado = false;` sin `volatile`.
**Síntoma**: a veces funciona, a veces no. El compilador puede "cachear" el valor en un registro y no ver los cambios de la ISR.
**Solución**: SIEMPRE usa `volatile` en variables compartidas entre ISR y loop().

### 3. Olvidar `IRAM_ATTR` en ESP32
**Error**: definir la ISR como `void manejarInterrupcion()` sin `IRAM_ATTR`.
**Síntoma**: funciona a veces pero causa crashes aleatorios, especialmente cuando se accede a la flash.
**Solución**: en ESP32, siempre pon `void IRAM_ATTR nombreISR()`.

---

## Retos

### Fácil

**Reto 1 — Contador de pulsaciones**: Cada interrupción incrementa un contador. Muéstralo por Serial.
- *Resultado esperado*: "Pulsaciones: 1", "Pulsaciones: 2", etc.
<details><summary>Pista</summary>

usa una variable `volatile int contador = 0;`. Incrementa en la ISR y muestra en loop cuando `botonPulsado` sea true.

</details>

**Reto 2 — Modo CHANGE**: Cambia el modo de interrupción a `CHANGE`. Registra si fue FALLING (pulsado) o RISING (soltado) leyendo el pin en loop.
- *Resultado esperado*: "Pulsado" al presionar, "Soltado" al soltar.
<details><summary>Pista</summary>

en loop, cuando la bandera se active, lee `digitalRead(PIN_BOTON)`: LOW = pulsado, HIGH = soltado.

</details>

### Medio

**Reto 3 — Medir tiempo entre pulsaciones**: Usa `millis()` en la ISR (sí, `millis()` SÍ se puede leer en ISR) para guardar el momento de la pulsación. En loop, calcula la diferencia con la pulsación anterior.
- *Resultado esperado*: "Tiempo entre pulsaciones: 1234 ms".
<details><summary>Pista</summary>

guarda `volatile unsigned long momentoPulsacion = 0;` en la ISR. En loop, calcula la diferencia con una variable anterior.

</details>

**Reto 4 — Dos botones, dos interrupciones**: Añade un segundo botón (GPIO 27). Cada uno tiene su propia ISR y controla un LED diferente.
- *Resultado esperado*: cada botón enciende/apaga su LED independientemente.
<details><summary>Pista</summary>

necesitas dos ISRs (con nombres distintos), dos flags volatile, y dos `attachInterrupt`.

</details>

**Reto 5 — Interrupción + millis**: Mientras un LED parpadea con millis (sin delay), el botón con interrupción controla un segundo LED. Demuestra que la interrupción funciona incluso durante la temporización.
- *Resultado esperado*: un LED parpadea automáticamente; el otro responde instantáneamente al botón.
<details><summary>Pista</summary>

combina el patrón millis de la lección 11 con la interrupción de esta lección.

</details>

### Difícil

**Reto 6 — Frecuencímetro**: Mide la frecuencia de pulsaciones del botón (pulsaciones por segundo). Cada segundo, muestra cuántas veces se pulsó.
- *Resultado esperado*: "Frecuencia: 3 pulsaciones/s".
<details><summary>Pista</summary>

la ISR incrementa un contador volatile. Un temporizador millis de 1 segundo lee el contador, lo muestra, y lo reinicia a 0.

</details>

**Reto 7 — Detach y re-attach**: Después de 5 pulsaciones, desactiva la interrupción con `detachInterrupt()`. Muestra "Interrupción desactivada" por Serial. Tras 3 segundos, vuelve a activarla con `attachInterrupt()`.
- *Resultado esperado*: el botón deja de funcionar 3 segundos y luego vuelve.
<details><summary>Pista</summary>

`detachInterrupt(digitalPinToInterrupt(PIN_BOTON))` desactiva. Vuelve a llamar `attachInterrupt(...)` para reactivar.

</details>

---

## Mini test

**1.** ¿Qué es una ISR?

a) Un tipo de LED  
b) Una función que se ejecuta automáticamente cuando ocurre un evento en un pin  
c) Un protocolo de comunicación  
d) Un tipo de variable  

**2.** ¿Qué hace `volatile` en una variable?

a) La hace más rápida  
b) La borra después de usarla  
c) Indica al compilador que puede cambiar en cualquier momento (desde una ISR)  
d) La convierte a float  

**3.** ¿Cuántos pines del ESP32 soportan interrupciones?

a) Solo 2 (como Arduino Uno)  
b) Solo los pines analógicos  
c) Todos los pines GPIO  
d) Ninguno  

**4.** ¿Qué NO debes hacer dentro de una ISR?

a) Cambiar una variable volatile  
b) Usar delay() o Serial.println()  
c) Poner la variable en true  
d) Usar IRAM_ATTR  

**5.** ¿Qué significa el modo FALLING en attachInterrupt?

a) El pin está cayendo de voltaje  
b) La interrupción se dispara cuando el pin pasa de HIGH a LOW  
c) El LED se apaga  
d) La interrupción se desactiva  

<details><summary>Respuestas</summary>

1. **b**  —  2. **c**  —  3. **c**  —  4. **b**  —  5. **b**

</details>

---

## Siguiente paso

Continúa con la **Lección 13: Librerías y sensores**. Ahora que dominas interrupciones, estás listo para conectar sensores reales (temperatura, distancia, pantallas) usando librerías que simplifican la comunicación.
