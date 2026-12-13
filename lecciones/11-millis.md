# Lección 11: Temporización sin delay() con millis()

## Objetivo
Aprender a temporizar acciones sin bloquear el programa usando `millis()`, permitiendo ejecutar múltiples tareas "a la vez" (multitarea cooperativa).

---

## Antes de empezar

**Requisitos**: Lecciones 01–07.

**Repaso exprés**:
- `delay(1000)` pausa TODO el programa 1 segundo. Durante esa pausa, no puedes leer botones, sensores ni responder a nada.
- `unsigned long` guarda números grandes sin signo (0 a 4.294.967.295). Necesario para `millis()`.
- Variables globales se declaran fuera de las funciones y se mantienen entre llamadas a `loop()`.
- `if/else` toma decisiones. `bool` guarda true/false.

---

## Concepto

`delay()` es como dormir: te desconectas de todo mientras esperas. `millis()` es como mirar un reloj: sigues haciendo cosas y solo actúas cuando "llega la hora".

**`millis()`** devuelve cuántos milisegundos han pasado desde que el ESP32 se encendió. Nunca se para, nunca se reinicia (hasta que desborda tras ~49,7 días).

El patrón básico:
```cpp
unsigned long anterior = 0;
const long intervalo = 1000;  // 1 segundo

void loop() {
  unsigned long ahora = millis();
  if (ahora - anterior >= intervalo) {
    anterior = ahora;
    // ¡Hacer algo! (parpadear LED, leer sensor, etc.)
  }
  // Aquí puedes hacer OTRAS COSAS sin esperar
}
```

**¿Por qué `ahora - anterior` y no `ahora >= anterior + intervalo`?** Porque la resta funciona correctamente incluso cuando `millis()` desborda (vuelve a 0 después de ~49 días). La suma podría fallar.

---

## Montaje en Wokwi

**Componentes**:
- 1 × ESP32 DevKit V4
- 2 × LED (rojo GPIO 23, verde GPIO 22) + resistencias

```json
{
  "version": 1,
  "author": "Curso ESP32",
  "editor": "wokwi",
  "parts": [
    {"type": "board-esp32-devkit-c-v4", "id": "esp", "top": 0, "left": 0, "attrs": {}},
    {"type": "wokwi-resistor", "id": "r1", "top": 180, "left": 200, "attrs": {"value": "220"}},
    {"type": "wokwi-led", "id": "led1", "top": 130, "left": 230, "attrs": {"color": "red"}},
    {"type": "wokwi-resistor", "id": "r2", "top": 180, "left": 320, "attrs": {"value": "220"}},
    {"type": "wokwi-led", "id": "led2", "top": 130, "left": 350, "attrs": {"color": "green"}}
  ],
  "connections": [
    ["esp:23", "r1:1", "orange", []],
    ["r1:2", "led1:A", "orange", []],
    ["led1:C", "esp:GND.1", "black", []],
    ["esp:22", "r2:1", "green", []],
    ["r2:2", "led2:A", "green", []],
    ["led2:C", "esp:GND.2", "black", []]
  ]
}
```

---

## Código de ejemplo

```cpp
// Lección 11: Dos LEDs parpadeando a ritmos distintos SIN delay()
// El LED rojo parpadea cada 500 ms, el verde cada 1300 ms

const int PIN_ROJO  = 23;
const int PIN_VERDE = 22;

// Variables para el LED rojo
bool estadoRojo = false;
unsigned long anteriorRojo = 0;
const long intervaloRojo = 500;    // ms

// Variables para el LED verde
bool estadoVerde = false;
unsigned long anteriorVerde = 0;
const long intervaloVerde = 1300;  // ms

void setup() {
  Serial.begin(115200);
  pinMode(PIN_ROJO, OUTPUT);
  pinMode(PIN_VERDE, OUTPUT);
  Serial.println("Dos LEDs, dos ritmos, sin delay()");
}

void loop() {
  unsigned long ahora = millis();  // Leer el "reloj" una vez por ciclo

  // --- LED Rojo: ¿toca cambiar? ---
  if (ahora - anteriorRojo >= intervaloRojo) {
    anteriorRojo = ahora;         // Anotar cuándo fue el último cambio
    estadoRojo = !estadoRojo;     // Invertir estado
    digitalWrite(PIN_ROJO, estadoRojo ? HIGH : LOW);
  }

  // --- LED Verde: ¿toca cambiar? ---
  if (ahora - anteriorVerde >= intervaloVerde) {
    anteriorVerde = ahora;
    estadoVerde = !estadoVerde;
    digitalWrite(PIN_VERDE, estadoVerde ? HIGH : LOW);
  }

  // Aquí podrías leer botones, sensores, Serial... sin que nada se bloquee
}
```

### Línea por línea

- **`unsigned long anteriorRojo = 0;`**: guarda el momento (ms) del último cambio de estado. `unsigned long` porque `millis()` devuelve ese tipo.
- **`millis()`**: devuelve los ms desde el arranque. Es un "reloj" que nunca se para.
- **`if (ahora - anteriorRojo >= intervaloRojo)`**: compara cuánto tiempo pasó desde el último cambio. Si es suficiente, actúa.
- **`anteriorRojo = ahora;`**: IMPORTANTE: actualiza la marca temporal DESPUÉS de actuar.
- **Sin `delay()`**: el `loop()` gira miles de veces por segundo. Cada LED comprueba independientemente si le toca cambiar. No se bloquean entre sí.

> **Ventaja sobre delay()**: con `delay(500)`, no podrías hacer nada durante medio segundo. Con `millis()`, el programa sigue girando y puede atender otras tareas en cada ciclo.

---

## Errores típicos

