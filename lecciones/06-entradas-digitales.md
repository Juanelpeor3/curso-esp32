# Lección 06: Entradas digitales (pulsadores)

## Objetivo
Aprender a leer el estado de un pulsador con `digitalRead()`, entender `INPUT_PULLUP` y aplicar antirrebote (debounce) para obtener lecturas fiables.

---

## Antes de empezar

**Requisitos**: Lecciones 01–05.

**Repaso exprés**:
- `pinMode(pin, OUTPUT)` configura un pin como salida; `digitalWrite(pin, HIGH/LOW)` lo controla.
- Las variables (`int`, `bool`) guardan datos. `const` hace que no se puedan modificar.
- `if/else` toma decisiones. `==` compara, `=` asigna (¡no confundirlos!).
- Las funciones agrupan código reutilizable: `void miFuncion(parámetros) { ... }`.
- El ESP32 trabaja a 3,3 V. Los pines GPIO 6–11 no se usan. Los GPIO 34–39 son solo de entrada y **no tienen pullup interno**.

---

## Concepto

Piensa en un timbre. Cuando nadie lo pulsa, el circuito está "abierto" (no pasa corriente). Cuando alguien lo pulsa, el circuito se "cierra" y suena. Un **pulsador** en electrónica hace lo mismo: conecta o desconecta un circuito.

El problema es: cuando el pulsador no está pulsado, el pin queda "al aire" (ni conectado a 3,3 V ni a GND). Eso genera lecturas aleatorias (ruido). La solución es una **resistencia de pullup**: mantiene el pin en HIGH cuando no se pulsa.

El ESP32 tiene resistencias pullup **internas** en la mayoría de sus pines (excepto GPIO 34–39). Al usar `INPUT_PULLUP`:
- **Sin pulsar** → el pin lee HIGH (1).
- **Pulsado** → el pin lee LOW (0), porque el botón conecta el pin a GND.

Sí, es "al revés" de lo que esperarías. Con pullup, **pulsado = LOW**.

Otro problema: el **rebote** (bounce). Al pulsar un botón mecánico, el contacto vibra durante unos milisegundos y genera varias señales HIGH/LOW rápidas. Sin antirrebote, tu programa puede contar un solo clic como 5 o 10 pulsaciones.

---

## Montaje en Wokwi

**Componentes**:
- 1 × ESP32 DevKit V4
- 1 × Pulsador
- 1 × LED rojo
- 1 × Resistencia 220 Ω

**Pines**: GPIO 14 (pulsador con INPUT_PULLUP), GPIO 23 (LED). Ambos son pines seguros.

> **Nota ESP32**: no uses GPIO 34–39 con `INPUT_PULLUP` porque esos pines NO tienen pullup interno. Para este circuito, GPIO 14 es perfecto.

```json
{
  "version": 1,
  "author": "Curso ESP32",
  "editor": "wokwi",
  "parts": [
    {"type": "board-esp32-devkit-c-v4", "id": "esp", "top": 0, "left": 0, "attrs": {}},
    {"type": "wokwi-pushbutton", "id": "btn1", "top": 180, "left": 200, "attrs": {"color": "green"}},
    {"type": "wokwi-resistor", "id": "r1", "top": 230, "left": 320, "attrs": {"value": "220"}},
    {"type": "wokwi-led", "id": "led1", "top": 180, "left": 350, "attrs": {"color": "red"}}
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
// Lección 06: Entradas digitales con pulsador y antirrebote
// Al pulsar el botón, el LED cambia de estado (toggle)

const int PIN_BOTON = 14;   // Pulsador conectado a GPIO 14
const int PIN_LED   = 23;   // LED conectado a GPIO 23

bool estadoLed = false;         // Estado actual del LED (apagado)
bool lecturaAnterior = HIGH;    // Última lectura del botón (HIGH = no pulsado)
unsigned long ultimoRebote = 0; // Marca de tiempo del último cambio
const int RETARDO_REBOTE = 50;  // Milisegundos de espera para antirrebote

void setup() {
  Serial.begin(115200);

  // INPUT_PULLUP activa la resistencia interna: el pin lee HIGH cuando no se pulsa
  pinMode(PIN_BOTON, INPUT_PULLUP);
  pinMode(PIN_LED, OUTPUT);

  Serial.println("Pulsa el boton para encender/apagar el LED");
}

void loop() {
  bool lecturaActual = digitalRead(PIN_BOTON);  // Leer el estado del botón

  // ¿Ha cambiado la lectura respecto a la anterior?
  if (lecturaActual != lecturaAnterior) {
    ultimoRebote = millis();  // Reiniciar el temporizador de rebote
  }

  // Si ha pasado suficiente tiempo desde el último cambio...
  if ((millis() - ultimoRebote) > RETARDO_REBOTE) {
    // ...y el botón está pulsado (LOW con pullup)
    if (lecturaActual == LOW && lecturaAnterior == HIGH) {
      // Cambiar el estado del LED (toggle)
      estadoLed = !estadoLed;             // Invertir: true→false, false→true
      digitalWrite(PIN_LED, estadoLed);   // Aplicar el nuevo estado

      Serial.print("LED: ");
      Serial.println(estadoLed ? "ENCENDIDO" : "APAGADO");
    }
  }

  lecturaAnterior = lecturaActual;  // Guardar la lectura para la siguiente vuelta
}
```

