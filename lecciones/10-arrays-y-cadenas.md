# Lección 10: Arrays y cadenas de texto

## Objetivo
Aprender a usar arrays para almacenar listas de datos, recorrerlos con bucles, y manejar cadenas de texto con `String` y arrays de `char`.

---

## Antes de empezar

**Requisitos**: Lecciones 01–05.

**Repaso exprés**:
- Variables: `int x = 5;` guarda un solo valor. ¿Pero qué pasa si necesitas guardar 10 valores?
- Bucle `for`: `for (int i = 0; i < N; i++)` repite N veces. Perfecto para recorrer listas.
- Funciones: agrupan código reutilizable.
- `Serial.println()` muestra datos en el monitor serie.

---

## Concepto

Un **array** es como una fila de casilleros numerados. Cada casillero tiene una posición (índice) y guarda un dato del mismo tipo.

```
Índice:  [0]   [1]   [2]   [3]   [4]
Valor:    23    22    21    19    18
          └─────────────────────────┘
              pines[] (5 elementos)
```

Reglas clave:
- Los índices **empiezan en 0** (no en 1).
- Un array de 5 elementos tiene índices 0, 1, 2, 3, 4.
- Acceder a `array[5]` en un array de 5 elementos es un **error** (fuera de rango).
- Todos los elementos deben ser del mismo tipo.

Para texto, C++ ofrece dos opciones:
- **`String`** (con S mayúscula): objeto de Arduino, fácil de usar, consume más memoria.
- **`char[]`** (array de caracteres): estilo C clásico, más eficiente pero menos cómodo.

---

## Montaje en Wokwi

**Componentes**:
- 1 × ESP32 DevKit V4
- 5 × LED (rojo, verde, azul, amarillo, blanco)
- 5 × Resistencia 220 Ω

**Pines**: GPIO 23, 22, 21, 19, 18.

```json
{
  "version": 1,
  "author": "Curso ESP32",
  "editor": "wokwi",
  "parts": [
    {"type": "board-esp32-devkit-c-v4", "id": "esp", "top": 0, "left": 0, "attrs": {}},
    {"type": "wokwi-resistor", "id": "r1", "top": 200, "left": 170, "attrs": {"value": "220"}},
    {"type": "wokwi-led", "id": "led1", "top": 150, "left": 200, "attrs": {"color": "red"}},
    {"type": "wokwi-resistor", "id": "r2", "top": 200, "left": 250, "attrs": {"value": "220"}},
    {"type": "wokwi-led", "id": "led2", "top": 150, "left": 280, "attrs": {"color": "green"}},
    {"type": "wokwi-resistor", "id": "r3", "top": 200, "left": 330, "attrs": {"value": "220"}},
    {"type": "wokwi-led", "id": "led3", "top": 150, "left": 360, "attrs": {"color": "blue"}},
    {"type": "wokwi-resistor", "id": "r4", "top": 200, "left": 410, "attrs": {"value": "220"}},
    {"type": "wokwi-led", "id": "led4", "top": 150, "left": 440, "attrs": {"color": "yellow"}},
    {"type": "wokwi-resistor", "id": "r5", "top": 200, "left": 490, "attrs": {"value": "220"}},
    {"type": "wokwi-led", "id": "led5", "top": 150, "left": 520, "attrs": {"color": "white"}}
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
    ["led3:C", "esp:GND.1", "black", []],
    ["esp:19", "r4:1", "purple", []],
    ["r4:2", "led4:A", "purple", []],
    ["led4:C", "esp:GND.2", "black", []],
    ["esp:18", "r5:1", "white", []],
    ["r5:2", "led5:A", "white", []],
    ["led5:C", "esp:GND.2", "black", []]
  ]
}
```

---

## Código de ejemplo