### 1. Usar `int` en vez de `unsigned long` para millis()
**Error**: `int anterior = millis();`
**Síntoma**: funciona unos segundos y luego falla. `int` desborda rápidamente (máximo 32.767 ms ≈ 32 s en Arduino Uno, o 2.147 s en ESP32).
**Solución**: SIEMPRE usa `unsigned long` para cualquier variable que almacene valores de `millis()`.

### 2. Comparar con `==` en vez de `>=`
**Error**: `if (ahora - anterior == intervalo)`.
**Síntoma**: a veces el LED no cambia porque `loop()` puede tardar justo un poco más y saltarse el valor exacto.
**Solución**: usa `>=`. Así funciona aunque el momento exacto se pase por 1–2 ms.

### 3. Mezclar millis() con delay()
**Error**: usar `millis()` para un LED pero `delay(1000)` para otro.
**Síntoma**: el `delay()` bloquea todo, anulando la ventaja de `millis()` para los otros temporizadores.
**Solución**: si usas `millis()`, evita `delay()` en el mismo programa (o úsalo solo para pausas muy cortas, < 10 ms).

---

## Retos

### Fácil

**Reto 1 — Cambiar velocidades**: Haz que el LED rojo parpadee cada 200 ms y el verde cada 2000 ms.
- *Resultado esperado*: uno muy rápido, otro muy lento, simultáneamente.
<details><summary>Pista</summary>

solo cambia los valores de `intervaloRojo` e `intervaloVerde`.

</details>

**Reto 2 — Tres LEDs**: Añade un tercer LED (azul, GPIO 21) con su propio intervalo de 750 ms.
- *Resultado esperado*: tres LEDs parpadeando a tres ritmos distintos sin interferirse.
<details><summary>Pista</summary>

crea un tercer grupo de variables (estadoAzul, anteriorAzul, intervaloAzul) y un tercer bloque if en loop.

</details>

### Medio

**Reto 3 — Cronómetro por Serial**: Muestra los segundos transcurridos cada segundo usando millis (sin delay). Formato: "Tiempo: 1 s", "Tiempo: 2 s", etc.
- *Resultado esperado*: un cronómetro preciso sin bloquear el programa.
<details><summary>Pista</summary>

usa un temporizador de 1000 ms e incrementa un contador cada vez que se dispara.

</details>

**Reto 4 — Parpadeo acelerado con millis**: El LED rojo empieza parpadeando a 1000 ms. Cada 5 segundos (usa otro temporizador), reduce el intervalo en 100 ms. Al llegar a 100 ms, vuelve a 1000 ms.
- *Resultado esperado*: aceleración gradual cada 5 segundos.
<details><summary>Pista</summary>

necesitas DOS temporizadores con millis: uno para el parpadeo del LED y otro para contar los 5 segundos.

</details>

**Reto 5 — LED + botón sin bloqueo**: Mientras un LED parpadea con millis, lee un botón (GPIO 14) para encender/apagar el otro LED con toggle. Todo sin delay.
- *Resultado esperado*: el LED rojo parpadea independientemente; el botón controla el verde al instante.
<details><summary>Pista</summary>

combina el patrón millis del LED con la lectura de botón con antirrebote (lección 06).

</details>

### Difícil

**Reto 6 — Semáforo con millis**: Implementa un semáforo completo (rojo 3 s → amarillo 1 s → verde 2 s) usando millis y una variable de estado (máquina de estados finita). Sin ningún delay.
- *Resultado esperado*: semáforo fluido sin bloquear el programa.
<details><summary>Pista</summary>

usa una variable `int fase` y un temporizador. Cuando el temporizador se dispara, cambia la fase y ajusta el intervalo según la nueva fase.

</details>

**Reto 7 — Scheduler casero**: Crea un array de structs con: pin, intervalo, anteriorMs, estado. Haz que un único bucle for maneje N LEDs, cada uno con su propio intervalo.
- *Resultado esperado*: añadir un LED es solo añadir una línea al array.
<details><summary>Pista</summary>

`struct Tarea { int pin; long intervalo; unsigned long anterior; bool estado; };` y un array `Tarea tareas[] = { ... };`.

</details>

---

## Mini test

**1.** ¿Qué devuelve `millis()`?

a) La hora actual  
b) Los milisegundos desde que se encendió el ESP32  
c) La temperatura del chip  
d) Un número aleatorio  

**2.** ¿Por qué NO debes usar `int` para almacenar valores de `millis()`?

a) Porque int es más lento  
b) Porque int no existe en ESP32  
c) Porque int se desborda demasiado rápido para almacenar milisegundos  
d) Porque int solo guarda números negativos  

**3.** ¿Cuál es la ventaja principal de millis() sobre delay()?

a) millis() es más preciso  
b) millis() no bloquea el programa, permitiendo hacer varias cosas "a la vez"  
c) millis() consume menos energía  
d) millis() funciona sin electricidad  

**4.** ¿Después de cuánto tiempo desborda `millis()`?

a) 1 hora  
b) 24 horas  
c) Aproximadamente 49,7 días  
d) Nunca desborda  

**5.** ¿Qué es una "máquina de estados"?

a) Un robot  
b) Un programa que cambia su comportamiento según una variable de estado (fase)  
c) Un tipo de motor  
d) Una función de Arduino  

<details><summary>Respuestas</summary>

1. **b**  —  2. **c**  —  3. **b**  —  4. **c**  —  5. **b**

</details>

---

## Siguiente paso

Continúa con la **Lección 12: Interrupciones**. Si millis() es "mirar el reloj periódicamente", las interrupciones son "que suene una alarma" que detiene lo que estés haciendo para atender algo urgente.
