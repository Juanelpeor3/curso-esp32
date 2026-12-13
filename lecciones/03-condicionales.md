# Lección 03: Condicionales (if/else) y operadores

## Objetivo
Aprender a tomar decisiones en tu código con `if`, `else`, `else if` y `switch/case`, y dominar los operadores de comparación y lógicos.

---

## Antes de empezar

**Requisitos**: Lecciones 01–02.

**Repaso exprés**:
- `setup()` se ejecuta una vez; `loop()` se repite.
- `pinMode(pin, OUTPUT)` configura un pin como salida.
- `digitalWrite(pin, HIGH/LOW)` enciende/apaga un pin.
- Las variables guardan datos: `int contador = 0;`, `bool activo = true;`.
- `const` define valores que no cambian: `const int PIN_LED = 23;`.
- El ESP32 trabaja a 3,3 V. Pines GPIO 6–11 no se usan.

---

## Concepto

Imagina que llevas paraguas dependiendo del clima: **si** llueve, lo llevas; **si no**, no. En programación, `if/else` hace exactamente eso: ejecuta un bloque de código **solo si se cumple una condición**.

```cpp
if (condición) {
  // Se ejecuta si la condición es verdadera
} else {
  // Se ejecuta si la condición es falsa
}
```

### Operadores de comparación

| Operador | Significado       | Ejemplo          |
|----------|-------------------|------------------|
| `==`     | Igual a           | `x == 5`         |
| `!=`     | Distinto de       | `x != 0`         |
| `<`      | Menor que         | `x < 10`         |
| `>`      | Mayor que         | `x > 100`        |
| `<=`     | Menor o igual     | `x <= 255`       |
| `>=`     | Mayor o igual     | `x >= 0`         |

**¡Cuidado!** `=` es **asignación** (guarda un valor). `==` es **comparación** (pregunta si son iguales). Confundirlos es el error nº 1 de principiantes.

### Operadores lógicos

| Operador | Significado | Ejemplo                        |
|----------|-------------|--------------------------------|
| `&&`     | Y (AND)     | `x > 0 && x < 100` (ambas deben cumplirse) |
| `\|\|`   | O (OR)      | `x == 0 \|\| x == 255` (basta una) |
| `!`      | NO (NOT)    | `!activo` (invierte: true→false) |

---

## Montaje en Wokwi

**Componentes**:
- 1 × ESP32 DevKit V4
- 2 × LED (rojo en GPIO 23, verde en GPIO 22)
- 2 × Resistencia 220 Ω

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
// Lección 03: Condicionales — un contador decide qué LED encender
// Par: LED rojo. Impar: LED verde.

const int PIN_ROJO  = 23;
const int PIN_VERDE = 22;

int contador = 0;

void setup() {
  Serial.begin(115200);
  pinMode(PIN_ROJO, OUTPUT);
  pinMode(PIN_VERDE, OUTPUT);

  Serial.println("=== Leccion 03: Condicionales ===");
}

