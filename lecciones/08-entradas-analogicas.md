# Lección 08: Entradas analógicas (ADC)

## Objetivo
Aprender a leer valores analógicos con el ADC del ESP32, conectar un potenciómetro y convertir las lecturas a unidades útiles con `map()`.

---

## Antes de empezar

**Requisitos**: Lecciones 01–07.

**Repaso exprés**:
- `digitalRead()` lee HIGH o LOW (dos estados). Pero muchos sensores dan valores intermedios (temperatura, luz, posición).
- El ESP32 opera a 3,3 V. Las variables `int` y `float` guardan números enteros y decimales.
- `Serial.print()` / `Serial.println()` envían datos al monitor serie a 115200 baudios.
- Las funciones organizan código reutilizable.
- `for` repite un bloque un número fijo de veces.

---

## Concepto

Una entrada digital es como un interruptor: solo puede estar ON u OFF. Una entrada **analógica** es como un grifo: puede estar cerrado, abierto a tope o en cualquier punto intermedio.

El **ADC** (Conversor Analógico-Digital) del ESP32 mide el voltaje en un pin y lo convierte en un número:
- **0 V** → valor 0
- **3,3 V** → valor 4095
- **1,65 V** (la mitad) → valor ~2048

El ESP32 tiene un ADC de **12 bits** (2¹² = 4096 niveles: 0–4095). Arduino Uno tiene 10 bits (0–1023). Más bits = más precisión.

**Canales ADC del ESP32**:
- **ADC1** (GPIO 32–39): siempre disponibles. Úsalos por defecto.
- **ADC2** (GPIO 0, 2, 4, 12–15, 25–27): **NO funcionan cuando el WiFi está activo**. Evítalos si tu proyecto usa WiFi.

Un **potenciómetro** es una resistencia variable con tres patas: una a 3,3 V, otra a GND y la del medio (cursor) da un voltaje proporcional a su posición. Es el sensor analógico más simple para practicar.

---

## Montaje en Wokwi

**Componentes**:
- 1 × ESP32 DevKit V4
- 1 × Potenciómetro
- 1 × LED rojo + resistencia 220 Ω

**Pines**: GPIO 34 (potenciómetro — pin solo de entrada, perfecto para ADC1), GPIO 23 (LED).

> **¿Por qué GPIO 34?** Es un pin de solo entrada (no sirve como salida), pertenece a ADC1 (funciona siempre) y no tiene pullup interno (no molesta a la lectura analógica). Ideal para sensores.

```json
{
  "version": 1,
  "author": "Curso ESP32",
  "editor": "wokwi",
  "parts": [
    {"type": "board-esp32-devkit-c-v4", "id": "esp", "top": 0, "left": 0, "attrs": {}},
    {"type": "wokwi-potentiometer", "id": "pot1", "top": 200, "left": 100, "attrs": {}},
    {"type": "wokwi-resistor", "id": "r1", "top": 180, "left": 320, "attrs": {"value": "220"}},
    {"type": "wokwi-led", "id": "led1", "top": 130, "left": 350, "attrs": {"color": "red"}}
  ],
  "connections": [
    ["pot1:VCC", "esp:3V3", "red", []],
    ["pot1:GND", "esp:GND.1", "black", []],
    ["pot1:SIG", "esp:34", "green", []],
    ["esp:23", "r1:1", "orange", []],
    ["r1:2", "led1:A", "orange", []],
    ["led1:C", "esp:GND.2", "black", []]
  ]
}
```

---

## Código de ejemplo