### Línea por línea

- **`pinMode(PIN_BOTON, INPUT_PULLUP)`**: configura GPIO 14 como entrada con pullup interno. Sin pulsar → HIGH. Pulsado → LOW.
- **`digitalRead(PIN_BOTON)`**: lee el estado actual del pin. Devuelve `HIGH` (1) o `LOW` (0).
- **Antirrebote**: comparamos la lectura actual con la anterior. Si cambió, anotamos el momento (`millis()`). Solo aceptamos el cambio si han pasado al menos 50 ms estables. Esto filtra las vibraciones mecánicas.
- **`estadoLed = !estadoLed`**: el operador `!` invierte un booleano. Es la forma más limpia de hacer un toggle.
- **`estadoLed ? "ENCENDIDO" : "APAGADO"`**: operador ternario. Si `estadoLed` es true devuelve la primera cadena; si es false, la segunda.

---

## Errores típicos

### 1. Usar INPUT_PULLUP en GPIO 34–39
**Error**: `pinMode(34, INPUT_PULLUP)`.
**Síntoma**: el pin lee valores aleatorios aunque no toques el botón.
**Solución**: los pines 34–39 del ESP32 NO tienen pullup interno. Usa pines como GPIO 14, 13, 27, etc. para botones con pullup. O añade una resistencia externa de 10 kΩ.

### 2. Esperar HIGH cuando se pulsa
**Error**: escribir `if (digitalRead(PIN_BOTON) == HIGH)` pensando que HIGH = pulsado.
**Síntoma**: el LED responde al revés: está encendido sin pulsar y se apaga al pulsar.
**Solución**: con `INPUT_PULLUP`, pulsado = LOW. Recuérdalo: "pullup → pulsado es LOW".

### 3. No hacer antirrebote
**Error**: leer directamente sin filtro de rebote.
**Síntoma**: un solo clic se cuenta varias veces. El LED parpadea o cambia de estado impredeciblemente.
**Solución**: implementa un retardo de 50 ms como en el ejemplo, o usa `delay(50)` justo después de detectar una pulsación (más simple pero bloquea el programa).

---

## Retos

### Fácil

**Reto 1 — Botón encendido directo**: Simplifica el código: mientras el botón esté pulsado, el LED está encendido; al soltar, se apaga. Sin toggle, sin antirrebote.
- *Resultado esperado*: el LED se enciende solo mientras mantienes pulsado.
<details><summary>Pista</summary>

solo necesitas un `if/else` que lea el botón y encienda o apague el LED.

</details>

**Reto 2 — Invertir la lógica**: Haz que el LED esté encendido por defecto y se apague al pulsar el botón.
- *Resultado esperado*: LED siempre encendido, se apaga solo al mantener pulsado.
<details><summary>Pista</summary>

intercambia HIGH y LOW en el `digitalWrite`, o usa `!digitalRead(...)`.

</details>

### Medio

