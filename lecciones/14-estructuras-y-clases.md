# Lección 14: Estructuras y clases básicas

## Objetivo
Aprender a crear tus propios tipos de datos con `struct` y `class` para organizar mejor programas con múltiples componentes (LEDs, sensores, etc.).

---

## Antes de empezar

**Requisitos**: Lecciones 01–10.

**Repaso exprés**:
- Las variables guardan un solo dato: `int pin = 23;`.
- Las funciones agrupan acciones: `void parpadear(int pin, int tiempo) { ... }`.
- Los arrays guardan varios datos del mismo tipo: `int pines[] = {23, 22, 21};`.
- Cuando un programa crece, tener muchas variables sueltas (pinLed1, estadoLed1, intervaloLed1, pinLed2, estadoLed2...) se vuelve caótico.

---

## Concepto

Imagina una ficha de contacto. Tiene varios campos: nombre, teléfono, email. No tiene sentido guardar cada campo en variables separadas (`nombre1`, `telefono1`, `email1`, `nombre2`...). Es mejor tener una **ficha** que agrupe todo.

Una **estructura** (`struct`) es exactamente eso: un tipo de dato personalizado que agrupa varias variables relacionadas bajo un mismo nombre.

```cpp
struct Contacto {
  String nombre;
  int telefono;
  String email;
};
```

Una **clase** (`class`) es como una estructura que, además de tener datos, tiene **funciones propias** (llamadas *métodos*). Es como una ficha que no solo guarda información, sino que también sabe hacer cosas.

```cpp
class Led {
  int pin;
  bool estado;
public:
  void encender();
  void apagar();
  void parpadear(int tiempo);
};
```

**¿Cuándo usar cada uno?**
- `struct`: cuando solo necesitas agrupar datos (sin comportamiento).
- `class`: cuando los datos tienen comportamiento asociado (acciones/métodos).

En C++ la diferencia técnica es mínima, pero por convención se usan así.

---

## Montaje en Wokwi

**Componentes**:
- 1 × ESP32 DevKit V4
- 3 × LED (rojo, verde, azul)
- 3 × Resistencia 220 Ω

**Pines**: GPIO 23, 22, 21. Los mismos de la lección 05.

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
// Lección 14: Estructuras y clases básicas
// Usamos una clase Led para controlar 3 LEDs de forma organizada

// --- Definición de la clase Led ---
class Led {
private:                   // Datos internos: solo accesibles desde dentro de la clase
  int pin;
  bool estado;
  unsigned long intervalo;
  unsigned long ultimoCambio;

public:                    // Interfaz pública: lo que el usuario de la clase puede usar
  // Constructor: se ejecuta al crear el objeto
  Led(int pinLed, unsigned long intervaloMs) {
    pin = pinLed;
    estado = false;
    intervalo = intervaloMs;
    ultimoCambio = 0;
  }

  // Método para inicializar el pin (llamar en setup)
  void iniciar() {
    pinMode(pin, OUTPUT);
    digitalWrite(pin, LOW);
  }

  // Método para encender
  void encender() {
    estado = true;
    digitalWrite(pin, HIGH);
  }

  // Método para apagar
  void apagar() {
    estado = false;
    digitalWrite(pin, LOW);
  }

  // Método para parpadear sin delay (usa millis)
  void actualizar() {
    unsigned long ahora = millis();
    if (ahora - ultimoCambio >= intervalo) {
      ultimoCambio = ahora;
      estado = !estado;
      digitalWrite(pin, estado ? HIGH : LOW);
    }
  }

  // Método para saber el estado
  bool estaEncendido() {
    return estado;
  }

  // Método para cambiar el intervalo
  void setIntervalo(unsigned long nuevoIntervalo) {
    intervalo = nuevoIntervalo;
  }
};

// --- Crear objetos Led ---
// Cada uno con su pin y su intervalo de parpadeo
Led ledRojo(23, 500);      // Parpadea cada 500 ms
Led ledVerde(22, 1000);    // Parpadea cada 1000 ms
Led ledAzul(21, 250);      // Parpadea cada 250 ms

