# Lección 09: PWM (brillo de LED, buzzer)

## Objetivo
Aprender a generar señales PWM con el ESP32 para controlar el brillo de un LED y producir tonos con un buzzer, usando la API LEDC específica del ESP32.

---

## Antes de empezar

**Requisitos**: Lecciones 01–08.

**Repaso exprés**:
- `analogRead()` lee valores analógicos (0–4095 en ESP32).
- `digitalWrite()` solo da HIGH o LOW: encendido o apagado, sin punto medio.
- El potenciómetro da valores variables que podemos usar para controlar algo.
- El ESP32 opera a 3,3 V. Pines GPIO 6–11 no se usan.
- `map(valor, minOrigen, maxOrigen, minDestino, maxDestino)` reescala rangos.

---

## Concepto

¿Cómo controlas la velocidad de un ventilador? No lo enciendes y apagas una vez por segundo: lo enciendes y apagas **muchas veces por segundo** (tan rápido que no lo notas). Si está encendido el 50% del tiempo, parece que va a media velocidad. Eso es **PWM** (Pulse Width Modulation — Modulación por Ancho de Pulso).

- **Duty cycle** (ciclo de trabajo): porcentaje del tiempo que la señal está en HIGH.
  - 0% = siempre apagado
  - 50% = medio brillo / media velocidad
  - 100% = siempre encendido
- **Frecuencia**: cuántas veces por segundo se repite el ciclo. Para LEDs, 5000 Hz funciona bien. Para buzzer/tonos, la frecuencia ES la nota musical.

### ESP32: API LEDC (no analogWrite)

**Diferencia crítica con Arduino Uno**: el ESP32 **NO soporta `analogWrite()`**. En su lugar usa la API **LEDC** (LED Control), que es más potente pero diferente:

```cpp
ledcSetup(canal, frecuencia, resolucion);  // Configurar canal PWM
ledcAttachPin(pin, canal);                  // Asignar canal a un pin
ledcWrite(canal, valorDuty);                // Escribir duty cycle
```

- **Canal**: el ESP32 tiene 16 canales PWM (0–15). Cada canal puede conectarse a cualquier pin.
- **Frecuencia**: en Hz. 5000 para LEDs, 50 para servos, variable para tonos.
- **Resolución**: en bits. Con 8 bits, el duty cycle va de 0 a 255. Con 12 bits, de 0 a 4095.

---

## Montaje en Wokwi

**Componentes**:
- 1 × ESP32 DevKit V4
- 1 × LED rojo + resistencia 220 Ω
- 1 × Potenciómetro (para controlar brillo)
- 1 × Buzzer

**Pines**: GPIO 23 (LED PWM), GPIO 34 (potenciómetro ADC), GPIO 18 (buzzer).

```json
{
  "version": 1,
  "author": "Curso ESP32",
  "editor": "wokwi",
  "parts": [
    {"type": "board-esp32-devkit-c-v4", "id": "esp", "top": 0, "left": 0, "attrs": {}},
    {"type": "wokwi-resistor", "id": "r1", "top": 180, "left": 200, "attrs": {"value": "220"}},
    {"type": "wokwi-led", "id": "led1", "top": 130, "left": 230, "attrs": {"color": "red"}},
    {"type": "wokwi-potentiometer", "id": "pot1", "top": 220, "left": 60, "attrs": {}},
    {"type": "wokwi-buzzer", "id": "bz1", "top": 180, "left": 360, "attrs": {}}
  ],
  "connections": [
    ["esp:23", "r1:1", "orange", []],
    ["r1:2", "led1:A", "orange", []],
    ["led1:C", "esp:GND.1", "black", []],
    ["pot1:VCC", "esp:3V3", "red", []],
    ["pot1:GND", "esp:GND.1", "black", []],
    ["pot1:SIG", "esp:34", "green", []],
    ["esp:18", "bz1:1", "blue", []],
    ["bz1:2", "esp:GND.2", "black", []]
  ]
}
```

---

## Código de ejemplo

