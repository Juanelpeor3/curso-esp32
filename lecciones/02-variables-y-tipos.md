# Lección 02: Variables, tipos de datos y constantes

## Objetivo
Aprender qué es una variable, conocer los tipos de datos básicos de C++ (`int`, `float`, `bool`, `char`, `byte`), y usar `const` y `#define` para valores que no cambian.

---

## Antes de empezar

**Requisitos**: Lección 01.

**Repaso exprés**:
- `setup()` se ejecuta una vez al encender; `loop()` se repite infinitamente.
- `pinMode(pin, OUTPUT)` configura un pin como salida.
- `digitalWrite(pin, HIGH/LOW)` enciende o apaga un pin.
- `delay(ms)` pausa el programa los milisegundos indicados.
- El ESP32 opera a 3,3 V.

---

## Concepto

Imagina una caja con una etiqueta. Dentro puedes guardar algo (un número, un texto, un sí/no). La **etiqueta** es el nombre de la variable y el **contenido** es su valor.

```
 ┌─────────┐
 │   42    │   ← valor
 └─────────┘
   edad        ← nombre
```

En C++, antes de usar una caja, debes decir **qué tipo de cosas vas a guardar** (números enteros, decimales, texto...). Eso es el **tipo de dato**.

### Tipos básicos

| Tipo              | Qué guarda                  | Ejemplo             | Rango en ESP32            |
|-------------------|-----------------------------|----------------------|---------------------------|
| `int`             | Número entero               | `int edad = 25;`     | −2.147M a +2.147M (32 bits)|
| `float`           | Número con decimales        | `float temp = 23.5;` | ±3,4 × 10³⁸ (poca precisión)|
| `bool`            | Verdadero o falso           | `bool activo = true;`| `true` o `false`          |
| `char`            | Un solo carácter            | `char letra = 'A';`  | Un carácter ASCII         |
| `byte`            | Entero pequeño (0–255)      | `byte brillo = 200;` | 0 a 255                   |
| `unsigned long`   | Entero grande sin signo     | Para `millis()`       | 0 a 4.294.967.295        |

> **ESP32 vs Arduino Uno**: en ESP32, `int` ocupa **32 bits** (rango enorme). En Arduino Uno, `int` ocupa solo 16 bits (−32.768 a 32.767). Cuidado si portas código.

### Constantes

Cuando un valor **nunca va a cambiar** (como el número de un pin), márcalo como constante:

- **`const int PIN_LED = 23;`** — preferido. El compilador verifica el tipo.
- **`#define PIN_LED 23`** — alternativa. Reemplaza texto antes de compilar (sin tipo, sin punto y coma).

---

## Montaje en Wokwi

Mismo circuito que la Lección 01: LED en GPIO 23 con resistencia de 220 Ω.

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
// Lección 02: Variables y tipos de datos
// Usamos variables para controlar el parpadeo de un LED

const int PIN_LED = 23;          // Constante: pin del LED (no cambia)
int tiempoEncendido = 1000;      // Variable: ms que el LED está encendido
int tiempoApagado = 500;         // Variable: ms que el LED está apagado
int contador = 0;                // Variable: cuenta los parpadeos
bool ledActivo = true;           // Variable booleana: ¿está encendido?

void setup() {
  Serial.begin(115200);          // Iniciar monitor serie (lo veremos a fondo en lección 07)
  pinMode(PIN_LED, OUTPUT);

  Serial.println("=== Leccion 02: Variables ===");

  // Mostrar el tamaño de los tipos en ESP32
  Serial.print("Tamano de int: ");
  Serial.print(sizeof(int));       // sizeof() devuelve bytes que ocupa un tipo
  Serial.println(" bytes");

  Serial.print("Tamano de float: ");
  Serial.print(sizeof(float));
  Serial.println(" bytes");
}