void loop() {
  contador++;

  // --- if / else ---
  // Si el contador es par → LED rojo; si es impar → LED verde
  if (contador % 2 == 0) {
    // Par
    digitalWrite(PIN_ROJO, HIGH);
    digitalWrite(PIN_VERDE, LOW);
    Serial.print(contador);
    Serial.println(" es PAR -> LED rojo");
  } else {
    // Impar
    digitalWrite(PIN_ROJO, LOW);
    digitalWrite(PIN_VERDE, HIGH);
    Serial.print(contador);
    Serial.println(" es IMPAR -> LED verde");
  }

  // --- if / else if / else ---
  // Categorizar el contador
  if (contador <= 5) {
    Serial.println("  Fase: inicio");
  } else if (contador <= 10) {
    Serial.println("  Fase: media");
  } else if (contador <= 15) {
    Serial.println("  Fase: avanzada");
  } else {
    Serial.println("  Fase: final (reiniciando)");
    contador = 0;  // Reiniciar
  }

  // --- Operadores lógicos ---
  if (contador > 3 && contador < 8) {
    Serial.println("  (Dentro del rango 4-7)");
  }

  delay(1000);
}
```

### Extra: switch/case

Cuando comparas una variable con muchos valores concretos, `switch` es más limpio que muchos `if/else if`:

```cpp
switch (contador) {
  case 1:
    Serial.println("Uno");
    break;                     // ¡Obligatorio! Sin break, cae al siguiente caso
  case 2:
    Serial.println("Dos");
    break;
  case 3:
    Serial.println("Tres");
    break;
  default:                     // Se ejecuta si ningún case coincide
    Serial.println("Otro");
    break;
}
```

### Línea por línea

- **`if (contador % 2 == 0)`**: comprueba si el resto de dividir entre 2 es 0 (par). Los paréntesis son obligatorios.
- **`else`**: se ejecuta cuando la condición del `if` es falsa. No lleva condición propia.
- **`else if (contador <= 10)`**: encadena otra condición. Solo se evalúa si las anteriores fueron falsas.
- **`&&`**: operador AND. `contador > 3 && contador < 8` es verdadero solo si ambas condiciones se cumplen.
- **`switch/case`**: compara `contador` con valores exactos. `break` sale del switch; sin él, se ejecutarían los siguientes casos.

---

## Errores típicos

### 1. Usar `=` en vez de `==`
**Error**: escribir `if (x = 5)` en vez de `if (x == 5)`.
**Síntoma**: la condición **siempre es verdadera** porque `x = 5` asigna 5 a `x` y devuelve 5 (que es "verdadero" en C++).
**Solución**: usa `==` para comparar. Truco: escribe `if (5 == x)` — si te equivocas y pones `=`, el compilador da error porque no puedes asignar a un número.

### 2. Olvidar `break` en switch/case
**Error**: no poner `break;` al final de un caso.
**Síntoma**: se ejecutan TODOS los casos siguientes (efecto "cascada" o "fall-through").
**Solución**: siempre pon `break;` al final de cada `case`, salvo que quieras la cascada intencionalmente.

### 3. Olvidar las llaves `{}`
**Error**: escribir `if (x > 5) Serial.println("A"); Serial.println("B");` esperando que "B" solo se imprima cuando x > 5.
**Síntoma**: "B" se imprime SIEMPRE. Sin llaves, solo la primera instrucción pertenece al `if`.
**Solución**: siempre usa llaves `{ }`, incluso para una sola línea. Es más seguro.

---

## Retos

### Fácil

**Reto 1 — Múltiplo de 3**: Modifica el código para que el LED rojo se encienda cuando el contador sea múltiplo de 3 (y el verde en caso contrario).
- *Resultado esperado*: rojo en 3, 6, 9, 12... Verde el resto.
<details><summary>Pista</summary>

usa `contador % 3 == 0`.

</details>

**Reto 2 — Rango de peligro**: Si el contador está entre 8 y 12 (incluidos), enciende ambos LEDs. Fuera de ese rango, apaga ambos.
- *Resultado esperado*: ambos LEDs encendidos solo durante los conteos 8–12.
<details><summary>Pista</summary>

usa `&&` para combinar: `contador >= 8 && contador <= 12`.

</details>

### Medio

**Reto 3 — Semáforo con switch**: Usa `switch/case` con una variable `fase` (0, 1, 2). Fase 0: rojo ON. Fase 1: ambos ON (ámbar). Fase 2: verde ON. Incrementa la fase y reinicia a 0 después de 2.
- *Resultado esperado*: secuencia de semáforo controlada por switch.
<details><summary>Pista</summary>

después del switch, haz `fase++; if (fase > 2) fase = 0;` o usa `fase = (fase + 1) % 3;`.

</details>

**Reto 4 — Categorías con else if**: Lee un "valor de temperatura" simulado (un contador que sube de 0 a 40). Si < 15: "Frío" (verde). Si 15–30: "Agradable" (ambos apagados). Si > 30: "Calor" (rojo).
- *Resultado esperado*: los LEDs cambian según el rango del contador.
<details><summary>Pista</summary>

usa `else if` encadenados con los rangos.

</details>

**Reto 5 — Detector de números especiales**: Para cada número del 1 al 20, imprime si es par, impar, múltiplo de 5, o las dos cosas (par Y múltiplo de 5, como el 10 y el 20).
- *Resultado esperado*: "10: par y multiplo de 5".
<details><summary>Pista</summary>

evalúa primero la condición más específica (`&& `) y después las individuales con `else if`.

</details>

### Difícil

**Reto 6 — Código PIN**: Simula un código PIN de 4 dígitos usando el monitor serie. El usuario envía un número. Si coincide con tu PIN secreto (ej. 1234), enciende el LED verde 2 s. Si no, parpadea el rojo 3 veces.
- *Resultado esperado*: solo el PIN correcto enciende el verde.
<details><summary>Pista</summary>

lee con `Serial.readStringUntil('\n')`, convierte con `.toInt()` y compara con `==`.

</details>

**Reto 7 — Lógica compleja**: Crea condiciones donde: si el contador es par Y menor que 10 → rojo. Si es impar Y mayor que 5 → verde. Si es exactamente 10 → ambos. En cualquier otro caso → ambos apagados.
- *Resultado esperado*: combinaciones de LEDs que cambian según múltiples condiciones.
<details><summary>Pista</summary>

evalúa en orden de más específico a menos específico. El caso exacto (`== 10`) debe ir primero.

</details>

---

## Mini test

**1.** ¿Cuál es la diferencia entre `=` y `==`?

a) Son lo mismo  
b) `=` asigna un valor; `==` compara dos valores  
c) `==` asigna; `=` compara  
d) `==` solo funciona con números  

**2.** ¿Qué imprime este código? `int x = 7; if (x > 10) { Serial.print("A"); } else { Serial.print("B"); }`
a) A  
b) B  
c) AB  
d) Nada  

**3.** ¿Qué hace el operador `&&`?

a) Suma dos números  
b) Es verdadero solo si AMBAS condiciones son verdaderas  
c) Es verdadero si AL MENOS UNA condición es verdadera  
d) Invierte una condición  

**4.** ¿Qué ocurre si olvidas `break;` en un `case` del `switch`?

a) Error de compilación  
b) Se ejecutan los casos siguientes hasta encontrar un break o el final del switch  
c) El programa se reinicia  
d) No pasa nada  

**5.** ¿Cuál es el resultado de `10 % 3`?

a) 3  
b) 3.33  
c) 1  
d) 0  

<details><summary>Respuestas</summary>

1. **b**  —  2. **b**  —  3. **b**  —  4. **b**  —  5. **c**

</details>

---

## Siguiente paso

Continúa con la **Lección 04: Bucles (for, while)**. Ahora que sabes tomar decisiones, aprenderás a repetir acciones un número específico de veces sin copiar y pegar código.
