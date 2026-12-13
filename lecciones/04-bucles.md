# Lección 04: Bucles (for, while, do-while)

## Objetivo
Aprender a repetir bloques de código con `for`, `while` y `do-while`, y controlar la ejecución con `break` y `continue`.

---

## Antes de empezar

**Requisitos**: Lecciones 01–03.

**Repaso exprés**:
- `setup()` se ejecuta una vez; `loop()` se repite infinitamente.
- `pinMode(pin, OUTPUT)` y `digitalWrite(pin, HIGH/LOW)` controlan salidas digitales.
- Variables: `int i = 0;` declara un entero. `i++` suma 1.
- Condicionales: `if (condición) { ... } else { ... }` toma decisiones.
- Operadores de comparación: `<`, `>`, `<=`, `>=`, `==`, `!=`.

---

## Concepto

Imagina que tienes que contar del 1 al 100 en voz alta. No escribirías 100 líneas de código, ¿verdad? Un **bucle** repite un bloque de código mientras se cumpla una condición.

### for — "repite N veces"
Perfecto cuando sabes cuántas repeticiones quieres.

```cpp
for (inicio; condición; incremento) {
  // código que se repite
}
```

Ejemplo: `for (int i = 0; i < 5; i++)` → repite 5 veces (i = 0, 1, 2, 3, 4).

### while — "repite mientras..."
Perfecto cuando no sabes cuántas veces, pero tienes una condición.

```cpp
while (condición) {
  // código que se repite mientras condición sea true
}
```

### do-while — "haz al menos una vez, luego repite mientras..."
Como `while`, pero ejecuta el código **al menos una vez** antes de comprobar la condición.

```cpp
do {
  // se ejecuta al menos una vez
} while (condición);  // ← punto y coma obligatorio
```

### Controles de flujo

- **`break;`** — sale del bucle inmediatamente, sin importar la condición.
- **`continue;`** — salta al siguiente ciclo del bucle, sin ejecutar lo que queda debajo.

---

## Montaje en Wokwi

**Componentes**:
- 1 × ESP32 DevKit V4
- 4 × LED (rojo, verde, azul, amarillo en GPIO 23, 22, 21, 19)
- 4 × Resistencia 220 Ω

```json
{
  "version": 1,
  "author": "Curso ESP32",
  "editor": "wokwi",
  "parts": [
    {"type": "board-esp32-devkit-c-v4", "id": "esp", "top": 0, "left": 0, "attrs": {}},
    {"type": "wokwi-resistor", "id": "r1", "top": 200, "left": 180, "attrs": {"value": "220"}},
    {"type": "wokwi-led", "id": "led1", "top": 150, "left": 210, "attrs": {"color": "red"}},
    {"type": "wokwi-resistor", "id": "r2", "top": 200, "left": 270, "attrs": {"value": "220"}},
    {"type": "wokwi-led", "id": "led2", "top": 150, "left": 300, "attrs": {"color": "green"}},
    {"type": "wokwi-resistor", "id": "r3", "top": 200, "left": 360, "attrs": {"value": "220"}},
    {"type": "wokwi-led", "id": "led3", "top": 150, "left": 390, "attrs": {"color": "blue"}},
    {"type": "wokwi-resistor", "id": "r4", "top": 200, "left": 450, "attrs": {"value": "220"}},
    {"type": "wokwi-led", "id": "led4", "top": 150, "left": 480, "attrs": {"color": "yellow"}}
  ],
  "connections": [
    ["esp:23", "r1:1", "orange", []],
    ["r1:2", "led1:A", "orange", []],
    ["led1:C", "esp:GND.1", "black", []],
    ["esp:22", "r2:1", "green", []],
    ["r2:2", "led2:A", "green", []],
    ["led2:C", "esp:GND.1", "black", []],
    ["esp:21", "r3:1", "blue", []],
    ["r3:2", "led3:A", "blue", []],
    ["led3:C", "esp:GND.2", "black", []],
    ["esp:19", "r4:1", "purple", []],
    ["r4:2", "led4:A", "purple", []],
    ["led4:C", "esp:GND.2", "black", []]
  ]
}
```

---

## Código de ejemplo