```cpp
// Lección 10: Arrays y cadenas de texto
// Controlamos 5 LEDs con un array y mostramos mensajes con String

// Array de pines de los LEDs
const int pines[] = {23, 22, 21, 19, 18};
const int NUM_LEDS = 5;

// Array de nombres (Strings) para cada LED
String nombres[] = {"Rojo", "Verde", "Azul", "Amarillo", "Blanco"};

void setup() {
  Serial.begin(115200);

  // Configurar todos los pines como salida usando un bucle
  for (int i = 0; i < NUM_LEDS; i++) {
    pinMode(pines[i], OUTPUT);
  }

  Serial.println("=== Leccion 10: Arrays ===");

  // --- Recorrer el array e imprimir ---
  for (int i = 0; i < NUM_LEDS; i++) {
    Serial.print("LED ");
    Serial.print(i);
    Serial.print(": ");
    Serial.print(nombres[i]);       // Acceder al String por índice
    Serial.print(" en GPIO ");
    Serial.println(pines[i]);        // Acceder al pin por índice
  }

  // --- String: operaciones comunes ---
  String saludo = "Hola ESP32";
  Serial.print("Texto: ");
  Serial.println(saludo);
  Serial.print("Longitud: ");
  Serial.println(saludo.length());        // Número de caracteres
  Serial.print("Caracter 0: ");
  Serial.println(saludo.charAt(0));       // Primer carácter: 'H'
  Serial.print("Mayusculas: ");
  Serial.println(saludo);

  // Concatenar (unir) Strings
  String mensaje = saludo + " tiene " + String(NUM_LEDS) + " LEDs";
  Serial.println(mensaje);

  // --- char array (estilo C) ---
  char frase[] = "Hola";           // Array de chars, termina en '\0' automáticamente
  Serial.print("char array: ");
  Serial.println(frase);
  Serial.print("Tamano en memoria: ");
  Serial.println(sizeof(frase));   // 5 bytes: 'H','o','l','a','\0'
}

void loop() {
  // Encender LEDs en secuencia usando el array
  for (int i = 0; i < NUM_LEDS; i++) {
    digitalWrite(pines[i], HIGH);
    Serial.println("Encendido: " + nombres[i]);
    delay(300);
    digitalWrite(pines[i], LOW);
  }
  delay(500);
}
```

### Línea por línea

- **`const int pines[] = {23, 22, 21, 19, 18};`**: declara un array de 5 enteros. Los valores van entre `{}` separados por comas.
- **`pines[0]`** es 23, **`pines[4]`** es 18. Los índices van de 0 a N-1.
- **`String nombres[] = {"Rojo", ...}`**: array de objetos String. Cada elemento es un texto.
- **`saludo.length()`**: método del objeto String que devuelve la longitud.
- **`saludo.charAt(0)`**: devuelve el carácter en la posición 0.
- **`String(NUM_LEDS)`**: convierte un entero a String para poder concatenarlo con `+`.
- **`char frase[] = "Hola"`**: array de caracteres estilo C. Ocupa 5 bytes (4 letras + carácter nulo `\0`).
- **`sizeof(frase)`**: devuelve el tamaño en bytes del array en memoria.

---

## Errores típicos

### 1. Acceder fuera de rango
**Error**: `pines[5]` cuando el array tiene 5 elementos (índices 0–4).
**Síntoma**: lee basura de memoria. Puede causar crashes o comportamiento impredecible. C++ no avisa.
**Solución**: siempre usa `i < NUM_LEDS` (nunca `<=`). Recuerda: N elementos = índices 0 a N-1.

### 2. Confundir String con char[]
**Error**: mezclar operaciones de String con char arrays. Ej: `char nombre[] = "Hola"; nombre.length();`
**Síntoma**: error de compilación. Los char arrays no tienen métodos como `.length()`.
**Solución**: si usas `char[]`, usa funciones de C como `strlen(nombre)`. Si usas `String`, usa métodos como `.length()`.

### 3. Usar demasiados Strings en ESP32
**Error**: concatenar muchos Strings en bucle sin parar.
**Síntoma**: el ESP32 se reinicia por falta de memoria (fragmentación del heap).
**Solución**: para texto simple usa `Serial.print()` encadenado. Reserva `String` para cuando realmente necesites manipular texto.

---

## Retos

### Fácil

