# Lección 05: Funciones propias

## Objetivo
Aprender a crear tus propias funciones para organizar el código, evitar repeticiones y hacer programas más fáciles de leer y mantener.

---

## Antes de empezar

**Requisitos**: Lecciones 01–04.

**Repaso exprés**:
- `setup()` se ejecuta una vez; `loop()` se repite infinitamente.
- `pinMode(pin, OUTPUT)` configura un pin como salida; `digitalWrite(pin, HIGH/LOW)` lo enciende/apaga.
- Las variables guardan datos: `int`, `float`, `bool`, `char`, etc.
- `if/else` permite tomar decisiones según condiciones.
- `for` y `while` repiten bloques de código un número determinado de veces o mientras se cumpla una condición.

---

## Concepto

Imagina que cocinas. Cada vez que haces una tortilla sigues los mismos pasos: batir huevos, calentar sartén, verter mezcla, dar la vuelta. Si tuvieras que escribir esos pasos cada vez que alguien te pide una tortilla, sería agotador. En su lugar, creas una **receta** llamada `hacerTortilla()` y solo la invocas cuando la necesitas.

Una **función** es exactamente eso: un bloque de código con nombre que puedes llamar cuantas veces quieras. Ventajas:
- **Evitas copiar y pegar** el mismo código.
- **Organizas** el programa en partes pequeñas y claras.
- **Facilitas la depuración**: si algo falla, sabes en qué función buscar.

Las funciones pueden:
- No devolver nada (`void`): solo hacen algo (encender un LED).
- Devolver un valor (`int`, `float`, etc.): calculan algo y te dan el resultado.
- Recibir **parámetros**: datos que les pasas para que trabajen con ellos.

---

## Montaje en Wokwi

**Componentes**:
- 1 × ESP32 DevKit V4
- 3 × LED (rojo, verde, azul)
- 3 × Resistencia 220 Ω

**Pines**: GPIO 23 (LED rojo), GPIO 22 (LED verde), GPIO 21 (LED azul). Todos son pines seguros para salida.

```json
{
  "version": 1,
  "author": "Curso ESP32",
  "editor": "wokwi",
  "parts": [
    {"type": "board-esp32-devkit-c-v4", "id": "esp", "top": 0, "left": 0, "attrs": {}},
    {"type": "wokwi-resistor", "id": "r1", "top": 180, "left": 200, "attrs": {"value": "220"}},
    {"type": "wokwi-led", "id": "led1", "top": 130, "left": 230, "attrs": {"color": "red"}},
    {"type": "wokwi-resistor", "id": "r2", "top": 180, "left": 300, "attrs": {"value": "220"}},
    {"type": "wokwi-led", "id": "led2", "top": 130, "left": 330, "attrs": {"color": "green"}},
    {"type": "wokwi-resistor", "id": "r3", "top": 180, "left": 400, "attrs": {"value": "220"}},
    {"type": "wokwi-led", "id": "led3", "top": 130, "left": 430, "attrs": {"color": "blue"}}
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
    ["led3:C", "esp:GND.2", "black", []]
  ]
}
```

---

## Código de ejemplo