```cpp
// Lección 04: Bucles — secuencia de LEDs tipo Knight Rider
// 4 LEDs se encienden en secuencia de ida y vuelta

// Guardamos los pines en un array (lista de valores)
// Los arrays se verán a fondo en la lección 10, pero aquí es intuitivo
const int PINES[] = {23, 22, 21, 19};
const int NUM_LEDS = 4;
const int VELOCIDAD = 150;  // Milisegundos entre cada LED

void setup() {
  Serial.begin(115200);

  // Bucle for para configurar todos los pines como salida
  for (int i = 0; i < NUM_LEDS; i++) {
    pinMode(PINES[i], OUTPUT);
  }

  Serial.println("=== Leccion 04: Bucles ===");

  // Demostración de while en setup (cuenta del 1 al 5)
  int cuenta = 1;
  while (cuenta <= 5) {
    Serial.print("Cuenta: ");
    Serial.println(cuenta);
    cuenta++;   // ¡Sin esto, bucle infinito!
  }

  // Demostración de do-while (se ejecuta al menos una vez)
  int x = 100;
  do {
    Serial.println("Esto se ejecuta al menos una vez, aunque x=100 > 5");
  } while (x < 5);  // Condición falsa, pero ya se ejecutó una vez
}

void loop() {
  // --- Secuencia de ida (izquierda a derecha) ---
  for (int i = 0; i < NUM_LEDS; i++) {
    digitalWrite(PINES[i], HIGH);    // Encender LED actual
    delay(VELOCIDAD);
    digitalWrite(PINES[i], LOW);     // Apagar LED actual
  }

  // --- Secuencia de vuelta (derecha a izquierda) ---
  // Empezamos en NUM_LEDS-2 para no repetir los extremos
  for (int i = NUM_LEDS - 2; i > 0; i--) {
    digitalWrite(PINES[i], HIGH);
    delay(VELOCIDAD);
    digitalWrite(PINES[i], LOW);
  }
}
```

### Línea por línea

- **`const int PINES[] = {23, 22, 21, 19};`**: un **array** (lista) de 4 enteros. `PINES[0]` es 23, `PINES[1]` es 22, etc. Los índices empiezan en 0.
- **`for (int i = 0; i < NUM_LEDS; i++)`**: el bucle for tiene tres partes:
  1. `int i = 0` — inicialización (se ejecuta una vez al empezar).
  2. `i < NUM_LEDS` — condición (se comprueba antes de cada repetición).
  3. `i++` — incremento (se ejecuta al final de cada repetición).
- **`i < NUM_LEDS`**: con 4 LEDs, `i` toma valores 0, 1, 2, 3 (nunca 4).
- **`while (cuenta <= 5)`**: repite mientras `cuenta` sea ≤ 5. Si la condición es falsa desde el inicio, no se ejecuta nunca.
- **`do { ... } while (x < 5);`**: primero ejecuta el bloque, luego comprueba la condición. Siempre se ejecuta al menos una vez.
- **`for (int i = NUM_LEDS - 2; i > 0; i--)`**: bucle inverso. `i--` resta 1. Empieza en 2 y llega hasta 1 (no incluye 0 ni 3 para evitar repetir los extremos).

---

## Errores típicos

### 1. Bucle infinito por olvidar el incremento
**Error**: `while (x < 10) { Serial.println(x); }` sin `x++`.
**Síntoma**: el programa se "cuelga" y no avanza (imprime el mismo valor para siempre).
**Solución**: asegúrate de que la condición cambie en algún momento. En `while`, incluye un incremento. En `for`, el incremento está en la tercera parte.

### 2. Error "off-by-one" (uno de más o de menos)
**Error**: `for (int i = 0; i <= 4; i++)` cuando tienes un array de 4 elementos.
**Síntoma**: accede a `PINES[4]`, que no existe. Puede causar comportamiento errático o incluso un crash.
**Solución**: si tienes N elementos, usa `i < N` (no `i <= N`). Los índices van de 0 a N-1.

### 3. Punto y coma después del for
**Error**: `for (int i = 0; i < 5; i++);` con un `;` al final.
**Síntoma**: el bucle se ejecuta 5 veces pero el bloque `{ }` que sigue solo se ejecuta una vez (no pertenece al for).
**Solución**: nunca pongas `;` justo después de `for(...)`. Las llaves `{ }` van pegadas.

---

## Retos

### Fácil