void loop() {
  // Encender
  digitalWrite(PIN_LED, HIGH);
  delay(tiempoEncendido);

  // Apagar
  digitalWrite(PIN_LED, LOW);
  delay(tiempoApagado);

  // Incrementar contador
  contador = contador + 1;    // También se puede escribir: contador++;

  // Mostrar estado
  Serial.print("Parpadeo #");
  Serial.print(contador);
  Serial.print(" | Encendido: ");
  Serial.print(tiempoEncendido);
  Serial.print(" ms | Apagado: ");
  Serial.print(tiempoApagado);
  Serial.println(" ms");

  // Cada 5 parpadeos, acelerar
  if (contador % 5 == 0) {       // % es módulo: da el resto de la división
    tiempoEncendido = tiempoEncendido - 100;
    tiempoApagado = tiempoApagado - 50;

    // Evitar que baje de 100 ms
    if (tiempoEncendido < 100) {
      tiempoEncendido = 100;
    }
    if (tiempoApagado < 100) {
      tiempoApagado = 100;
    }

    Serial.println(">> Acelerando!");
  }
}
```

### Línea por línea

- **`const int PIN_LED = 23;`**: constante entera. Si intentas cambiarla después (`PIN_LED = 5;`), el compilador da error. Eso es bueno: previene errores.
- **`int tiempoEncendido = 1000;`**: variable entera, inicializada en 1000. Puedes cambiar su valor más adelante.
- **`bool ledActivo = true;`**: variable booleana. Solo puede ser `true` (verdadero) o `false` (falso).
- **`Serial.begin(115200)`**: inicia la comunicación serie a 115200 baudios. Es la velocidad estándar del ESP32.
- **`sizeof(int)`**: operador que devuelve cuántos bytes ocupa un tipo. En ESP32, `int` = 4 bytes (32 bits).
- **`contador = contador + 1`**: suma 1 al valor actual. La forma abreviada es `contador++` (incremento).
- **`contador % 5 == 0`**: el operador `%` (módulo) da el resto de dividir. Si el resto es 0, `contador` es múltiplo de 5.

---

## Errores típicos

### 1. Usar una variable sin declararla
**Error**: escribir `miVariable = 10;` sin haber puesto `int miVariable;` antes.
**Síntoma**: error de compilación `'miVariable' was not declared in this scope`.
**Solución**: siempre declara la variable con su tipo antes de usarla: `int miVariable = 10;`.

### 2. Confundir `int` y `float`
**Error**: guardar `3.14` en un `int`.
**Síntoma**: la parte decimal se pierde silenciosamente. `int x = 3.14;` guarda `3`.
**Solución**: si necesitas decimales, usa `float`: `float x = 3.14;`.

### 3. Intentar cambiar una constante
**Error**: declarar `const int PIN = 23;` y luego escribir `PIN = 5;`.
**Síntoma**: error de compilación `assignment of read-only variable`.
**Solución**: si necesitas cambiar el valor, no uses `const`. Si no debe cambiar, déjalo como constante (eso es correcto).

---

## Retos

### Fácil

**Reto 1 — Cambiar tiempos**: Modifica las variables para que el LED esté encendido 2 segundos y apagado 0,5 segundos.
- *Resultado esperado*: parpadeo asimétrico (más tiempo encendido).
<details><summary>Pista</summary>

cambia los valores de `tiempoEncendido` y `tiempoApagado` al declararlos.

</details>

**Reto 2 — Variable byte**: Cambia el tipo de `contador` a `byte`. ¿Qué pasa cuando llega a 255?
- *Resultado esperado*: el contador vuelve a 0 al pasar de 255 (overflow).
<details><summary>Pista</summary>

`byte` solo guarda 0–255. Al sumar 1 a 255, vuelve a 0 automáticamente.

</details>

### Medio

**Reto 3 — Aceleración y desaceleración**: Haz que el LED empiece lento, acelere hasta 100 ms, y luego desacelere hasta volver a 1000 ms. Repite el ciclo.
- *Resultado esperado*: efecto de parpadeo que va rápido y luego lento, como una respiración.
<details><summary>Pista</summary>

usa una variable `int paso = -100;` que reste. Cuando llegue al mínimo, cambia `paso` a `+100`.

</details>

**Reto 4 — Variables float para voltaje**: Calcula y muestra por Serial el voltaje que representa un valor ADC. Si `valorADC = 2048` y el máximo es 4095 a 3,3 V, ¿cuánto voltaje es? Usa `float`.
- *Resultado esperado*: muestra "Voltaje: 1.65 V" en el monitor serie.
<details><summary>Pista</summary>

`float voltaje = valorADC * 3.3 / 4095.0;`. El `.0` fuerza cálculo decimal.

</details>

**Reto 5 — Nombre con char**: Declara un array de `char` con tu nombre: `char nombre[] = "Juan";`. Muéstralo por Serial con `Serial.println(nombre);`.
- *Resultado esperado*: tu nombre aparece en el monitor serie.
<details><summary>Pista</summary>

los arrays de `char` se declaran con `[]` y se inicializan con comillas dobles.

</details>

### Difícil

**Reto 6 — Desbordamiento controlado**: Declara `unsigned long inicio = millis();`. En el loop, calcula cuántos milisegundos han pasado: `unsigned long transcurrido = millis() - inicio;`. Muéstralo cada segundo. ¿Cuándo se desbordaría esta variable?
- *Resultado esperado*: un cronómetro que sube desde 0. Se desbordaría tras ~49,7 días.
<details><summary>Pista</summary>

`unsigned long` puede guardar hasta 4.294.967.295 ms ≈ 49,7 días.

</details>

**Reto 7 — Multi-tipo**: Crea un programa que declare al menos una variable de cada tipo (`int`, `float`, `bool`, `char`, `byte`, `unsigned long`). Muestra todas por Serial con una descripción.
- *Resultado esperado*: "Entero: 42, Decimal: 3.14, Booleano: 1, Caracter: A, Byte: 200, ULong: 1000000".
<details><summary>Pista</summary>

`Serial.print()` acepta todos estos tipos directamente. `bool` se imprime como 1 (true) o 0 (false).

</details>

---

## Mini test

**1.** ¿Qué tipo de dato usarías para guardar la temperatura 23,5 °C?

a) `int`  
b) `bool`  
c) `byte`  
d) `float`  

**2.** ¿Cuántos bytes ocupa un `int` en ESP32?

a) 1 byte  
b) 2 bytes (como Arduino Uno)  
c) 4 bytes  
d) 8 bytes  

**3.** ¿Qué hace `contador++`?

a) Multiplica por 2  
b) Reinicia a 0  
c) Suma 1 al valor actual de `contador`  
d) Resta 1  

**4.** ¿Cuál es la diferencia principal entre `const int X = 5;` y `#define X 5`?

a) No hay diferencia  
b) `const` tiene tipo y es verificado por el compilador; `#define` es reemplazo de texto  
c) `#define` es más seguro  
d) `const` no funciona en ESP32  

**5.** ¿Qué ocurre si guardas 3.7 en una variable `int`?

a) Se guarda 3.7 correctamente  
b) Se guarda 3 (se pierde la parte decimal sin aviso)  
c) Error de compilación  
d) Se redondea a 4  

<details><summary>Respuestas</summary>

1. **d**  —  2. **c**  —  3. **c**  —  4. **b**  —  5. **b**

</details>

---

## Siguiente paso

Continúa con la **Lección 03: Condicionales y operadores**. Ahora que sabes guardar datos en variables, aprenderás a tomar decisiones con `if/else` según el valor de esas variables.