```cpp
// Lección 05: Funciones propias
// Creamos funciones para organizar el control de 3 LEDs

const int PIN_ROJO  = 23;
const int PIN_VERDE = 22;
const int PIN_AZUL  = 21;

// --- Declaración de funciones (prototipos) ---
// Le decimos al compilador que estas funciones existen.
// Se ponen antes de setup() para que el compilador las conozca.
void encenderLed(int pin);
void apagarLed(int pin);
void parpadear(int pin, int veces, int tiempoMs);
int sumar(int a, int b);

void setup() {
  Serial.begin(115200);

  pinMode(PIN_ROJO, OUTPUT);
  pinMode(PIN_VERDE, OUTPUT);
  pinMode(PIN_AZUL, OUTPUT);

  // Ejemplo de función que devuelve un valor
  int resultado = sumar(3, 7);
  Serial.print("3 + 7 = ");
  Serial.println(resultado);
}

void loop() {
  // Llamamos a nuestras funciones en lugar de repetir código
  encenderLed(PIN_ROJO);
  delay(500);
  apagarLed(PIN_ROJO);

  parpadear(PIN_VERDE, 3, 200);  // Parpadea 3 veces, 200 ms cada vez

  parpadear(PIN_AZUL, 5, 100);   // Parpadea 5 veces, 100 ms cada vez

  delay(1000);
}

// --- Definición de funciones ---

// Función void (no devuelve nada) con un parámetro
void encenderLed(int pin) {
  digitalWrite(pin, HIGH);
}

// Otra función void con un parámetro
void apagarLed(int pin) {
  digitalWrite(pin, LOW);
}

// Función void con tres parámetros
void parpadear(int pin, int veces, int tiempoMs) {
  for (int i = 0; i < veces; i++) {
    digitalWrite(pin, HIGH);
    delay(tiempoMs);
    digitalWrite(pin, LOW);
    delay(tiempoMs);
  }
}

// Función que devuelve un int
int sumar(int a, int b) {
  return a + b;  // return envía el resultado de vuelta
}
```

### Línea por línea

- **Prototipos** (`void encenderLed(int pin);`): le dicen al compilador "esta función existe y tiene esta forma". Van antes de `setup()`. Sin ellos, si llamas a una función antes de definirla, puede dar error.
- **`void`**: significa que la función no devuelve ningún valor. Solo hace algo.
- **Parámetros** (`int pin`): son variables que la función recibe al ser llamada. Cuando escribes `encenderLed(PIN_ROJO)`, el valor de `PIN_ROJO` (23) se copia en `pin`.
- **`return`**: en `sumar()`, devuelve el resultado. La función termina aquí. El tipo antes del nombre (`int sumar`) indica qué tipo de dato devuelve.
- **Llamar a una función**: se escribe su nombre seguido de paréntesis con los argumentos: `parpadear(PIN_VERDE, 3, 200)`.

---

## Errores típicos

### 1. Olvidar el tipo de retorno
**Error**: escribir `parpadear(...)` sin `void` delante al definirla.
**Síntoma**: el compilador dice `error: expected type-specifier` o similar.
**Solución**: toda función necesita un tipo de retorno. Si no devuelve nada, usa `void`.

### 2. No poner `return` en funciones que devuelven valor
**Error**: declarar `int sumar(int a, int b)` pero no poner `return`.
**Síntoma**: advertencia `control reaches end of non-void function`. La función devuelve basura.
**Solución**: toda función no-void debe tener un `return` con un valor del tipo correcto.

### 3. Llamar a la función sin paréntesis
**Error**: escribir `encenderLed;` en vez de `encenderLed(PIN_ROJO);`.
**Síntoma**: no pasa nada. El compilador lo trata como una referencia a la función, no como una llamada.
**Solución**: siempre usa paréntesis al llamar, aunque no tenga parámetros: `miFuncion()`.

---

## Retos

### Fácil

**Reto 1 — Apagar todos**: Crea una función `apagarTodos()` que apague los 3 LEDs de una sola llamada. Úsala al inicio de cada ciclo del `loop()`.
- *Resultado esperado*: los 3 LEDs se apagan antes de cada secuencia.
<details><summary>Pista</summary>

dentro de `apagarTodos()` llama a `apagarLed()` tres veces, una por cada pin.

</details>

**Reto 2 — Encender todos**: Crea una función `encenderTodos()` que encienda los 3 LEDs a la vez. Haz que se enciendan 1 segundo y se apaguen 1 segundo en bucle.
- *Resultado esperado*: los 3 LEDs parpadean al unísono.
<details><summary>Pista</summary>

es simétrica a `apagarTodos()`, solo cambia HIGH por LOW.