```cpp
// Lección 08: Entradas analógicas con potenciómetro
// Gira el potenciómetro para ver el valor en el monitor serie
// El LED se enciende cuando el valor supera la mitad

const int PIN_POT = 34;   // Potenciómetro en GPIO 34 (ADC1, solo entrada)
const int PIN_LED = 23;   // LED en GPIO 23
const int UMBRAL  = 2048; // Mitad del rango (4095 / 2)

void setup() {
  Serial.begin(115200);
  // GPIO 34 es solo entrada, no necesita pinMode para analogRead
  // Pero es buena práctica declararlo:
  pinMode(PIN_POT, INPUT);
  pinMode(PIN_LED, OUTPUT);

  Serial.println("=== Lectura Analogica ===");
  Serial.println("Gira el potenciometro...");
}

void loop() {
  // Leer el valor analógico (0–4095 en ESP32)
  int valorCrudo = analogRead(PIN_POT);

  // Convertir a voltaje real (regla de tres)
  float voltaje = valorCrudo * (3.3 / 4095.0);

  // Mapear el valor a un porcentaje (0–100)
  int porcentaje = map(valorCrudo, 0, 4095, 0, 100);

  // Mostrar en el monitor serie
  Serial.print("ADC: ");
  Serial.print(valorCrudo);
  Serial.print("  |  Voltaje: ");
  Serial.print(voltaje, 2);  // 2 decimales
  Serial.print(" V  |  ");
  Serial.print(porcentaje);
  Serial.println("%");

  // Encender LED si supera el umbral
  if (valorCrudo > UMBRAL) {
    digitalWrite(PIN_LED, HIGH);
  } else {
    digitalWrite(PIN_LED, LOW);
  }

  delay(200);  // Leer 5 veces por segundo (evita saturar el monitor)
}
```

### Línea por línea

- **`analogRead(PIN_POT)`**: lee el voltaje en el pin y devuelve un valor entre 0 y 4095 (12 bits en ESP32). En Arduino Uno sería 0–1023 (10 bits).
- **Conversión a voltaje**: `valorCrudo * (3.3 / 4095.0)`. Regla de tres: si 4095 = 3,3 V, entonces `valorCrudo` = `valorCrudo × 3,3 / 4095` V. El `.0` es importante para que la división sea decimal (float), no entera.
- **`map(valor, min_origen, max_origen, min_destino, max_destino)`**: función de Arduino que reescala un rango a otro. Aquí convierte 0–4095 a 0–100. Funciona solo con enteros.
- **`Serial.print(voltaje, 2)`**: muestra el float con 2 decimales.
- **`delay(200)`**: sin esta pausa, el monitor serie se llenaría de datos demasiado rápido.

> **Diferencia ESP32 vs Arduino Uno**: el ADC del ESP32 NO es perfectamente lineal en los extremos (cerca de 0 V y 3,3 V). En proyectos de precisión se usa calibración, pero para aprender no importa.

---

## Errores típicos

### 1. Usar un pin ADC2 con WiFi activo
**Error**: leer `analogRead()` de GPIO 25 (ADC2) mientras WiFi está conectado.
**Síntoma**: siempre devuelve 0 o valores sin sentido.
**Solución**: si usas WiFi, lee SOLO de pines ADC1 (GPIO 32–39). Regla fácil: usa siempre GPIO 34–39 para sensores analógicos.

### 2. Esperar rango 0–1023 (como Arduino Uno)
**Error**: usar `map(valorCrudo, 0, 1023, ...)` pensando que el máximo es 1023.
**Síntoma**: los valores mapeados se saturan mucho antes de girar el potenciómetro al máximo.
**Solución**: el ESP32 tiene ADC de 12 bits, así que el rango es 0–4095. Usa siempre 4095 como máximo.

### 3. División entera en la conversión a voltaje
**Error**: escribir `valorCrudo * (3.3 / 4095)` sin `.0`.
**Síntoma**: en algunos compiladores, `3.3 / 4095` puede dar 0 si se interpreta como entero.
**Solución**: escribe `3.3 / 4095.0` o almacena en un `float` explícitamente. En Arduino IDE suele funcionar bien con `3.3`, pero es buena práctica añadir el `.0`.

---

## Retos

### Fácil

**Reto 1 — Solo voltaje**: Modifica el código para que muestre SOLO el voltaje (sin el valor crudo ni el porcentaje). Formato: "Voltaje: 1.65 V".
- *Resultado esperado*: una lectura limpia de voltaje en cada línea.
<details><summary>Pista</summary>

elimina los `Serial.print` del valor crudo y porcentaje, deja solo el de voltaje.

</details>

**Reto 2 — Barra de progreso**: Muestra el porcentaje con una barra visual en el monitor serie. Ejemplo: `[#####     ] 50%`. Usa 10 caracteres para la barra.
- *Resultado esperado*: una barra que se llena al girar el potenciómetro.
<details><summary>Pista</summary>