```cpp
// Lección 09: PWM — controlar brillo de LED con potenciómetro + tonos con buzzer
// El ESP32 usa la API LEDC en lugar de analogWrite()

const int PIN_LED = 23;      // LED conectado a GPIO 23
const int PIN_POT = 34;      // Potenciómetro en GPIO 34
const int PIN_BUZZER = 18;   // Buzzer en GPIO 18

// Configuración del canal PWM para el LED
const int CANAL_LED = 0;        // Canal 0 (hay 16: 0-15)
const int FRECUENCIA_LED = 5000; // 5000 Hz (inaudible, perfecto para LEDs)
const int RESOLUCION_LED = 8;    // 8 bits → duty cycle de 0 a 255

// Canal para el buzzer
const int CANAL_BUZZER = 1;     // Canal 1 (distinto al del LED)

void setup() {
  Serial.begin(115200);
  pinMode(PIN_POT, INPUT);

  // --- Configurar PWM para el LED ---
  ledcSetup(CANAL_LED, FRECUENCIA_LED, RESOLUCION_LED);  // Configurar canal
  ledcAttachPin(PIN_LED, CANAL_LED);                       // Asignar pin al canal

  // --- Configurar PWM para el buzzer ---
  ledcSetup(CANAL_BUZZER, 2000, 8);       // 2000 Hz, 8 bits
  ledcAttachPin(PIN_BUZZER, CANAL_BUZZER);

  Serial.println("=== Leccion 09: PWM ===");
  Serial.println("Gira el potenciometro para controlar el brillo");
}

void loop() {
  // Leer potenciómetro (0-4095)
  int valorPot = analogRead(PIN_POT);

  // Mapear a rango del duty cycle (0-255 para 8 bits)
  int brillo = map(valorPot, 0, 4095, 0, 255);

  // Escribir el brillo en el canal del LED
  ledcWrite(CANAL_LED, brillo);

  Serial.print("Pot: ");
  Serial.print(valorPot);
  Serial.print(" -> Brillo: ");
  Serial.println(brillo);

  // --- Buzzer: tono según posición del potenciómetro ---
  // Mapear a frecuencia audible (200 Hz - 2000 Hz)
  int frecuencia = map(valorPot, 0, 4095, 200, 2000);

  if (valorPot > 100) {  // Solo suena si el pot no está al mínimo
    ledcWriteTone(CANAL_BUZZER, frecuencia);  // Generar tono
  } else {
    ledcWriteTone(CANAL_BUZZER, 0);           // Silencio
  }

  delay(50);
}
```

### Línea por línea

- **`ledcSetup(CANAL_LED, FRECUENCIA_LED, RESOLUCION_LED)`**: configura el canal 0 a 5000 Hz con resolución de 8 bits (duty: 0–255). Se llama una vez en setup.
- **`ledcAttachPin(PIN_LED, CANAL_LED)`**: conecta el pin físico GPIO 23 al canal 0. Un canal puede conectarse a varios pines si quieres.
- **`ledcWrite(CANAL_LED, brillo)`**: establece el duty cycle del canal. Con 8 bits: 0 = apagado, 127 ≈ 50%, 255 = máximo brillo.
- **`ledcWriteTone(CANAL_BUZZER, frecuencia)`**: función especial que genera un tono a la frecuencia indicada (en Hz). Frecuencia 0 = silencio.
- **`map(valorPot, 0, 4095, 0, 255)`**: convierte el rango del ADC (0–4095) al rango del duty cycle (0–255).

> **Diferencia ESP32 vs Arduino Uno**: en Arduino Uno usarías `analogWrite(pin, valor)` directamente. En ESP32, necesitas los tres pasos: `ledcSetup` → `ledcAttachPin` → `ledcWrite`. Es más complejo pero más flexible (puedes elegir frecuencia y resolución).

---

## Errores típicos

### 1. Usar `analogWrite()` en ESP32
**Error**: escribir `analogWrite(23, 128);` como en Arduino Uno.
**Síntoma**: error de compilación `'analogWrite' was not declared`.
**Solución**: el ESP32 usa `ledcSetup()` + `ledcAttachPin()` + `ledcWrite()`. No tiene `analogWrite` nativo.

### 2. Usar el mismo canal para dos funciones distintas
**Error**: asignar el canal 0 tanto al LED como al buzzer.
**Síntoma**: el LED y el buzzer interfieren entre sí; cambiar uno afecta al otro.
**Solución**: usa canales distintos. El ESP32 tiene 16 canales (0–15).

### 3. No mapear correctamente los rangos
**Error**: pasar un valor de 0–4095 (ADC) directamente a `ledcWrite` configurado con 8 bits (0–255).
**Síntoma**: el LED está al máximo brillo con solo girar un poco el potenciómetro.
**Solución**: siempre usa `map()` para convertir entre rangos. Si la resolución es 8 bits, el máximo es 255. Si es 12 bits, es 4095.

---

## Retos

### Fácil