**Reto 3 — Dos botones, dos LEDs**: Añade un segundo pulsador (GPIO 27) y un segundo LED (GPIO 22). Cada botón controla su LED de forma independiente (toggle con antirrebote).
- *Resultado esperado*: cada botón enciende/apaga su propio LED sin afectar al otro.
<details><summary>Pista</summary>

necesitas variables de estado y de rebote independientes para cada botón. O mejor aún, crea una función `bool leerBotonConRebote(...)`.

</details>

**Reto 4 — Contador de pulsaciones**: Cada vez que pulses el botón, incrementa un contador y muéstralo por el monitor serie. Al llegar a 10, reinicia a 0 y haz parpadear el LED 3 veces.
- *Resultado esperado*: "Pulsaciones: 1", "Pulsaciones: 2"... al llegar a 10, el LED parpadea y el contador vuelve a 0.
<details><summary>Pista</summary>

usa una variable `int contador = 0;` y el operador `%` (módulo) o un `if` para detectar cuando llega a 10.

</details>

**Reto 5 — Pulsación larga vs corta**: Detecta si el usuario pulsó brevemente (< 500 ms) o largamente (≥ 500 ms). Si fue corto, enciende el LED rojo. Si fue largo, enciende el verde (añade un segundo LED en GPIO 22).
- *Resultado esperado*: LED rojo parpadea una vez con pulsación corta; LED verde parpadea una vez con pulsación larga.
<details><summary>Pista</summary>

guarda `millis()` cuando el botón pasa a LOW (pulsado) y calcula la diferencia cuando pasa a HIGH (soltado).

</details>

### Difícil

**Reto 6 — Secuencia secreta**: El usuario debe pulsar una secuencia específica (ejemplo: corto-corto-largo-corto). Si la secuencia es correcta, el LED parpadea rápido 5 veces ("acceso concedido"). Si es incorrecta, parpadea lento 2 veces.
- *Resultado esperado*: solo la secuencia correcta activa la señal de éxito.
<details><summary>Pista</summary>

usa un array para guardar la secuencia esperada y otro para las pulsaciones del usuario. Compara al completar 4 pulsaciones.

</details>

**Reto 7 — Función antirrebote reutilizable**: Crea una función `bool botonPulsado(int pin, bool &lecturaAnterior, unsigned long &ultimoRebote)` que encapsule toda la lógica de antirrebote. Úsala para dos botones distintos con una sola función.
- *Resultado esperado*: el código del `loop()` queda limpio, con una sola llamada por botón.
<details><summary>Pista</summary>

los parámetros con `&` son referencias: la función modifica directamente las variables originales, no copias.

</details>

---

## Mini test

**1.** ¿Qué lee `digitalRead()` en un pin con `INPUT_PULLUP` cuando el botón NO está pulsado?

a) LOW  
b) Un valor aleatorio  
c) HIGH  
d) 3.3  

**2.** ¿Por qué los GPIO 34–39 del ESP32 no sirven para `INPUT_PULLUP`?

a) Porque están dañados  
b) Son pines de salida solamente  
c) No tienen resistencia pullup interna  
d) Están reservados para WiFi  

**3.** ¿Qué es el "rebote" (bounce) de un pulsador?

a) Que el botón se rompe  
b) Vibraciones mecánicas que generan múltiples señales rápidas al pulsar  
c) Que el pin cambia de entrada a salida  
d) Un error del compilador  

**4.** ¿Qué hace `estadoLed = !estadoLed;`?

a) Borra la variable  
b) La pone siempre en true  
c) Invierte su valor: true pasa a false y viceversa  
d) La multiplica por -1  

**5.** ¿Cuántos milisegundos de espera suele bastar para filtrar el rebote?

a) 1 ms  
b) 5000 ms  
c) 50 ms  
d) 0 ms (no hace falta esperar)  

<details><summary>Respuestas</summary>

1. **c**  —  2. **c**  —  3. **b**  —  4. **c**  —  5. **c**

</details>

---

## Siguiente paso

Continúa con la **Lección 07: Monitor serie y depuración**. Ya has visto `Serial.println()` en ejemplos anteriores; ahora aprenderás a usarlo a fondo para depurar tus programas y recibir datos del usuario.