calcula cuántos `#` mostrar: `int bloques = porcentaje / 10;`. Usa un `for` para imprimir `#` y otro para los espacios.

</details>

### Medio

**Reto 3 — Umbral configurable por serie**: El usuario escribe un número (0–100) por el monitor serie para ajustar el umbral del LED. El potenciómetro decide si el LED se enciende según ese umbral.
- *Resultado esperado*: escribes "75" y el LED solo se enciende cuando el potenciómetro supera el 75%.
<details><summary>Pista</summary>

convierte el porcentaje del umbral a valor ADC: `umbralADC = map(umbralPorcentaje, 0, 100, 0, 4095)`.

</details>

**Reto 4 — Lectura suavizada**: Lee el ADC 10 veces, calcula el promedio y muestra ese valor. Esto reduce el ruido.
- *Resultado esperado*: valores más estables que con una sola lectura.
<details><summary>Pista</summary>

usa un bucle `for` que sume 10 lecturas en una variable `long`, luego divide entre 10.

</details>

**Reto 5 — Sensor de luz simulado**: Usa el potenciómetro para simular un sensor de luz. Muestra: "Oscuro" (0–30%), "Normal" (31–70%), "Brillante" (71–100%).
- *Resultado esperado*: el texto cambia al girar el potenciómetro.
<details><summary>Pista</summary>

usa `if/else if/else` con el porcentaje.

</details>

### Difícil

**Reto 6 — Detector de máximo y mínimo**: El programa recuerda el valor más alto y más bajo leídos desde el arranque. Los muestra continuamente junto con el valor actual.
- *Resultado esperado*: "Actual: 2100 | Min: 50 | Max: 3900".
<details><summary>Pista</summary>

inicializa `valorMin = 4095` y `valorMax = 0`. En cada lectura, actualiza si el valor actual es mayor o menor.

</details>

**Reto 7 — Termómetro falso con 3 LEDs**: Añade 2 LEDs más (GPIO 22, GPIO 21). El potenciómetro simula temperatura: 0–33% enciende solo LED azul (frío), 34–66% solo LED verde (templado), 67–100% solo LED rojo (caliente).
- *Resultado esperado*: al girar el potenciómetro, se enciende un LED diferente según el "rango de temperatura".
<details><summary>Pista</summary>

apaga todos los LEDs al inicio de cada ciclo, luego enciende solo el que corresponda según el porcentaje.

</details>

---

## Mini test

**1.** ¿Qué resolución tiene el ADC del ESP32?

a) 8 bits (0–255)  
b) 10 bits (0–1023)  
c) 12 bits (0–4095)  
d) 16 bits (0–65535)  

**2.** ¿Qué ocurre con los pines ADC2 cuando el WiFi está activo?

a) Funcionan más rápido  
b) Dejan de funcionar correctamente para lecturas analógicas  
c) Se convierten en salidas  
d) Nada, funcionan igual  

**3.** ¿Qué hace `map(2048, 0, 4095, 0, 100)`?

a) Devuelve 2048  
b) Devuelve 50 (aproximadamente)  
c) Devuelve 100  
d) Da error  

**4.** ¿Cuántas patas tiene un potenciómetro?

a) 2 (entrada y salida)  
b) 3 (VCC, señal y GND)  
c) 4 (como un pulsador)  
d) 1 (solo señal)  

**5.** ¿Por qué GPIO 34 es buena elección para un sensor analógico?

a) Porque es el pin más rápido  
b) Es de solo entrada, pertenece a ADC1 (funciona siempre) y no interfiere con otras funciones  
c) Porque es el único pin analógico del ESP32  
d) Porque funciona a 5 V  

<details><summary>Respuestas</summary>

1. **c**  —  2. **b**  —  3. **b**  —  4. **b**  —  5. **b**

</details>

---

## Siguiente paso

Continúa con la **Lección 09: PWM**. Ahora que sabes leer un potenciómetro, podrás usarlo para controlar el brillo de un LED de forma gradual (no solo encendido/apagado).