**Reto 1 — Velocidad variable**: Cambia `VELOCIDAD` a 50 ms y luego a 500 ms. Observa la diferencia.
- *Resultado esperado*: la secuencia va más rápida o más lenta.
<details><summary>Pista</summary>

solo cambia el valor de la constante `VELOCIDAD`.

</details>

**Reto 2 — Cuenta atrás por Serial**: Usa un bucle `for` para imprimir una cuenta atrás del 10 al 1 en el monitor serie, seguido de "¡Despegue!".
- *Resultado esperado*: "10, 9, 8, ... 1, Despegue!".
<details><summary>Pista</summary>

`for (int i = 10; i >= 1; i--)` decrementa con `i--`.

</details>

### Medio

**Reto 3 — Solo los pares**: Enciende los LEDs solo en posiciones pares del array (posición 0 y 2). Salta las impares con `continue`.
- *Resultado esperado*: solo se encienden el LED 1 y el LED 3 (posiciones 0 y 2).
<details><summary>Pista</summary>

dentro del for, `if (i % 2 != 0) continue;` salta las posiciones impares.

</details>

**Reto 4 — Parpadeo acelerado**: Haz que los 4 LEDs parpadeen al unísono, empezando con delay de 1000 ms y reduciendo 100 ms en cada repetición. Al llegar a 100 ms, detente con `break`.
- *Resultado esperado*: los LEDs parpadean cada vez más rápido y luego paran.
<details><summary>Pista</summary>

usa un `while (true)` con una variable `tiempoMs` que decrece. Cuando `tiempoMs < 100`, haz `break`.

</details>

**Reto 5 — Tabla de multiplicar**: Pide un número al usuario por Serial. Usa un bucle `for` para imprimir su tabla de multiplicar del 1 al 10.
- *Resultado esperado*: "5 x 1 = 5", "5 x 2 = 10", etc.
<details><summary>Pista</summary>

lee con `Serial.readStringUntil('\n').toInt()` y multiplica dentro del for.

</details>

### Difícil

**Reto 6 — Efecto "creciente"**: Los LEDs se encienden progresivamente: primero solo el 1, luego 1+2, luego 1+2+3, luego todos. Después se apagan en orden inverso: primero se apaga el 4, luego el 3, etc.
- *Resultado esperado*: efecto de "llenado" y "vaciado".
<details><summary>Pista</summary>

usa bucles anidados: el externo controla hasta dónde llegar, el interno enciende todos hasta esa posición.

</details>

**Reto 7 — Patrón binario**: Muestra en los 4 LEDs la representación binaria de los números del 0 al 15. El LED 1 es el bit más significativo. Espera 1 segundo entre números.
- *Resultado esperado*: 0=todo apagado, 1=solo LED 4, 2=solo LED 3, 3=LEDs 3+4, ... 15=todos encendidos.
<details><summary>Pista</summary>

para cada número `n`, comprueba cada bit con `(n >> i) & 1`. Si el bit es 1, enciende el LED correspondiente.

</details>

---

## Mini test

**1.** ¿Cuántas veces se ejecuta `for (int i = 0; i < 3; i++)`?

a) 2  
b) 3  
c) 4  
d) Infinitas  

**2.** ¿Cuál es la diferencia entre `while` y `do-while`?

a) No hay diferencia  
b) `do-while` se ejecuta al menos una vez antes de comprobar la condición  
c) `while` es más rápido  
d) `do-while` no existe en C++  

**3.** ¿Qué hace `break;` dentro de un bucle?

a) Pausa el programa 1 segundo  
b) Sale del bucle inmediatamente  
c) Reinicia el bucle desde el principio  
d) Salta a la siguiente iteración  

**4.** ¿Qué hace `continue;` dentro de un bucle?

a) Sale del bucle  
b) Pausa el bucle  
c) Salta al final del bloque y empieza la siguiente iteración  
d) Repite la iteración actual  

**5.** Si tienes `int arr[] = {10, 20, 30};`, ¿qué valor tiene `arr[1]`?

a) 10  
b) 20  
c) 30  
d) Error  

<details><summary>Respuestas</summary>

1. **b**  —  2. **b**  —  3. **b**  —  4. **c**  —  5. **b**

</details>

---

## Siguiente paso

Continúa con la **Lección 05: Funciones propias**. Los bucles te permiten repetir código, pero las funciones te permiten **organizar** y **reutilizar** bloques enteros de código con un solo nombre.