**Reto 1 — Resolución 12 bits**: Cambia la resolución del canal LED a 12 bits. Ajusta el `map()` para que el duty cycle vaya de 0 a 4095.
- *Resultado esperado*: control de brillo más suave y gradual.
<details><summary>Pista</summary>

cambia `RESOLUCION_LED` a 12 y el destino de map a 4095.

</details>

**Reto 2 — Solo LED, sin buzzer**: Elimina todo el código del buzzer. Haz que el LED se ilumine de apagado a máximo brillo con el potenciómetro, sin sonido.
- *Resultado esperado*: control de brillo silencioso.
<details><summary>Pista</summary>

quita las líneas de `CANAL_BUZZER`, `ledcWriteTone` y las del setup del buzzer.

</details>

### Medio

**Reto 3 — Efecto respiración automático**: Sin potenciómetro, haz que el LED suba de 0 a 255 y luego baje de 255 a 0 en bucle, creando un efecto de "respiración" suave.
- *Resultado esperado*: el LED se ilumina y se atenúa suavemente, sin parar.
<details><summary>Pista</summary>

usa un bucle `for` de 0 a 255 con `ledcWrite` y un pequeño `delay(5)` en cada paso, luego otro for de 255 a 0.

</details>

**Reto 4 — Melodía con buzzer**: Programa una melodía simple (ej. las primeras notas de "Cumpleaños feliz"). Usa `ledcWriteTone()` con las frecuencias de las notas musicales.
- *Resultado esperado*: el buzzer toca una melodía reconocible.
<details><summary>Pista</summary>

notas: Do=262, Re=294, Mi=330, Fa=349, Sol=392, La=440, Si=494, Do5=523. Usa `delay()` para la duración de cada nota y `ledcWriteTone(canal, 0)` para los silencios.

</details>

**Reto 5 — Brillo invertido**: Haz que al girar el potenciómetro al máximo, el LED esté apagado, y al mínimo, esté al máximo brillo (lógica invertida).
- *Resultado esperado*: comportamiento opuesto al ejemplo original.
<details><summary>Pista</summary>

invierte el map: `map(valorPot, 0, 4095, 255, 0)` o resta: `255 - brillo`.

</details>

### Difícil

**Reto 6 — Dos LEDs con brillo opuesto**: Añade un segundo LED (GPIO 22). Mientras uno sube de brillo, el otro baja. El potenciómetro controla ambos.
- *Resultado esperado*: un LED brilla cuando el otro se atenúa, como un balancín de luz.
<details><summary>Pista</summary>

usa dos canales LEDC. El brillo del segundo LED es `255 - brillo`.

</details>

**Reto 7 — Piano de 7 notas**: Usa el monitor serie para tocar notas. El usuario escribe "do", "re", "mi", etc. y el buzzer suena esa nota durante 500 ms.
- *Resultado esperado*: un piano interactivo por Serial.
<details><summary>Pista</summary>

usa `if/else if` o un array de structs con nombre y frecuencia. Compara el String recibido con cada nota.

</details>

---

## Mini test

**1.** ¿Por qué el ESP32 no soporta `analogWrite()`?

a) Porque está roto  
b) Usa su propia API LEDC que es más flexible (eliges frecuencia y resolución)  
c) Solo funciona con 5 V  
d) Necesita una librería externa  

**2.** ¿Qué hace `ledcSetup(0, 5000, 8)`?

a) Lee el pin 0 a 5000 Hz  
b) Configura el canal PWM 0 a frecuencia 5000 Hz con resolución de 8 bits  
c) Escribe 5000 en el pin 8  
d) Conecta el pin 0 al canal 8  

**3.** Si la resolución es 8 bits, ¿cuál es el valor máximo del duty cycle?

a) 1023  
b) 4095  
c) 255  
d) 65535  

**4.** ¿Qué hace `ledcWriteTone(canal, 440)`?

a) Escribe 440 en un LED  
b) Genera un tono de 440 Hz (nota La) en el canal indicado  
c) Lee una frecuencia  
d) Configura un canal a 440 bits  

**5.** ¿Cuántos canales PWM tiene el ESP32?

a) 2  
b) 6  
c) 16  
d) 1  

<details><summary>Respuestas</summary>

1. **b**  —  2. **b**  —  3. **c**  —  4. **b**  —  5. **c**

</details>

---

## Siguiente paso

Continúa con la **Lección 10: Arrays y cadenas de texto**. Los arrays te permitirán organizar múltiples LEDs, notas musicales o lecturas de sensores en listas manejables.