**Reto 1 — Secuencia inversa**: Haz que los LEDs se enciendan de derecha a izquierda (del último al primero del array).
- *Resultado esperado*: secuencia blanco → amarillo → azul → verde → rojo.
<details><summary>Pista</summary>

invierte el for: `for (int i = NUM_LEDS - 1; i >= 0; i--)`.

</details>

**Reto 2 — Contar vocales**: Pide un texto por Serial. Cuenta cuántas vocales tiene y muestra el resultado.
- *Resultado esperado*: "Hola mundo" → "Vocales: 4".
<details><summary>Pista</summary>

recorre el String con un for y `texto.charAt(i)`. Compara con 'a', 'e', 'i', 'o', 'u' (y mayúsculas).

</details>

### Medio

**Reto 3 — Patrón personalizado**: Crea un array de patrones: `bool patron[][5]` donde cada fila indica qué LEDs encender. Recorre los patrones en secuencia.
- *Resultado esperado*: los LEDs siguen patrones predefinidos (ej: solo pares, solo impares, todos, ninguno).
<details><summary>Pista</summary>

`bool patron[4][5] = {{1,0,1,0,1}, {0,1,0,1,0}, {1,1,1,1,1}, {0,0,0,0,0}};`

</details>

**Reto 4 — Array de lecturas**: Lee el potenciómetro (GPIO 34) 10 veces, guarda los valores en un array `int lecturas[10]`, y calcula el promedio.
- *Resultado esperado*: "Lecturas: 2000, 2010, ... Promedio: 2005".
<details><summary>Pista</summary>

usa un bucle for para llenar el array, otro para sumarlo, y divide la suma entre 10.

</details>

**Reto 5 — Texto al revés**: Pide un texto por Serial y muéstralo al revés.
- *Resultado esperado*: "Hola" → "aloH".
<details><summary>Pista</summary>

recorre el String con un for desde `length()-1` hasta 0 e imprime cada carácter.

</details>

### Difícil

**Reto 6 — Ordenar array**: Crea un array de 8 números desordenados. Ordénalos de menor a mayor usando el algoritmo burbuja (bubble sort) y muestra el resultado.
- *Resultado esperado*: "[9,3,7,1,5,8,2,4]" → "[1,2,3,4,5,7,8,9]".
<details><summary>Pista</summary>

dos bucles anidados. Si `arr[j] > arr[j+1]`, intercámbialos usando una variable temporal.

</details>

**Reto 7 — Cifrado César**: Pide un texto y un número de desplazamiento. Cifra el texto sumando ese número a cada letra. Descifra restándolo.
- *Resultado esperado*: "Hola" con desplazamiento 3 → "Krod".
<details><summary>Pista</summary>

cada `char` es un número ASCII. Puedes sumarle un entero: `char c = 'A' + 3;` da `'D'`.

</details>

---

## Mini test

**1.** ¿Cuál es el índice del primer elemento de un array en C++?

a) 1  
b) 0  
c) -1  
d) Depende del tipo  

**2.** Si `int arr[] = {10, 20, 30, 40};`, ¿qué valor tiene `arr[2]`?

a) 20  
b) 30  
c) 40  
d) Error  

**3.** ¿Qué devuelve `"Hola".length()` en un String?

a) 5  
b) 4  
c) 3  
d) Error  

**4.** ¿Cuál es la diferencia entre `String` y `char[]`?

a) Son lo mismo  
b) `String` es un objeto con métodos; `char[]` es un array simple de caracteres  
c) `char[]` no existe en Arduino  
d) `String` es más rápido  

**5.** ¿Qué ocurre si accedes a `arr[10]` en un array de 5 elementos?

a) Devuelve 0  
b) Error de compilación  
c) Comportamiento indefinido (lee basura de memoria, posible crash)  
d) Devuelve el último elemento  

<details><summary>Respuestas</summary>

1. **b**  —  2. **b**  —  3. **b**  —  4. **b**  —  5. **c**

</details>

---

## Siguiente paso

Continúa con la **Lección 11: Temporización con millis()**. Los arrays que aprendiste aquí serán útiles para gestionar múltiples temporizadores y estados.