</details>

### Medio

**Reto 3 — Semáforo**: Crea una función `semaforo()` que encienda rojo 3 s, verde 2 s y azul (simulando ámbar) 1 s, en secuencia. Llámala desde `loop()`.
- *Resultado esperado*: secuencia de semáforo continua.
<details><summary>Pista</summary>

dentro de la función, usa `encenderLed`, `delay` y `apagarLed` para cada color.

</details>

**Reto 4 — Parpadeo configurable con retorno**: Crea una función `int parpadearContando(int pin, int veces, int tiempoMs)` que parpadee y devuelva el tiempo total que tardó (en milisegundos). Imprime ese tiempo por el monitor serie.
- *Resultado esperado*: en el monitor serie aparece algo como `"Tiempo total: 1200 ms"`.
<details><summary>Pista</summary>

el tiempo total es `veces * tiempoMs * 2` (encendido + apagado por cada vez).

</details>

**Reto 5 — Función con decisión**: Crea una función `void brillar(int pin, int intensidad)` donde `intensidad` sea 1, 2 o 3. Si es 1, parpadea lento (1000 ms). Si es 2, medio (500 ms). Si es 3, rápido (100 ms). Usa `if/else` dentro.
- *Resultado esperado*: el LED parpadea a distinta velocidad según el parámetro.
<details><summary>Pista</summary>

usa una variable `tiempoMs` que toma un valor diferente según `intensidad`, y luego un solo bloque de parpadeo.

</details>

### Difícil

**Reto 6 — Secuencia Knight Rider con función**: Crea una función `void knightRider(int tiempoMs)` que encienda los LEDs en secuencia ida y vuelta (rojo→verde→azul→verde→rojo). El parámetro controla la velocidad.
- *Resultado esperado*: efecto de luz que va y viene, como el coche fantástico.
<details><summary>Pista</summary>

usa un array con los pines y dos bucles `for` (uno de ida, otro de vuelta).

</details>

**Reto 7 — Código Morse**: Crea funciones `punto(int pin)` y `raya(int pin)` que enciendan el LED por tiempos distintos (200 ms y 600 ms). Luego crea una función `SOS(int pin)` que haga la secuencia S-O-S (···  −−−  ···).
- *Resultado esperado*: el LED transmite SOS en Morse.
<details><summary>Pista</summary>

entre letras deja una pausa de 400 ms. Entre punto/raya, 200 ms.

</details>

---

## Mini test

**1.** ¿Qué significa `void` delante de una función?

a) Que la función es vacía y no hace nada  
b) Que la función no devuelve ningún valor  
c) Que la función no recibe parámetros  
d) Que la función es opcional  

**2.** ¿Cuál es la forma correcta de llamar a una función `encender` que recibe un entero?

a) `encender 23;`  
b) `encender[23];`  
c) `encender(23);`  
d) `void encender(23);`  

**3.** Si una función es `float calcular(int x)`, ¿qué tipo de dato devuelve?

a) `int`  
b) `void`  
c) `float`  
d) `bool`  

**4.** ¿Qué es un prototipo de función?

a) La primera vez que llamas a la función  
b) Una declaración anticipada que indica el nombre, parámetros y tipo de retorno  
c) Un comentario que explica la función  
d) El cuerpo de la función  

**5.** ¿Qué ocurre si llamas `miFuncion;` sin paréntesis?

a) Se ejecuta normalmente  
b) Error de compilación siempre  
c) No se ejecuta; el compilador lo interpreta como referencia, no llamada  
d) Se ejecuta pero sin parámetros  

<details><summary>Respuestas</summary>

1. **b**  —  2. **c**  —  3. **c**  —  4. **b**  —  5. **c**

</details>

---

## Siguiente paso

Continúa con la **Lección 06: Entradas digitales**. Ahora que sabes crear funciones, podrás encapsular la lectura de botones y el antirrebote en funciones limpias y reutilizables.