void setup() {
  Serial.begin(115200);

  // Inicializar cada LED
  ledRojo.iniciar();
  ledVerde.iniciar();
  ledAzul.iniciar();

  Serial.println("3 LEDs parpadeando a distintas velocidades (sin delay!)");
}

void loop() {
  // Cada LED gestiona su propio parpadeo
  ledRojo.actualizar();
  ledVerde.actualizar();
  ledAzul.actualizar();
}
```

### Línea por línea

- **`class Led { ... };`**: define un nuevo tipo de dato llamado `Led`. El punto y coma al final es obligatorio.
- **`private:`**: los datos bajo esta sección solo se pueden acceder desde dentro de la clase. Protege los datos internos.
- **`public:`**: las funciones (métodos) bajo esta sección son accesibles desde fuera. Es la "interfaz" de la clase.
- **Constructor `Led(int pinLed, unsigned long intervaloMs)`**: una función especial con el mismo nombre que la clase. Se ejecuta automáticamente al crear un objeto. Inicializa los datos.
- **`Led ledRojo(23, 500);`**: crea un objeto llamado `ledRojo` de tipo `Led`, pasando pin 23 e intervalo 500 ms al constructor.
- **`ledRojo.iniciar()`**: llama al método `iniciar()` del objeto `ledRojo`. El punto (`.`) accede a métodos y datos de un objeto.
- **`ledRojo.actualizar()`**: cada LED se actualiza independientemente. Gracias a `millis()`, los tres parpadean a ritmos distintos sin bloquearse.

### Extra: struct (versión simple)

Si solo necesitas agrupar datos sin métodos:

```cpp
struct ConfiguracionLed {
  int pin;
  int intervalo;
  String nombre;
};

ConfiguracionLed config1 = {23, 500, "Rojo"};
ConfiguracionLed config2 = {22, 1000, "Verde"};

Serial.println(config1.nombre);   // Imprime "Rojo"
Serial.println(config1.pin);      // Imprime 23
```

---

## Errores típicos

### 1. Olvidar el punto y coma después del cierre de la clase
**Error**: escribir `class Led { ... }` sin `;` al final.
**Síntoma**: errores de compilación confusos, a menudo en líneas posteriores que parecen correctas.
**Solución**: siempre `class Led { ... };` y `struct MiStruct { ... };` con punto y coma final.

### 2. Acceder a miembros `private` desde fuera
**Error**: escribir `ledRojo.pin = 5;` desde `loop()`.
**Síntoma**: error `'pin' is a private member of 'Led'`.
**Solución**: los datos privados solo se modifican a través de métodos públicos (como `setIntervalo()`). Esa es la idea: proteger los datos.

### 3. No llamar al método de inicialización en setup()
**Error**: crear el objeto pero olvidar llamar a `ledRojo.iniciar()`.
**Síntoma**: el LED no funciona porque `pinMode` nunca se ejecutó.
**Solución**: siempre llama al método de inicialización de cada objeto en `setup()`.

---

## Retos

### Fácil

**Reto 1 — Método toggle**: Añade un método `void toggle()` a la clase `Led` que cambie el estado del LED (si está encendido, lo apaga y viceversa).
- *Resultado esperado*: puedes llamar `ledRojo.toggle()` y el LED cambia de estado.
<details><summary>Pista</summary>

dentro del método, usa `estado = !estado;` y luego `digitalWrite(pin, estado);`.

</details>

**Reto 2 — Struct sensor**: Crea un `struct SensorInfo` con campos: `String nombre`, `int pin`, `float ultimaLectura`. Crea dos variables de tipo `SensorInfo` y muestra sus datos por Serial.
- *Resultado esperado*: "Sensor: Temperatura, Pin: 15, Lectura: 25.3".
<details><summary>Pista</summary>

accede a los campos con el punto: `miSensor.nombre`, `miSensor.pin`.

</details>

### Medio

**Reto 3 — Array de objetos**: Crea un array de 3 objetos `Led` y usa un bucle `for` para iniciarlos y actualizarlos.
- *Resultado esperado*: el mismo comportamiento que el ejemplo, pero con código más compacto.
<details><summary>Pista</summary>

`Led leds[] = { Led(23, 500), Led(22, 1000), Led(21, 250) };` y luego `for (int i = 0; i < 3; i++) leds[i].actualizar();`.

</details>

**Reto 4 — Clase Boton**: Crea una clase `Boton` con: constructor que reciba el pin, método `iniciar()` que configure INPUT_PULLUP, método `bool fuePulsado()` con antirrebote incluido. Úsala junto con la clase Led.
- *Resultado esperado*: al pulsar el botón, se llama a `ledRojo.toggle()`.
<details><summary>Pista</summary>

la clase guarda internamente `lecturaAnterior`, `ultimoRebote` y aplica el mismo algoritmo de la lección 06.

</details>

**Reto 5 — Método de información**: Añade un método `void info()` a la clase `Led` que imprima por Serial el pin, el estado y el intervalo actual.
- *Resultado esperado*: "Led pin 23: ENCENDIDO, intervalo 500 ms".
<details><summary>Pista</summary>

usa `Serial.print()` dentro del método. Puedes acceder a `pin`, `estado` e `intervalo` directamente porque estás dentro de la clase.

</details>

### Difícil

**Reto 6 — Clase Semaforo**: Crea una clase `Semaforo` que contenga 3 objetos `Led` (rojo, amarillo, verde) y un método `void ciclo()` que ejecute la secuencia completa del semáforo usando `millis()` (sin delay).
- *Resultado esperado*: el semáforo cambia de fase automáticamente sin bloquear el programa.
<details><summary>Pista</summary>

usa una variable de estado (`int fase`) y `millis()` para controlar cuándo cambiar de fase.

</details>

**Reto 7 — Struct con función (lo mejor de ambos mundos)**: Crea un `struct Punto` con `float x` e `float y`, y una función (fuera del struct) `float distancia(Punto a, Punto b)` que calcule la distancia entre dos puntos. Muestra el resultado por Serial.
- *Resultado esperado*: "Distancia entre (0,0) y (3,4) = 5.00".
<details><summary>Pista</summary>

distancia = `sqrt((b.x - a.x)² + (b.y - a.y)²)`. Usa `sqrt()` y `pow()` de math.h (ya incluida en Arduino).

</details>

---

## Mini test

**1.** ¿Cuál es la diferencia principal entre `struct` y `class` por convención?

a) `struct` es más rápido  
b) `struct` agrupa datos, `class` agrupa datos + comportamiento (métodos)  
c) `class` no existe en Arduino  
d) `struct` solo funciona con enteros  

**2.** ¿Qué es un constructor?

a) Una función que destruye el objeto  
b) Un método que se llama automáticamente al crear el objeto  
c) Una variable especial  
d) Un tipo de bucle  

**3.** ¿Para qué sirve `private:` en una clase?

a) Para que el código sea más lento  
b) Para ocultar datos y protegerlos del acceso exterior  
c) Para que solo funcione en ESP32  
d) Para crear variables globales  

**4.** ¿Cómo accedes al método `encender()` de un objeto `ledRojo`?

a) `encender(ledRojo);`  
b) `ledRojo->encender();`  
c) `ledRojo.encender();`  
d) `Led.encender();`  

**5.** ¿Qué ocurre si olvidas el `;` después de `class Led { ... }`?

a) Nada, es opcional  
b) Errores de compilación, posiblemente en líneas posteriores  
c) El LED no enciende  
d) Solo da warning  

<details><summary>Respuestas</summary>

1. **b**  —  2. **b**  —  3. **b**  —  4. **c**  —  5. **b**

</details>

---

## Siguiente paso

Continúa con la **Lección 15: ESP32 — WiFi, servidor web, Bluetooth y deep sleep**. Las clases que aprendiste aquí te ayudarán a organizar proyectos más complejos con conectividad inalámbrica.
