# Soluciones de todos los retos

> **ATENCIÓN**: Este archivo contiene las soluciones de TODOS los retos del curso.
> Intenta resolver cada reto por tu cuenta antes de mirar aquí.
> Si te atascas, primero revisa la pista del enunciado. Solo consulta la solución si llevas un buen rato sin avanzar.

---

## Lección 01: Salidas digitales

### Reto 1 — Parpadeo rápido
```cpp
const int PIN_LED = 23;
void setup() { pinMode(PIN_LED, OUTPUT); }
void loop() {
  digitalWrite(PIN_LED, HIGH);
  delay(125);
  digitalWrite(PIN_LED, LOW);
  delay(125);
}
```

### Reto 2 — LED siempre encendido
```cpp
const int PIN_LED = 23;
void setup() {
  pinMode(PIN_LED, OUTPUT);
  digitalWrite(PIN_LED, HIGH);  // Se ejecuta una vez y queda encendido
}
void loop() {
  // No hace falta nada aquí
}
```

### Reto 3 — LED integrado
```cpp
const int PIN_LED = 2;  // LED integrado
void setup() { pinMode(PIN_LED, OUTPUT); }
void loop() {
  digitalWrite(PIN_LED, HIGH);
  delay(1000);
  digitalWrite(PIN_LED, LOW);
  delay(1000);
}
```

### Reto 4 — Patrón SOS
```cpp
const int PIN_LED = 23;
void setup() { pinMode(PIN_LED, OUTPUT); }
void loop() {
  // S: tres cortos
  for (int i = 0; i < 3; i++) {
    digitalWrite(PIN_LED, HIGH); delay(200);
    digitalWrite(PIN_LED, LOW);  delay(200);
  }
  delay(400);  // Pausa entre letras
  // O: tres largos
  for (int i = 0; i < 3; i++) {
    digitalWrite(PIN_LED, HIGH); delay(600);
    digitalWrite(PIN_LED, LOW);  delay(200);
  }
  delay(400);
  // S: tres cortos
  for (int i = 0; i < 3; i++) {
    digitalWrite(PIN_LED, HIGH); delay(200);
    digitalWrite(PIN_LED, LOW);  delay(200);
  }
  delay(2000);  // Pausa antes de repetir
}
```

### Reto 5 — Dos LEDs alternos
```cpp
#include <Arduino.h>

const int PIN_ROJO  = 23;
const int PIN_VERDE = 22;
void setup() {
  pinMode(PIN_ROJO, OUTPUT);
  pinMode(PIN_VERDE, OUTPUT);
}
void loop() {
  digitalWrite(PIN_ROJO, HIGH);
  digitalWrite(PIN_VERDE, LOW);
  delay(1000);
  digitalWrite(PIN_ROJO, LOW);
  digitalWrite(PIN_VERDE, HIGH);
  delay(1000);
}
```

diagram.json adicional:
```json
{"type": "wokwi-resistor", "id": "r2", "top": 180, "left": 320, "attrs": {"value": "220"}},
{"type": "wokwi-led", "id": "led2", "top": 130, "left": 350, "attrs": {"color": "green"}}
```
Conexiones adicionales:
```json
["esp:22", "r2:1", "green", []],
["r2:2", "led2:A", "green", []],
["led2:C", "esp:GND.2", "black", []]
```

### Reto 6 — Efecto respiración falsa
```cpp
const int PIN_LED = 23;
void setup() { pinMode(PIN_LED, OUTPUT); }
void loop() {
  // Subir brillo
  for (int i = 1; i <= 10; i++) {
    for (int j = 0; j < 10; j++) {
      digitalWrite(PIN_LED, HIGH); delay(i);
      digitalWrite(PIN_LED, LOW);  delay(11 - i);
    }
  }
  // Bajar brillo
  for (int i = 10; i >= 1; i--) {
    for (int j = 0; j < 10; j++) {
      digitalWrite(PIN_LED, HIGH); delay(i);
      digitalWrite(PIN_LED, LOW);  delay(11 - i);
    }
  }
}
```

### Reto 7 — Tres LEDs en secuencia
```cpp
#include <Arduino.h>

const int PIN_ROJO  = 23;
const int PIN_VERDE = 22;
const int PIN_AZUL  = 21;
void setup() {
  pinMode(PIN_ROJO, OUTPUT);
  pinMode(PIN_VERDE, OUTPUT);
  pinMode(PIN_AZUL, OUTPUT);
}
void loop() {
  digitalWrite(PIN_ROJO, HIGH);
  delay(500);
  digitalWrite(PIN_ROJO, LOW);
  
  digitalWrite(PIN_VERDE, HIGH);
  delay(500);
  digitalWrite(PIN_VERDE, LOW);
  
  digitalWrite(PIN_AZUL, HIGH);
  delay(500);
  digitalWrite(PIN_AZUL, LOW);
  
  delay(500);  // Pausa con todo apagado
}
```

---

## Lección 02: Variables y tipos de datos

### Reto 1 — Cambiar tiempos
```cpp
const int PIN_LED = 23;
int tiempoEncendido = 2000;  // 2 segundos
int tiempoApagado = 500;     // 0,5 segundos
void setup() { pinMode(PIN_LED, OUTPUT); }
void loop() {
  digitalWrite(PIN_LED, HIGH);
  delay(tiempoEncendido);
  digitalWrite(PIN_LED, LOW);
  delay(tiempoApagado);
}
```

### Reto 2 — Variable byte
```cpp
const int PIN_LED = 23;
byte contador = 0;  // 0-255 y luego vuelve a 0

void setup() {
  Serial.begin(115200);
  pinMode(PIN_LED, OUTPUT);
}
void loop() {
  contador++;  // Al pasar de 255, vuelve a 0 (overflow)
  Serial.print("Contador: ");
  Serial.println(contador);
  digitalWrite(PIN_LED, HIGH);
  delay(100);
  digitalWrite(PIN_LED, LOW);
  delay(100);
}
```

### Reto 3 — Aceleración y desaceleración
```cpp
const int PIN_LED = 23;
int tiempoEncendido = 100;
int tiempoApagado = 100;
byte contador = 0;
bool ledActivo = true;

void setup() {
  Serial.begin(115200);
  pinMode(PIN_LED, OUTPUT);
}

void loop() {
  digitalWrite(PIN_LED, HIGH);
  delay(tiempoEncendido);

  digitalWrite(PIN_LED, LOW);
  delay(tiempoApagado);

  contador = contador + 1;

  Serial.print("Parpadeo #");
  Serial.print(contador);
  Serial.print(" | Encendido: ");
  Serial.print(tiempoEncendido);
  Serial.print(" ms | Apagado: ");
  Serial.print(tiempoApagado);
  Serial.println(" ms");

  if (contador % 5 == 0) {
    tiempoEncendido = tiempoEncendido + 100;
    tiempoApagado = tiempoApagado + 50;

    if (tiempoEncendido > 1000) {
      tiempoEncendido = 1000;
    }
    if (tiempoApagado > 500) {
      tiempoApagado = 500;
    }

    Serial.println(">> Ralentizando!");
  }
}

```

### Reto 4 — Variables float para voltaje
```cpp
void setup() {
  Serial.begin(115200);
  int valorADC = 2048;
  float voltaje = valorADC * 3.3 / 4095.0;
  Serial.print("Voltaje: ");
  Serial.print(voltaje, 2);
  Serial.println(" V");
}
void loop() {}
```

### Reto 5 — Nombre con char
```cpp
void setup() {
  Serial.begin(115200);
  char nombre[] = "Juan";
  Serial.print("Hola, ");
  Serial.println(nombre);
}
void loop() {}
```

### Reto 6 — Desbordamiento controlado
```cpp
unsigned long inicio = millis();

void setup() {
  Serial.begin(115200);
  Serial.println("Cronometro iniciado");
  Serial.print("Max unsigned long: ");
  Serial.print(4294967295UL);
  Serial.println(" ms = ~49.7 dias");
}
void loop() {
  unsigned long transcurrido = millis() - inicio;
  Serial.print("Tiempo: ");
  Serial.print(transcurrido / 1000);
  Serial.println(" s");
  delay(1000);
}
```

### Reto 7 — Multi-tipo
```cpp
void setup() {
  Serial.begin(115200);
  int entero = 42;
  float decimal = 3.14;
  bool booleano = true;
  char caracter = 'A';
  byte pequeno = 200;
  unsigned long grande = 1000000;

  Serial.print("Entero: "); Serial.println(entero);
  Serial.print("Decimal: "); Serial.println(decimal, 2);
  Serial.print("Booleano: "); Serial.println(booleano);
  Serial.print("Caracter: "); Serial.println(caracter);
  Serial.print("Byte: "); Serial.println(pequeno);
  Serial.print("ULong: "); Serial.println(grande);
}
void loop() {}
```

---

## Lección 03: Condicionales

### Reto 1 — Múltiplo de 3
```cpp
const int PIN_ROJO  = 23;
const int PIN_VERDE = 22;
int contador = 0;
void setup() {
  pinMode(PIN_ROJO, OUTPUT);
  pinMode(PIN_VERDE, OUTPUT);
}
void loop() {
  contador++;
  if (contador % 3 == 0) {
    digitalWrite(PIN_ROJO, HIGH);
    digitalWrite(PIN_VERDE, LOW);
  } else {
    digitalWrite(PIN_ROJO, LOW);
    digitalWrite(PIN_VERDE, HIGH);
  }
  delay(500);
  if (contador >= 20) contador = 0;
}
```

### Reto 2 — Rango de peligro
```cpp
const int PIN_ROJO  = 23;
const int PIN_VERDE = 22;
int contador = 0;
void setup() {
  Serial.begin(115200);
  pinMode(PIN_ROJO, OUTPUT);
  pinMode(PIN_VERDE, OUTPUT);
}
void loop() {
  contador++;
  if (contador >= 8 && contador <= 12) {
    digitalWrite(PIN_ROJO, HIGH);
    digitalWrite(PIN_VERDE, HIGH);
    Serial.println("PELIGRO");
  } else {
    digitalWrite(PIN_ROJO, LOW);
    digitalWrite(PIN_VERDE, LOW);
    Serial.println("Normal");
  }
  delay(500);
  if (contador >= 15) contador = 0;
}
```

### Reto 3 — Semáforo con switch
```cpp
const int PIN_ROJO  = 23;
const int PIN_VERDE = 22;
int fase = 0;
void setup() {
  pinMode(PIN_ROJO, OUTPUT);
  pinMode(PIN_VERDE, OUTPUT);
}
void loop() {
  switch (fase) {
    case 0:  // Rojo
      digitalWrite(PIN_ROJO, HIGH);
      digitalWrite(PIN_VERDE, LOW);
      delay(3000);
      break;
    case 1:  // Ambos (ámbar)
      digitalWrite(PIN_ROJO, HIGH);
      digitalWrite(PIN_VERDE, HIGH);
      delay(1000);
      break;
    case 2:  // Verde
      digitalWrite(PIN_ROJO, LOW);
      digitalWrite(PIN_VERDE, HIGH);
      delay(2000);
      break;
  }
  fase = (fase + 1) % 3;
}
```

### Reto 4 — Categorías con else if
```cpp
const int PIN_ROJO  = 23;
const int PIN_VERDE = 22;
int temp = 0;
void setup() {
  Serial.begin(115200);
  pinMode(PIN_ROJO, OUTPUT);
  pinMode(PIN_VERDE, OUTPUT);
}
void loop() {
  temp++;
  if (temp < 15) {
    Serial.println("Frio");
    digitalWrite(PIN_ROJO, LOW);
    digitalWrite(PIN_VERDE, HIGH);
  } else if (temp <= 30) {
    Serial.println("Agradable");
    digitalWrite(PIN_ROJO, LOW);
    digitalWrite(PIN_VERDE, LOW);
  } else {
    Serial.println("Calor!");
    digitalWrite(PIN_ROJO, HIGH);
    digitalWrite(PIN_VERDE, LOW);
  }
  delay(500);
  if (temp >= 40) temp = 0;
}
```

### Reto 5 — Detector de números especiales
```cpp
void setup() {
  Serial.begin(115200);
  for (int i = 1; i <= 20; i++) {
    Serial.print(i);
    Serial.print(": ");
    bool esPar = (i % 2 == 0);
    bool esMultDe5 = (i % 5 == 0);
    if (esPar && esMultDe5) {
      Serial.println("par y multiplo de 5");
    } else if (esPar) {
      Serial.println("par");
    } else if (esMultDe5) {
      Serial.println("impar y multiplo de 5");
    } else {
      Serial.println("impar");
    }
  }
}
void loop() {}
```

### Reto 6 — Código PIN
```cpp
const int PIN_ROJO  = 23;
const int PIN_VERDE = 22;
const int PIN_SECRETO = 1234;
void setup() {
  Serial.begin(115200);
  pinMode(PIN_ROJO, OUTPUT);
  pinMode(PIN_VERDE, OUTPUT);
  Serial.println("Introduce el PIN:");
}
void loop() {
  if (Serial.available() > 0) {
    String texto = Serial.readStringUntil('\n');
    texto.trim();
    int pin = texto.toInt();
    if (pin == PIN_SECRETO) {
      Serial.println("CORRECTO!");
      digitalWrite(PIN_VERDE, HIGH);
      delay(2000);
      digitalWrite(PIN_VERDE, LOW);
    } else {
      Serial.println("INCORRECTO");
      for (int i = 0; i < 3; i++) {
        digitalWrite(PIN_ROJO, HIGH); delay(200);
        digitalWrite(PIN_ROJO, LOW);  delay(200);
      }
    }
  }
}
```

### Reto 7 — Lógica compleja
```cpp
const int PIN_ROJO  = 23;
const int PIN_VERDE = 22;
int contador = 0;
void setup() {
  Serial.begin(115200);
  pinMode(PIN_ROJO, OUTPUT);
  pinMode(PIN_VERDE, OUTPUT);
}
void loop() {
  contador++;
  digitalWrite(PIN_ROJO, LOW);
  digitalWrite(PIN_VERDE, LOW);

  if (contador == 10) {
    digitalWrite(PIN_ROJO, HIGH);
    digitalWrite(PIN_VERDE, HIGH);
    Serial.println("Ambos");
  } else if (contador % 2 == 0 && contador < 10) {
    digitalWrite(PIN_ROJO, HIGH);
    Serial.println("Rojo (par < 10)");
  } else if (contador % 2 != 0 && contador > 5) {
    digitalWrite(PIN_VERDE, HIGH);
    Serial.println("Verde (impar > 5)");
  } else {
    Serial.println("Apagados");
  }
  delay(500);
  if (contador >= 15) contador = 0;
}
```

---

## Lección 04: Bucles

### Reto 1 — Velocidad variable
Solo cambiar la constante:
```cpp
const int VELOCIDAD = 50;  // o 500
```

### Reto 2 — Cuenta atrás por Serial
```cpp
void setup() {
  Serial.begin(115200);
  for (int i = 10; i >= 1; i--) {
    Serial.println(i);
    delay(1000);
  }
  Serial.println("Despegue!");
}
void loop() {}
```

### Reto 3 — Solo los pares
```cpp
const int PINES[] = {23, 22, 21, 19};
const int NUM_LEDS = 4;
void setup() {
  for (int i = 0; i < NUM_LEDS; i++) pinMode(PINES[i], OUTPUT);
}
void loop() {
  for (int i = 0; i < NUM_LEDS; i++) {
    if (i % 2 != 0) continue;  // Saltar posiciones impares
    digitalWrite(PINES[i], HIGH);
    delay(300);
    digitalWrite(PINES[i], LOW);
    delay(300);
  }
}
```

### Reto 4 — Parpadeo acelerado
```cpp
const int PINES[] = {23, 22, 21, 19};
const int NUM_LEDS = 4;
void setup() {
  for (int i = 0; i < NUM_LEDS; i++) pinMode(PINES[i], OUTPUT);
}
void loop() {
  int tiempoMs = 1000;
  while (true) {
    for (int i = 0; i < NUM_LEDS; i++) digitalWrite(PINES[i], HIGH);
    delay(tiempoMs);
    for (int i = 0; i < NUM_LEDS; i++) digitalWrite(PINES[i], LOW);
    delay(tiempoMs);

    tiempoMs -= 100;
    if (tiempoMs < 100) break;
  }
  delay(2000);  // Pausa antes de reiniciar
}
```

### Reto 5 — Tabla de multiplicar
```cpp
void setup() {
  Serial.begin(115200);
  Serial.println("Escribe un numero:");
}
void loop() {
  if (Serial.available() > 0) {
    String texto = Serial.readStringUntil('\n');
    texto.trim();
    int num = texto.toInt();
    for (int i = 1; i <= 10; i++) {
      Serial.print(num); Serial.print(" x "); Serial.print(i);
      Serial.print(" = "); Serial.println(num * i);
    }
    Serial.println();
  }
}
```

### Reto 6 — Efecto creciente
```cpp
const int PINES[] = {23, 22, 21, 19};
const int NUM_LEDS = 4;
void setup() {
  for (int i = 0; i < NUM_LEDS; i++) pinMode(PINES[i], OUTPUT);
}
void loop() {
  // Llenado
  for (int hasta = 0; hasta < NUM_LEDS; hasta++) {
    for (int i = 0; i <= hasta; i++) {
      digitalWrite(PINES[i], HIGH);
    }
    delay(300);
  }
  delay(500);
  // Vaciado
  for (int desde = NUM_LEDS - 1; desde >= 0; desde--) {
    digitalWrite(PINES[desde], LOW);
    delay(300);
  }
  delay(500);
}
```

### Reto 7 — Patrón binario
```cpp
const int PINES[] = {23, 22, 21, 19};
const int NUM_LEDS = 4;
void setup() {
  Serial.begin(115200);
  for (int i = 0; i < NUM_LEDS; i++) pinMode(PINES[i], OUTPUT);
}
void loop() {
  for (int n = 0; n <= 15; n++) {
    Serial.print(n);
    Serial.print(" = ");
    for (int bit = NUM_LEDS - 1; bit >= 0; bit--) {
      int valor = (n >> bit) & 1;
      digitalWrite(PINES[NUM_LEDS - 1 - bit], valor ? HIGH : LOW);
      Serial.print(valor);
    }
    Serial.println();
    delay(1000);
  }
}
```
## Lección 05: Funciones propias

### Reto 1 — Apagar todos
```cpp
const int PIN_ROJO  = 23;
const int PIN_VERDE = 22;
const int PIN_AZUL  = 21;

void apagarTodos();
void encenderLed(int pin);
void apagarLed(int pin);
void parpadear(int pin, int veces, int tiempoMs);

void setup() {
  pinMode(PIN_ROJO, OUTPUT);
  pinMode(PIN_VERDE, OUTPUT);
  pinMode(PIN_AZUL, OUTPUT);
}

void loop() {
  apagarTodos();

  encenderLed(PIN_ROJO);
  delay(500);
  apagarLed(PIN_ROJO);

  parpadear(PIN_VERDE, 3, 200);
  parpadear(PIN_AZUL, 5, 100);
  delay(1000);
}

void apagarTodos() {
  apagarLed(PIN_ROJO);
  apagarLed(PIN_VERDE);
  apagarLed(PIN_AZUL);
}

void encenderLed(int pin) { digitalWrite(pin, HIGH); }
void apagarLed(int pin) { digitalWrite(pin, LOW); }
void parpadear(int pin, int veces, int tiempoMs) {
  for (int i = 0; i < veces; i++) {
    digitalWrite(pin, HIGH);
    delay(tiempoMs);
    digitalWrite(pin, LOW);
    delay(tiempoMs);
  }
}
```

### Reto 2 — Encender todos
```cpp
const int PIN_ROJO  = 23;
const int PIN_VERDE = 22;
const int PIN_AZUL  = 21;

void encenderTodos();
void apagarTodos();

void setup() {
  pinMode(PIN_ROJO, OUTPUT);
  pinMode(PIN_VERDE, OUTPUT);
  pinMode(PIN_AZUL, OUTPUT);
}

void loop() {
  encenderTodos();
  delay(1000);
  apagarTodos();
  delay(1000);
}

void encenderTodos() {
  digitalWrite(PIN_ROJO, HIGH);
  digitalWrite(PIN_VERDE, HIGH);
  digitalWrite(PIN_AZUL, HIGH);
}

void apagarTodos() {
  digitalWrite(PIN_ROJO, LOW);
  digitalWrite(PIN_VERDE, LOW);
  digitalWrite(PIN_AZUL, LOW);
}
```

### Reto 3 — Semáforo
```cpp
const int PIN_ROJO  = 23;
const int PIN_VERDE = 22;
const int PIN_AZUL  = 21;

void semaforo();

void setup() {
  pinMode(PIN_ROJO, OUTPUT);
  pinMode(PIN_VERDE, OUTPUT);
  pinMode(PIN_AZUL, OUTPUT);
}

void loop() {
  semaforo();
}

void semaforo() {
  digitalWrite(PIN_ROJO, HIGH);
  delay(3000);
  digitalWrite(PIN_ROJO, LOW);

  digitalWrite(PIN_VERDE, HIGH);
  delay(2000);
  digitalWrite(PIN_VERDE, LOW);

  digitalWrite(PIN_AZUL, HIGH);  // Ámbar simulado
  delay(1000);
  digitalWrite(PIN_AZUL, LOW);
}
```

### Reto 4 — Parpadeo configurable con retorno
```cpp
const int PIN_LED = 23;

int parpadearContando(int pin, int veces, int tiempoMs);

void setup() {
  Serial.begin(115200);
  pinMode(PIN_LED, OUTPUT);
}

void loop() {
  int tiempoTotal = parpadearContando(PIN_LED, 5, 200);
  Serial.print("Tiempo total: ");
  Serial.print(tiempoTotal);
  Serial.println(" ms");
  delay(2000);
}

int parpadearContando(int pin, int veces, int tiempoMs) {
  for (int i = 0; i < veces; i++) {
    digitalWrite(pin, HIGH);
    delay(tiempoMs);
    digitalWrite(pin, LOW);
    delay(tiempoMs);
  }
  return veces * tiempoMs * 2;
}
```

### Reto 5 — Función con decisión
```cpp
const int PIN_LED = 23;

void brillar(int pin, int intensidad);

void setup() {
  pinMode(PIN_LED, OUTPUT);
}

void loop() {
  brillar(PIN_LED, 1);  // Lento
  delay(500);
  brillar(PIN_LED, 2);  // Medio
  delay(500);
  brillar(PIN_LED, 3);  // Rápido
  delay(500);
}

void brillar(int pin, int intensidad) {
  int tiempoMs;
  if (intensidad == 1) {
    tiempoMs = 1000;
  } else if (intensidad == 2) {
    tiempoMs = 500;
  } else {
    tiempoMs = 100;
  }
  for (int i = 0; i < 3; i++) {
    digitalWrite(pin, HIGH);
    delay(tiempoMs);
    digitalWrite(pin, LOW);
    delay(tiempoMs);
  }
}
```

### Reto 6 — Knight Rider con función
```cpp
const int PINES[] = {23, 22, 21};
const int NUM_LEDS = 3;

void knightRider(int tiempoMs);

void setup() {
  for (int i = 0; i < NUM_LEDS; i++) {
    pinMode(PINES[i], OUTPUT);
  }
}

void loop() {
  knightRider(150);
}

void knightRider(int tiempoMs) {
  // Ida
  for (int i = 0; i < NUM_LEDS; i++) {
    digitalWrite(PINES[i], HIGH);
    delay(tiempoMs);
    digitalWrite(PINES[i], LOW);
  }
  // Vuelta
  for (int i = NUM_LEDS - 2; i > 0; i--) {
    digitalWrite(PINES[i], HIGH);
    delay(tiempoMs);
    digitalWrite(PINES[i], LOW);
  }
}
```

### Reto 7 — Código Morse SOS
```cpp
const int PIN_LED = 23;

void punto(int pin);
void raya(int pin);
void SOS(int pin);

void setup() {
  pinMode(PIN_LED, OUTPUT);
}

void loop() {
  SOS(PIN_LED);
  delay(2000);  // Pausa entre repeticiones
}

void punto(int pin) {
  digitalWrite(pin, HIGH);
  delay(200);
  digitalWrite(pin, LOW);
  delay(200);
}

void raya(int pin) {
  digitalWrite(pin, HIGH);
  delay(600);
  digitalWrite(pin, LOW);
  delay(200);
}

void SOS(int pin) {
  // S: ...
  punto(pin); punto(pin); punto(pin);
  delay(400);  // Pausa entre letras
  // O: ---
  raya(pin); raya(pin); raya(pin);
  delay(400);
  // S: ...
  punto(pin); punto(pin); punto(pin);
}
```

---

## Lección 06: Entradas digitales

### Reto 1 — Botón encendido directo
```cpp
const int PIN_BOTON = 14;
const int PIN_LED   = 23;

void setup() {
  pinMode(PIN_BOTON, INPUT_PULLUP);
  pinMode(PIN_LED, OUTPUT);
}

void loop() {
  if (digitalRead(PIN_BOTON) == LOW) {  // Pulsado con pullup
    digitalWrite(PIN_LED, HIGH);
  } else {
    digitalWrite(PIN_LED, LOW);
  }
}
```

### Reto 2 — Invertir la lógica
```cpp
const int PIN_BOTON = 14;
const int PIN_LED   = 23;

void setup() {
  pinMode(PIN_BOTON, INPUT_PULLUP);
  pinMode(PIN_LED, OUTPUT);
  digitalWrite(PIN_LED, HIGH);  // Encendido por defecto
}

void loop() {
  if (digitalRead(PIN_BOTON) == LOW) {
    digitalWrite(PIN_LED, LOW);   // Apagar al pulsar
  } else {
    digitalWrite(PIN_LED, HIGH);  // Encendido por defecto
  }
}
```

### Reto 3 — Dos botones, dos LEDs
```cpp
const int PIN_BOTON1 = 14;
const int PIN_BOTON2 = 27;
const int PIN_LED1   = 23;
const int PIN_LED2   = 22;

bool estadoLed1 = false;
bool estadoLed2 = false;
bool lecturaAnterior1 = HIGH;
bool lecturaAnterior2 = HIGH;
unsigned long ultimoRebote1 = 0;
unsigned long ultimoRebote2 = 0;
const int RETARDO = 50;

void setup() {
  pinMode(PIN_BOTON1, INPUT_PULLUP);
  pinMode(PIN_BOTON2, INPUT_PULLUP);
  pinMode(PIN_LED1, OUTPUT);
  pinMode(PIN_LED2, OUTPUT);
}

void loop() {
  // Botón 1
  bool lectura1 = digitalRead(PIN_BOTON1);
  if (lectura1 != lecturaAnterior1) ultimoRebote1 = millis();
  if ((millis() - ultimoRebote1) > RETARDO) {
    if (lectura1 == LOW && lecturaAnterior1 == HIGH) {
      estadoLed1 = !estadoLed1;
      digitalWrite(PIN_LED1, estadoLed1);
    }
  }
  lecturaAnterior1 = lectura1;

  // Botón 2
  bool lectura2 = digitalRead(PIN_BOTON2);
  if (lectura2 != lecturaAnterior2) ultimoRebote2 = millis();
  if ((millis() - ultimoRebote2) > RETARDO) {
    if (lectura2 == LOW && lecturaAnterior2 == HIGH) {
      estadoLed2 = !estadoLed2;
      digitalWrite(PIN_LED2, estadoLed2);
    }
  }
  lecturaAnterior2 = lectura2;
}
```

diagram.json adicional (añadir):
```json
{"type": "wokwi-pushbutton", "id": "btn2", "top": 180, "left": 100, "attrs": {"color": "blue"}},
{"type": "wokwi-resistor", "id": "r2", "top": 230, "left": 420, "attrs": {"value": "220"}},
{"type": "wokwi-led", "id": "led2", "top": 180, "left": 450, "attrs": {"color": "green"}}
```
Conexiones adicionales:
```json
["esp:27", "btn2:1.l", "purple", []],
["btn2:2.l", "esp:GND.1", "black", []],
["esp:22", "r2:1", "green", []],
["r2:2", "led2:A", "green", []],
["led2:C", "esp:GND.2", "black", []]
```

### Reto 4 — Contador de pulsaciones
```cpp
const int PIN_BOTON = 14;
const int PIN_LED   = 23;

int contador = 0;
bool lecturaAnterior = HIGH;
unsigned long ultimoRebote = 0;

void setup() {
  Serial.begin(115200);
  pinMode(PIN_BOTON, INPUT_PULLUP);
  pinMode(PIN_LED, OUTPUT);
}

void loop() {
  bool lectura = digitalRead(PIN_BOTON);
  if (lectura != lecturaAnterior) ultimoRebote = millis();
  if ((millis() - ultimoRebote) > 50) {
    if (lectura == LOW && lecturaAnterior == HIGH) {
      contador++;
      Serial.print("Pulsaciones: ");
      Serial.println(contador);
      if (contador >= 10) {
        for (int i = 0; i < 3; i++) {
          digitalWrite(PIN_LED, HIGH); delay(100);
          digitalWrite(PIN_LED, LOW);  delay(100);
        }
        contador = 0;
        Serial.println("Contador reiniciado!");
      }
    }
  }
  lecturaAnterior = lectura;
}
```

### Reto 5 — Pulsación larga vs corta
```cpp
const int PIN_BOTON  = 14;
const int PIN_ROJO   = 23;
const int PIN_VERDE  = 22;

bool lecturaAnterior = HIGH;
unsigned long tiempoInicio = 0;

void setup() {
  Serial.begin(115200);
  pinMode(PIN_BOTON, INPUT_PULLUP);
  pinMode(PIN_ROJO, OUTPUT);
  pinMode(PIN_VERDE, OUTPUT);
}

void loop() {
  bool lectura = digitalRead(PIN_BOTON);

  if (lectura == LOW && lecturaAnterior == HIGH) {
    tiempoInicio = millis();
  }

  if (lectura == HIGH && lecturaAnterior == LOW) {
    unsigned long duracion = millis() - tiempoInicio;
    if (duracion >= 500) {
      Serial.println("Pulsacion LARGA");
      digitalWrite(PIN_VERDE, HIGH); delay(300); digitalWrite(PIN_VERDE, LOW);
    } else if (duracion > 50) {
      Serial.println("Pulsacion CORTA");
      digitalWrite(PIN_ROJO, HIGH); delay(300); digitalWrite(PIN_ROJO, LOW);
    }
  }
  lecturaAnterior = lectura;
}
```

### Reto 6 — Secuencia secreta
```cpp
const int PIN_BOTON = 14;
const int PIN_LED   = 23;

const int LARGO = 500;  // ms para distinguir corto/largo
const int SECUENCIA_CORRECTA[] = {0, 0, 1, 0};  // 0=corto, 1=largo
int secuenciaUsuario[4];
int paso = 0;

bool lecturaAnterior = HIGH;
unsigned long tiempoInicio = 0;

void setup() {
  Serial.begin(115200);
  pinMode(PIN_BOTON, INPUT_PULLUP);
  pinMode(PIN_LED, OUTPUT);
  Serial.println("Introduce la secuencia (4 pulsaciones: corto/largo)");
}

void loop() {
  bool lectura = digitalRead(PIN_BOTON);

  if (lectura == LOW && lecturaAnterior == HIGH) {
    tiempoInicio = millis();
  }

  if (lectura == HIGH && lecturaAnterior == LOW) {
    unsigned long duracion = millis() - tiempoInicio;
    if (duracion > 50) {
      int tipo = (duracion >= LARGO) ? 1 : 0;
      secuenciaUsuario[paso] = tipo;
      Serial.print(tipo == 0 ? "corto" : "largo");
      Serial.println();
      paso++;

      if (paso >= 4) {
        bool correcto = true;
        for (int i = 0; i < 4; i++) {
          if (secuenciaUsuario[i] != SECUENCIA_CORRECTA[i]) {
            correcto = false;
            break;
          }
        }
        if (correcto) {
          Serial.println("ACCESO CONCEDIDO!");
          for (int i = 0; i < 5; i++) {
            digitalWrite(PIN_LED, HIGH); delay(50);
            digitalWrite(PIN_LED, LOW);  delay(50);
          }
        } else {
          Serial.println("ACCESO DENEGADO");
          for (int i = 0; i < 2; i++) {
            digitalWrite(PIN_LED, HIGH); delay(500);
            digitalWrite(PIN_LED, LOW);  delay(500);
          }
        }
        paso = 0;
      }
    }
  }
  lecturaAnterior = lectura;
}
```

### Reto 7 — Función antirrebote reutilizable
```cpp
const int PIN_BOTON1 = 14;
const int PIN_BOTON2 = 27;
const int PIN_LED1   = 23;
const int PIN_LED2   = 22;

bool lecturaAnt1 = HIGH, lecturaAnt2 = HIGH;
unsigned long rebote1 = 0, rebote2 = 0;
bool estadoLed1 = false, estadoLed2 = false;

bool botonPulsado(int pin, bool &lecturaAnterior, unsigned long &ultimoRebote);

void setup() {
  pinMode(PIN_BOTON1, INPUT_PULLUP);
  pinMode(PIN_BOTON2, INPUT_PULLUP);
  pinMode(PIN_LED1, OUTPUT);
  pinMode(PIN_LED2, OUTPUT);
}

void loop() {
  if (botonPulsado(PIN_BOTON1, lecturaAnt1, rebote1)) {
    estadoLed1 = !estadoLed1;
    digitalWrite(PIN_LED1, estadoLed1);
  }
  if (botonPulsado(PIN_BOTON2, lecturaAnt2, rebote2)) {
    estadoLed2 = !estadoLed2;
    digitalWrite(PIN_LED2, estadoLed2);
  }
}

bool botonPulsado(int pin, bool &lecturaAnterior, unsigned long &ultimoRebote) {
  bool lectura = digitalRead(pin);
  bool pulsado = false;
  if (lectura != lecturaAnterior) ultimoRebote = millis();
  if ((millis() - ultimoRebote) > 50) {
    if (lectura == LOW && lecturaAnterior == HIGH) {
      pulsado = true;
    }
  }
  lecturaAnterior = lectura;
  return pulsado;
}
```

---

## Lección 07: Monitor serie

### Reto 1 — Eco
```cpp
void setup() {
  Serial.begin(115200);
  Serial.println("Escribe algo y te lo devuelvo con 'Eco:'");
}

void loop() {
  if (Serial.available() > 0) {
    String texto = Serial.readStringUntil('\n');
    texto.trim();
    Serial.println("Eco: " + texto);
  }
}
```

### Reto 2 — Contador automático
```cpp
int contador = 0;

void setup() {
  Serial.begin(115200);
}

void loop() {
  contador++;
  Serial.print("Conteo: ");
  Serial.println(contador);
  delay(1000);
}
```

### Reto 3 — Calculadora básica
```cpp
void setup() {
  Serial.begin(115200);
  Serial.println("Escribe un numero para multiplicar por 2:");
}

void loop() {
  if (Serial.available() > 0) {
    String texto = Serial.readStringUntil('\n');
    texto.trim();
    int numero = texto.toInt();
    Serial.print(numero);
    Serial.print(" x 2 = ");
    Serial.println(numero * 2);
  }
}
```

### Reto 4 — Control de velocidad de parpadeo
```cpp
const int PIN_LED = 23;
int intervalo = 500;  // ms por defecto

void setup() {
  Serial.begin(115200);
  pinMode(PIN_LED, OUTPUT);
  Serial.println("Escribe un numero (ms) para cambiar la velocidad:");
}

void loop() {
  if (Serial.available() > 0) {
    String texto = Serial.readStringUntil('\n');
    texto.trim();
    int nuevo = texto.toInt();
    if (nuevo > 0) {
      intervalo = nuevo;
      Serial.print("Intervalo cambiado a: ");
      Serial.print(intervalo);
      Serial.println(" ms");
    }
  }

  digitalWrite(PIN_LED, HIGH);
  delay(intervalo);
  digitalWrite(PIN_LED, LOW);
  delay(intervalo);
}
```

### Reto 5 — Tabla de multiplicar
```cpp
void setup() {
  Serial.begin(115200);
  Serial.println("Escribe un numero para ver su tabla de multiplicar:");
}

void loop() {
  if (Serial.available() > 0) {
    String texto = Serial.readStringUntil('\n');
    texto.trim();
    int numero = texto.toInt();
    Serial.println("--- Tabla del " + String(numero) + " ---");
    for (int i = 1; i <= 10; i++) {
      Serial.print(numero);
      Serial.print(" x ");
      Serial.print(i);
      Serial.print(" = ");
      Serial.println(numero * i);
    }
    Serial.println();
  }
}
```

### Reto 6 — Monitor de depuración avanzado
```cpp
const int PIN_LED = 23;
bool estadoLed = false;

void setup() {
  Serial.begin(115200);
  pinMode(PIN_LED, OUTPUT);
  Serial.println("Comandos: status, toggle, help");
}

void loop() {
  if (Serial.available() > 0) {
    String cmd = Serial.readStringUntil('\n');
    cmd.trim();

    if (cmd == "status") {
      Serial.print("LED: ");
      Serial.println(estadoLed ? "ENCENDIDO" : "APAGADO");
      Serial.print("Tiempo desde arranque: ");
      Serial.print(millis() / 1000);
      Serial.println(" s");
    } else if (cmd == "toggle") {
      estadoLed = !estadoLed;
      digitalWrite(PIN_LED, estadoLed);
      Serial.print("LED ahora: ");
      Serial.println(estadoLed ? "ENCENDIDO" : "APAGADO");
    } else if (cmd == "help") {
      Serial.println("--- Comandos disponibles ---");
      Serial.println("  status  - Estado del LED y tiempo");
      Serial.println("  toggle  - Cambiar estado del LED");
      Serial.println("  help    - Mostrar esta ayuda");
    } else {
      Serial.println("Comando no reconocido. Escribe 'help'.");
    }
  }
}
```

### Reto 7 — Juego de adivinar
```cpp
int numeroSecreto;
int intentos;

void setup() {
  Serial.begin(115200);
  randomSeed(analogRead(34));  // Semilla aleatoria
  numeroSecreto = random(1, 101);
  intentos = 0;
  Serial.println("Adivina el numero (1-100):");
}

void loop() {
  if (Serial.available() > 0) {
    String texto = Serial.readStringUntil('\n');
    texto.trim();
    int intento = texto.toInt();
    intentos++;

    if (intento < numeroSecreto) {
      Serial.println("Mas alto!");
    } else if (intento > numeroSecreto) {
      Serial.println("Mas bajo!");
    } else {
      Serial.print("ACERTASTE en ");
      Serial.print(intentos);
      Serial.println(" intentos!");
      // Nuevo juego
      numeroSecreto = random(1, 101);
      intentos = 0;
      Serial.println("\nNuevo juego! Adivina el numero (1-100):");
    }
  }
}
```

---

## Lección 08: Entradas analógicas

### Reto 1 — Solo voltaje
```cpp
const int PIN_POT = 34;

void setup() {
  Serial.begin(115200);
  pinMode(PIN_POT, INPUT);
}

void loop() {
  int valor = analogRead(PIN_POT);
  float voltaje = valor * (3.3 / 4095.0);
  Serial.print("Voltaje: ");
  Serial.print(voltaje, 2);
  Serial.println(" V");
  delay(200);
}
```

### Reto 2 — Barra de progreso
```cpp
const int PIN_POT = 34;

void setup() {
  Serial.begin(115200);
  pinMode(PIN_POT, INPUT);
}

void loop() {
  int valor = analogRead(PIN_POT);
  int porcentaje = map(valor, 0, 4095, 0, 100);
  int bloques = porcentaje / 10;

  Serial.print("[");
  for (int i = 0; i < 10; i++) {
    if (i < bloques) {
      Serial.print("#");
    } else {
      Serial.print(" ");
    }
  }
  Serial.print("] ");
  Serial.print(porcentaje);
  Serial.println("%");
  delay(200);
}
```

### Reto 3 — Umbral configurable por serie
```cpp
const int PIN_POT = 34;
const int PIN_LED = 23;
int umbralPorcentaje = 50;

void setup() {
  Serial.begin(115200);
  pinMode(PIN_POT, INPUT);
  pinMode(PIN_LED, OUTPUT);
  Serial.println("Escribe un umbral (0-100):");
}

void loop() {
  if (Serial.available() > 0) {
    String texto = Serial.readStringUntil('\n');
    texto.trim();
    int nuevo = texto.toInt();
    if (nuevo >= 0 && nuevo <= 100) {
      umbralPorcentaje = nuevo;
      Serial.print("Umbral: ");
      Serial.print(umbralPorcentaje);
      Serial.println("%");
    }
  }

  int valor = analogRead(PIN_POT);
  int porcentaje = map(valor, 0, 4095, 0, 100);
  digitalWrite(PIN_LED, porcentaje > umbralPorcentaje ? HIGH : LOW);
  delay(100);
}
```

### Reto 4 — Lectura suavizada
```cpp
const int PIN_POT = 34;

void setup() {
  Serial.begin(115200);
  pinMode(PIN_POT, INPUT);
}

void loop() {
  long suma = 0;
  for (int i = 0; i < 10; i++) {
    suma += analogRead(PIN_POT);
    delay(5);
  }
  int promedio = suma / 10;
  float voltaje = promedio * (3.3 / 4095.0);

  Serial.print("Promedio: ");
  Serial.print(promedio);
  Serial.print("  Voltaje: ");
  Serial.print(voltaje, 2);
  Serial.println(" V");
  delay(200);
}
```

### Reto 5 — Sensor de luz simulado
```cpp
const int PIN_POT = 34;

void setup() {
  Serial.begin(115200);
  pinMode(PIN_POT, INPUT);
}

void loop() {
  int valor = analogRead(PIN_POT);
  int porcentaje = map(valor, 0, 4095, 0, 100);

  Serial.print(porcentaje);
  Serial.print("% - ");
  if (porcentaje <= 30) {
    Serial.println("Oscuro");
  } else if (porcentaje <= 70) {
    Serial.println("Normal");
  } else {
    Serial.println("Brillante");
  }
  delay(300);
}
```

### Reto 6 — Detector de máximo y mínimo
```cpp
const int PIN_POT = 34;
int valorMin = 4095;
int valorMax = 0;

void setup() {
  Serial.begin(115200);
  pinMode(PIN_POT, INPUT);
}

void loop() {
  int valor = analogRead(PIN_POT);

  if (valor < valorMin) valorMin = valor;
  if (valor > valorMax) valorMax = valor;

  Serial.print("Actual: ");
  Serial.print(valor);
  Serial.print(" | Min: ");
  Serial.print(valorMin);
  Serial.print(" | Max: ");
  Serial.println(valorMax);
  delay(200);
}
```

### Reto 7 — Termómetro falso con 3 LEDs
```cpp
const int PIN_POT   = 34;
const int PIN_AZUL  = 21;
const int PIN_VERDE = 22;
const int PIN_ROJO  = 23;

void setup() {
  Serial.begin(115200);
  pinMode(PIN_POT, INPUT);
  pinMode(PIN_AZUL, OUTPUT);
  pinMode(PIN_VERDE, OUTPUT);
  pinMode(PIN_ROJO, OUTPUT);
}

void loop() {
  int valor = analogRead(PIN_POT);
  int porcentaje = map(valor, 0, 4095, 0, 100);

  // Apagar todos primero
  digitalWrite(PIN_AZUL, LOW);
  digitalWrite(PIN_VERDE, LOW);
  digitalWrite(PIN_ROJO, LOW);

  // Encender según rango
  if (porcentaje <= 33) {
    digitalWrite(PIN_AZUL, HIGH);
    Serial.println("Frio");
  } else if (porcentaje <= 66) {
    digitalWrite(PIN_VERDE, HIGH);
    Serial.println("Templado");
  } else {
    digitalWrite(PIN_ROJO, HIGH);
    Serial.println("Caliente");
  }
  delay(300);
}
```

diagram.json adicional para 3 LEDs:
```json
{"type": "wokwi-resistor", "id": "r2", "top": 180, "left": 420, "attrs": {"value": "220"}},
{"type": "wokwi-led", "id": "led2", "top": 130, "left": 450, "attrs": {"color": "green"}},
{"type": "wokwi-resistor", "id": "r3", "top": 180, "left": 520, "attrs": {"value": "220"}},
{"type": "wokwi-led", "id": "led3", "top": 130, "left": 550, "attrs": {"color": "blue"}}
```
Conexiones adicionales:
```json
["esp:22", "r2:1", "green", []],
["r2:2", "led2:A", "green", []],
["led2:C", "esp:GND.2", "black", []],
["esp:21", "r3:1", "blue", []],
["r3:2", "led3:A", "blue", []],
["led3:C", "esp:GND.2", "black", []]
```## Lección 09: PWM

### Reto 1 — Resolución 12 bits
```cpp
const int PIN_LED = 23;
const int PIN_POT = 34;
const int CANAL = 0;

void setup() {
  Serial.begin(115200);
  pinMode(PIN_POT, INPUT);
  ledcSetup(CANAL, 5000, 12);  // 12 bits: 0-4095
  ledcAttachPin(PIN_LED, CANAL);
}

void loop() {
  int valor = analogRead(PIN_POT);
  int brillo = map(valor, 0, 4095, 0, 4095);  // Mismo rango
  ledcWrite(CANAL, brillo);
  delay(50);
}
```

### Reto 2 — Solo LED, sin buzzer
```cpp
const int PIN_LED = 23;
const int PIN_POT = 34;
const int CANAL = 0;

void setup() {
  pinMode(PIN_POT, INPUT);
  ledcSetup(CANAL, 5000, 8);
  ledcAttachPin(PIN_LED, CANAL);
}

void loop() {
  int valor = analogRead(PIN_POT);
  int brillo = map(valor, 0, 4095, 0, 255);
  ledcWrite(CANAL, brillo);
  delay(50);
}
```

### Reto 3 — Efecto respiración automático
```cpp
const int PIN_LED = 23;
const int CANAL = 0;

void setup() {
  ledcSetup(CANAL, 5000, 8);
  ledcAttachPin(PIN_LED, CANAL);
}

void loop() {
  for (int i = 0; i <= 255; i++) {
    ledcWrite(CANAL, i);
    delay(5);
  }
  for (int i = 255; i >= 0; i--) {
    ledcWrite(CANAL, i);
    delay(5);
  }
}
```

### Reto 4 — Melodía con buzzer
```cpp
const int PIN_BUZZER = 18;
const int CANAL = 0;

int notas[] =    {262, 262, 294, 262, 349, 330, 262, 262, 294, 262, 392, 349};
int duracion[] = {400, 400, 800, 800, 800, 800, 400, 400, 800, 800, 800, 800};
const int NUM_NOTAS = 12;

void setup() {
  ledcSetup(CANAL, 2000, 8);
  ledcAttachPin(PIN_BUZZER, CANAL);
}

void loop() {
  for (int i = 0; i < NUM_NOTAS; i++) {
    ledcWriteTone(CANAL, notas[i]);
    delay(duracion[i]);
    ledcWriteTone(CANAL, 0);  // Silencio breve entre notas
    delay(50);
  }
  delay(2000);
}
```

### Reto 5 — Brillo invertido
```cpp
const int PIN_LED = 23;
const int PIN_POT = 34;
const int CANAL = 0;

void setup() {
  pinMode(PIN_POT, INPUT);
  ledcSetup(CANAL, 5000, 8);
  ledcAttachPin(PIN_LED, CANAL);
}

void loop() {
  int valor = analogRead(PIN_POT);
  int brillo = map(valor, 0, 4095, 255, 0);  // Invertido
  ledcWrite(CANAL, brillo);
  delay(50);
}
```

### Reto 6 — Dos LEDs con brillo opuesto
```cpp
const int PIN_LED1 = 23;
const int PIN_LED2 = 22;
const int PIN_POT = 34;

void setup() {
  pinMode(PIN_POT, INPUT);
  ledcSetup(0, 5000, 8);
  ledcAttachPin(PIN_LED1, 0);
  ledcSetup(1, 5000, 8);
  ledcAttachPin(PIN_LED2, 1);
}

void loop() {
  int valor = analogRead(PIN_POT);
  int brillo = map(valor, 0, 4095, 0, 255);
  ledcWrite(0, brillo);
  ledcWrite(1, 255 - brillo);
  delay(50);
}
```

### Reto 7 — Piano de 7 notas
```cpp
const int PIN_BUZZER = 18;
const int CANAL = 0;

void setup() {
  Serial.begin(115200);
  ledcSetup(CANAL, 2000, 8);
  ledcAttachPin(PIN_BUZZER, CANAL);
  Serial.println("Escribe: do, re, mi, fa, sol, la, si");
}

void loop() {
  if (Serial.available() > 0) {
    String nota = Serial.readStringUntil('\n');
    nota.trim();
    int freq = 0;
    if (nota == "do")       freq = 262;
    else if (nota == "re")  freq = 294;
    else if (nota == "mi")  freq = 330;
    else if (nota == "fa")  freq = 349;
    else if (nota == "sol") freq = 392;
    else if (nota == "la")  freq = 440;
    else if (nota == "si")  freq = 494;

    if (freq > 0) {
      Serial.print(nota); Serial.print(" = "); Serial.print(freq); Serial.println(" Hz");
      ledcWriteTone(CANAL, freq);
      delay(500);
      ledcWriteTone(CANAL, 0);
    } else {
      Serial.println("Nota no reconocida");
    }
  }
}
```

---

## Lección 10: Arrays y cadenas

### Reto 1 — Secuencia inversa
```cpp
const int pines[] = {23, 22, 21, 19, 18};
const int NUM_LEDS = 5;

void setup() {
  for (int i = 0; i < NUM_LEDS; i++) pinMode(pines[i], OUTPUT);
}

void loop() {
  for (int i = NUM_LEDS - 1; i >= 0; i--) {
    digitalWrite(pines[i], HIGH);
    delay(300);
    digitalWrite(pines[i], LOW);
  }
  delay(500);
}
```

### Reto 2 — Contar vocales
```cpp
void setup() {
  Serial.begin(115200);
  Serial.println("Escribe un texto:");
}

void loop() {
  if (Serial.available() > 0) {
    String texto = Serial.readStringUntil('\n');
    texto.trim();
    int vocales = 0;
    for (int i = 0; i < texto.length(); i++) {
      char c = tolower(texto.charAt(i));
      if (c == 'a' || c == 'e' || c == 'i' || c == 'o' || c == 'u') {
        vocales++;
      }
    }
    Serial.print("\""); Serial.print(texto);
    Serial.print("\" -> Vocales: "); Serial.println(vocales);
  }
}
```

### Reto 3 — Patrón personalizado
```cpp
const int pines[] = {23, 22, 21, 19, 18};
const int NUM_LEDS = 5;

bool patrones[][5] = {
  {1, 0, 1, 0, 1},  // Pares
  {0, 1, 0, 1, 0},  // Impares
  {1, 1, 1, 1, 1},  // Todos
  {0, 0, 0, 0, 0}   // Ninguno
};
const int NUM_PATRONES = 4;

void setup() {
  for (int i = 0; i < NUM_LEDS; i++) pinMode(pines[i], OUTPUT);
}

void loop() {
  for (int p = 0; p < NUM_PATRONES; p++) {
    for (int i = 0; i < NUM_LEDS; i++) {
      digitalWrite(pines[i], patrones[p][i] ? HIGH : LOW);
    }
    delay(500);
  }
}
```

### Reto 4 — Array de lecturas
```cpp
const int PIN_POT = 34;
const int NUM_LECTURAS = 10;

void setup() {
  Serial.begin(115200);
  pinMode(PIN_POT, INPUT);
}

void loop() {
  int lecturas[NUM_LECTURAS];
  long suma = 0;

  for (int i = 0; i < NUM_LECTURAS; i++) {
    lecturas[i] = analogRead(PIN_POT);
    suma += lecturas[i];
    delay(50);
  }

  Serial.print("Lecturas: ");
  for (int i = 0; i < NUM_LECTURAS; i++) {
    Serial.print(lecturas[i]);
    if (i < NUM_LECTURAS - 1) Serial.print(", ");
  }
  Serial.print(" | Promedio: ");
  Serial.println(suma / NUM_LECTURAS);
  delay(1000);
}
```

### Reto 5 — Texto al revés
```cpp
void setup() {
  Serial.begin(115200);
  Serial.println("Escribe un texto:");
}

void loop() {
  if (Serial.available() > 0) {
    String texto = Serial.readStringUntil('\n');
    texto.trim();
    Serial.print("Al reves: ");
    for (int i = texto.length() - 1; i >= 0; i--) {
      Serial.print(texto.charAt(i));
    }
    Serial.println();
  }
}
```

### Reto 6 — Ordenar array (bubble sort)
```cpp
void setup() {
  Serial.begin(115200);
  int arr[] = {9, 3, 7, 1, 5, 8, 2, 4};
  int n = 8;

  Serial.print("Original: ");
  for (int i = 0; i < n; i++) { Serial.print(arr[i]); Serial.print(" "); }
  Serial.println();

  // Bubble sort
  for (int i = 0; i < n - 1; i++) {
    for (int j = 0; j < n - i - 1; j++) {
      if (arr[j] > arr[j + 1]) {
        int temp = arr[j];
        arr[j] = arr[j + 1];
        arr[j + 1] = temp;
      }
    }
  }

  Serial.print("Ordenado: ");
  for (int i = 0; i < n; i++) { Serial.print(arr[i]); Serial.print(" "); }
  Serial.println();
}

void loop() {}
```

### Reto 7 — Cifrado César
```cpp
void setup() {
  Serial.begin(115200);
  Serial.println("Escribe texto a cifrar (desplazamiento=3):");
}

void loop() {
  if (Serial.available() > 0) {
    String texto = Serial.readStringUntil('\n');
    texto.trim();
    int desp = 3;
    String cifrado = "";
    for (int i = 0; i < texto.length(); i++) {
      char c = texto.charAt(i);
      if (c >= 'A' && c <= 'Z') {
        c = ((c - 'A' + desp) % 26) + 'A';
      } else if (c >= 'a' && c <= 'z') {
        c = ((c - 'a' + desp) % 26) + 'a';
      }
      cifrado += c;
    }
    Serial.print("Cifrado: "); Serial.println(cifrado);
  }
}
```

---

## Lección 11: millis()

### Reto 1 — Cambiar velocidades
Solo cambiar las constantes:
```cpp
const long intervaloRojo = 200;
const long intervaloVerde = 2000;
```

### Reto 2 — Tres LEDs
Añadir al código del ejemplo:
```cpp
const int PIN_AZUL = 21;
bool estadoAzul = false;
unsigned long anteriorAzul = 0;
const long intervaloAzul = 750;

// En setup():
pinMode(PIN_AZUL, OUTPUT);

// En loop(), añadir:
if (ahora - anteriorAzul >= intervaloAzul) {
  anteriorAzul = ahora;
  estadoAzul = !estadoAzul;
  digitalWrite(PIN_AZUL, estadoAzul);
}
```

### Reto 3 — Cronómetro por Serial
```cpp
unsigned long anteriorSeg = 0;
int segundos = 0;

void setup() { Serial.begin(115200); }

void loop() {
  unsigned long ahora = millis();
  if (ahora - anteriorSeg >= 1000) {
    anteriorSeg = ahora;
    segundos++;
    Serial.print("Tiempo: ");
    Serial.print(segundos);
    Serial.println(" s");
  }
}
```

### Reto 4 — Parpadeo acelerado con millis
```cpp
const int PIN_LED = 23;
bool estado = false;
unsigned long anteriorLed = 0;
long intervaloLed = 1000;

unsigned long anteriorAjuste = 0;
const long intervaloAjuste = 5000;

void setup() {
  Serial.begin(115200);
  pinMode(PIN_LED, OUTPUT);
}

void loop() {
  unsigned long ahora = millis();

  if (ahora - anteriorLed >= intervaloLed) {
    anteriorLed = ahora;
    estado = !estado;
    digitalWrite(PIN_LED, estado);
  }

  if (ahora - anteriorAjuste >= intervaloAjuste) {
    anteriorAjuste = ahora;
    intervaloLed -= 100;
    if (intervaloLed < 100) intervaloLed = 1000;
    Serial.print("Intervalo: "); Serial.println(intervaloLed);
  }
}
```

### Reto 5 — LED + botón sin bloqueo
```cpp
const int PIN_LED_AUTO = 23;
const int PIN_LED_BOTON = 22;
const int PIN_BOTON = 14;

bool estadoAuto = false;
unsigned long anteriorAuto = 0;
const long intervaloAuto = 500;

bool estadoBoton = false;
bool lecturaAnterior = HIGH;
unsigned long ultimoRebote = 0;

void setup() {
  pinMode(PIN_LED_AUTO, OUTPUT);
  pinMode(PIN_LED_BOTON, OUTPUT);
  pinMode(PIN_BOTON, INPUT_PULLUP);
}

void loop() {
  unsigned long ahora = millis();

  // LED automático
  if (ahora - anteriorAuto >= intervaloAuto) {
    anteriorAuto = ahora;
    estadoAuto = !estadoAuto;
    digitalWrite(PIN_LED_AUTO, estadoAuto);
  }

  // Botón con antirrebote
  bool lectura = digitalRead(PIN_BOTON);
  if (lectura != lecturaAnterior) ultimoRebote = ahora;
  if ((ahora - ultimoRebote) > 50) {
    if (lectura == LOW && lecturaAnterior == HIGH) {
      estadoBoton = !estadoBoton;
      digitalWrite(PIN_LED_BOTON, estadoBoton);
    }
  }
  lecturaAnterior = lectura;
}
```

### Reto 6 — Semáforo con millis
```cpp
const int PIN_ROJO  = 23;
const int PIN_VERDE = 22;
const int PIN_AZUL  = 21;

int fase = 0;
unsigned long anteriorFase = 0;
long duraciones[] = {3000, 1000, 2000};  // Rojo, ámbar, verde

void setup() {
  pinMode(PIN_ROJO, OUTPUT);
  pinMode(PIN_VERDE, OUTPUT);
  pinMode(PIN_AZUL, OUTPUT);
  aplicarFase();
}

void aplicarFase() {
  digitalWrite(PIN_ROJO, fase == 0 ? HIGH : LOW);
  digitalWrite(PIN_AZUL, fase == 1 ? HIGH : LOW);
  digitalWrite(PIN_VERDE, fase == 2 ? HIGH : LOW);
}

void loop() {
  if (millis() - anteriorFase >= duraciones[fase]) {
    anteriorFase = millis();
    fase = (fase + 1) % 3;
    aplicarFase();
  }
}
```

### Reto 7 — Scheduler casero
```cpp
struct Tarea {
  int pin;
  long intervalo;
  unsigned long anterior;
  bool estado;
};

Tarea tareas[] = {
  {23, 500,  0, false},
  {22, 1000, 0, false},
  {21, 750,  0, false},
  {19, 300,  0, false}
};
const int NUM_TAREAS = 4;

void setup() {
  for (int i = 0; i < NUM_TAREAS; i++) {
    pinMode(tareas[i].pin, OUTPUT);
  }
}

void loop() {
  unsigned long ahora = millis();
  for (int i = 0; i < NUM_TAREAS; i++) {
    if (ahora - tareas[i].anterior >= tareas[i].intervalo) {
      tareas[i].anterior = ahora;
      tareas[i].estado = !tareas[i].estado;
      digitalWrite(tareas[i].pin, tareas[i].estado);
    }
  }
}
```

---

## Lección 12: Interrupciones

### Reto 1 — Contador de pulsaciones
```cpp
const int PIN_BOTON = 14;
const int PIN_LED = 23;

volatile int contador = 0;
volatile bool botonPulsado = false;

void IRAM_ATTR isr() {
  contador++;
  botonPulsado = true;
}

void setup() {
  Serial.begin(115200);
  pinMode(PIN_BOTON, INPUT_PULLUP);
  pinMode(PIN_LED, OUTPUT);
  attachInterrupt(digitalPinToInterrupt(PIN_BOTON), isr, FALLING);
}

void loop() {
  if (botonPulsado) {
    botonPulsado = false;
    delay(50);
    Serial.print("Pulsaciones: ");
    Serial.println(contador);
    digitalWrite(PIN_LED, !digitalRead(PIN_LED));
  }
}
```

### Reto 2 — Modo CHANGE
```cpp
const int PIN_BOTON = 14;
volatile bool cambio = false;

void IRAM_ATTR isr() { cambio = true; }

void setup() {
  Serial.begin(115200);
  pinMode(PIN_BOTON, INPUT_PULLUP);
  attachInterrupt(digitalPinToInterrupt(PIN_BOTON), isr, CHANGE);
}

void loop() {
  if (cambio) {
    cambio = false;
    delay(50);
    if (digitalRead(PIN_BOTON) == LOW) {
      Serial.println("Pulsado");
    } else {
      Serial.println("Soltado");
    }
  }
}
```

### Reto 3 — Medir tiempo entre pulsaciones
```cpp
const int PIN_BOTON = 14;
volatile unsigned long momentoPulsacion = 0;
volatile bool pulsado = false;
unsigned long pulsacionAnterior = 0;

void IRAM_ATTR isr() {
  momentoPulsacion = millis();
  pulsado = true;
}

void setup() {
  Serial.begin(115200);
  pinMode(PIN_BOTON, INPUT_PULLUP);
  attachInterrupt(digitalPinToInterrupt(PIN_BOTON), isr, FALLING);
}

void loop() {
  if (pulsado) {
    pulsado = false;
    delay(50);
    if (pulsacionAnterior > 0) {
      unsigned long diferencia = momentoPulsacion - pulsacionAnterior;
      Serial.print("Tiempo entre pulsaciones: ");
      Serial.print(diferencia);
      Serial.println(" ms");
    }
    pulsacionAnterior = momentoPulsacion;
  }
}
```

### Reto 4 — Dos botones, dos interrupciones
```cpp
const int PIN_BTN1 = 14, PIN_BTN2 = 27;
const int PIN_LED1 = 23, PIN_LED2 = 22;

volatile bool flag1 = false, flag2 = false;
bool estado1 = false, estado2 = false;

void IRAM_ATTR isr1() { flag1 = true; }
void IRAM_ATTR isr2() { flag2 = true; }

void setup() {
  pinMode(PIN_BTN1, INPUT_PULLUP);
  pinMode(PIN_BTN2, INPUT_PULLUP);
  pinMode(PIN_LED1, OUTPUT);
  pinMode(PIN_LED2, OUTPUT);
  attachInterrupt(digitalPinToInterrupt(PIN_BTN1), isr1, FALLING);
  attachInterrupt(digitalPinToInterrupt(PIN_BTN2), isr2, FALLING);
}

void loop() {
  if (flag1) { flag1 = false; delay(50); estado1 = !estado1; digitalWrite(PIN_LED1, estado1); }
  if (flag2) { flag2 = false; delay(50); estado2 = !estado2; digitalWrite(PIN_LED2, estado2); }
}
```

### Reto 5 — Interrupción + millis
```cpp
const int PIN_LED_AUTO = 23;
const int PIN_LED_BTN = 22;
const int PIN_BOTON = 14;

bool estadoAuto = false;
unsigned long anteriorAuto = 0;
const long intervaloAuto = 500;

volatile bool flag = false;
bool estadoBtn = false;

void IRAM_ATTR isr() { flag = true; }

void setup() {
  pinMode(PIN_LED_AUTO, OUTPUT);
  pinMode(PIN_LED_BTN, OUTPUT);
  pinMode(PIN_BOTON, INPUT_PULLUP);
  attachInterrupt(digitalPinToInterrupt(PIN_BOTON), isr, FALLING);
}

void loop() {
  unsigned long ahora = millis();
  if (ahora - anteriorAuto >= intervaloAuto) {
    anteriorAuto = ahora;
    estadoAuto = !estadoAuto;
    digitalWrite(PIN_LED_AUTO, estadoAuto);
  }
  if (flag) {
    flag = false;
    delay(50);
    estadoBtn = !estadoBtn;
    digitalWrite(PIN_LED_BTN, estadoBtn);
  }
}
```

### Reto 6 — Frecuencímetro
```cpp
const int PIN_BOTON = 14;
volatile int pulsos = 0;
unsigned long anteriorSeg = 0;

void IRAM_ATTR isr() { pulsos++; }

void setup() {
  Serial.begin(115200);
  pinMode(PIN_BOTON, INPUT_PULLUP);
  attachInterrupt(digitalPinToInterrupt(PIN_BOTON), isr, FALLING);
}

void loop() {
  if (millis() - anteriorSeg >= 1000) {
    anteriorSeg = millis();
    int freq = pulsos;
    pulsos = 0;
    Serial.print("Frecuencia: ");
    Serial.print(freq);
    Serial.println(" pulsaciones/s");
  }
}
```

### Reto 7 — Detach y re-attach
```cpp
const int PIN_BOTON = 14;
const int PIN_LED = 23;

volatile bool flag = false;
volatile int contador = 0;
bool estado = false;
bool interrupcionActiva = true;

void IRAM_ATTR isr() {
  flag = true;
  contador++;
}

void setup() {
  Serial.begin(115200);
  pinMode(PIN_BOTON, INPUT_PULLUP);
  pinMode(PIN_LED, OUTPUT);
  attachInterrupt(digitalPinToInterrupt(PIN_BOTON), isr, FALLING);
  Serial.println("Interrupcion activa");
}

void loop() {
  if (flag) {
    flag = false;
    delay(50);
    estado = !estado;
    digitalWrite(PIN_LED, estado);
    Serial.print("Pulsacion #"); Serial.println(contador);

    if (contador >= 5 && interrupcionActiva) {
      detachInterrupt(digitalPinToInterrupt(PIN_BOTON));
      interrupcionActiva = false;
      Serial.println("Interrupcion DESACTIVADA (3 segundos)");
      delay(3000);
      attachInterrupt(digitalPinToInterrupt(PIN_BOTON), isr, FALLING);
      interrupcionActiva = true;
      contador = 0;
      Serial.println("Interrupcion REACTIVADA");
    }
  }
}
```
## Lección 13: Librerías y sensores

### Reto 1 — Fahrenheit
```cpp
#include <DHT.h>

const int PIN_DHT = 15;
DHT dht(PIN_DHT, DHT22);

void setup() {
  Serial.begin(115200);
  dht.begin();
  delay(2000);
}

void loop() {
  float tempC = dht.readTemperature();
  float tempF = tempC * 9.0 / 5.0 + 32.0;
  float hum = dht.readHumidity();

  if (!isnan(tempC) && !isnan(hum)) {
    Serial.print("Temperatura: ");
    Serial.print(tempC, 1);
    Serial.print(" C / ");
    Serial.print(tempF, 1);
    Serial.print(" F  |  Humedad: ");
    Serial.print(hum, 1);
    Serial.println(" %");
  }
  delay(2000);
}
```

### Reto 2 — Distancia en metros
```cpp
const int PIN_TRIG = 5;
const int PIN_ECHO = 18;

void setup() {
  Serial.begin(115200);
  pinMode(PIN_TRIG, OUTPUT);
  pinMode(PIN_ECHO, INPUT);
}

void loop() {
  digitalWrite(PIN_TRIG, LOW);
  delayMicroseconds(2);
  digitalWrite(PIN_TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(PIN_TRIG, LOW);

  long duracion = pulseIn(PIN_ECHO, HIGH);
  float distCm = duracion * 0.0343 / 2.0;
  float distM = distCm / 100.0;

  Serial.print("Distancia: ");
  Serial.print(distCm, 1);
  Serial.print(" cm (");
  Serial.print(distM, 2);
  Serial.println(" m)");
  delay(200);
}
```

### Reto 3 — Alarma de proximidad
```cpp
const int PIN_TRIG = 5;
const int PIN_ECHO = 18;
const int PIN_LED  = 23;

void setup() {
  Serial.begin(115200);
  pinMode(PIN_TRIG, OUTPUT);
  pinMode(PIN_ECHO, INPUT);
  pinMode(PIN_LED, OUTPUT);
}

float medirDistancia() {
  digitalWrite(PIN_TRIG, LOW);
  delayMicroseconds(2);
  digitalWrite(PIN_TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(PIN_TRIG, LOW);
  long duracion = pulseIn(PIN_ECHO, HIGH);
  return duracion * 0.0343 / 2.0;
}

void loop() {
  float dist = medirDistancia();
  Serial.print("Dist: ");
  Serial.print(dist, 1);
  Serial.println(" cm");

  if (dist < 10) {
    digitalWrite(PIN_LED, HIGH);  // Fijo
  } else if (dist < 20) {
    digitalWrite(PIN_LED, HIGH);  // Parpadeo rápido
    delay(50);
    digitalWrite(PIN_LED, LOW);
    delay(50);
  } else {
    digitalWrite(PIN_LED, LOW);
  }
  delay(100);
}
```

### Reto 4 — Sensación térmica
```cpp
#include <DHT.h>

const int PIN_DHT = 15;
DHT dht(PIN_DHT, DHT22);

void setup() {
  Serial.begin(115200);
  dht.begin();
  delay(2000);
}

void loop() {
  float temp = dht.readTemperature();
  float hum = dht.readHumidity();

  if (!isnan(temp) && !isnan(hum)) {
    float heatIndex = dht.computeHeatIndex(temp, hum, false);
    Serial.print("Temp: ");
    Serial.print(temp, 1);
    Serial.print(" C | Hum: ");
    Serial.print(hum, 1);
    Serial.print(" % | Sensacion: ");
    Serial.print(heatIndex, 1);
    Serial.println(" C");
  }
  delay(2000);
}
```

### Reto 5 — Registro de máximos
```cpp
#include <DHT.h>

const int PIN_DHT = 15;
DHT dht(PIN_DHT, DHT22);
float tempMin = 100.0;
float tempMax = -40.0;

void setup() {
  Serial.begin(115200);
  dht.begin();
  delay(2000);
}

void loop() {
  float temp = dht.readTemperature();
  if (!isnan(temp)) {
    if (temp < tempMin) tempMin = temp;
    if (temp > tempMax) tempMax = temp;

    Serial.print("Actual: ");
    Serial.print(temp, 1);
    Serial.print(" C | Min: ");
    Serial.print(tempMin, 1);
    Serial.print(" C | Max: ");
    Serial.print(tempMax, 1);
    Serial.println(" C");
  }
  delay(2000);
}
```

### Reto 6 — Sensor combinado con LCD
```cpp
#include <DHT.h>
#include <LiquidCrystal_I2C.h>

const int PIN_DHT = 15;
DHT dht(PIN_DHT, DHT22);
LiquidCrystal_I2C lcd(0x27, 16, 2);

void setup() {
  Serial.begin(115200);
  dht.begin();
  lcd.init();
  lcd.backlight();
  lcd.setCursor(0, 0);
  lcd.print("Iniciando...");
  delay(2000);
}

void loop() {
  float temp = dht.readTemperature();
  float hum = dht.readHumidity();

  if (!isnan(temp) && !isnan(hum)) {
    lcd.clear();
    lcd.setCursor(0, 0);
    lcd.print("Temp: ");
    lcd.print(temp, 1);
    lcd.print(" C");
    lcd.setCursor(0, 1);
    lcd.print("Hum:  ");
    lcd.print(hum, 1);
    lcd.print(" %");
  }
  delay(2000);
}
```

diagram.json para LCD I2C:
```json
{
  "version": 1,
  "author": "Curso ESP32",
  "editor": "wokwi",
  "parts": [
    {"type": "board-esp32-devkit-c-v4", "id": "esp", "top": 0, "left": 0, "attrs": {}},
    {"type": "wokwi-dht22", "id": "dht1", "top": 200, "left": 80, "attrs": {}},
    {"type": "wokwi-lcd1602", "id": "lcd1", "top": 180, "left": 280, "attrs": {"pins": "i2c"}}
  ],
  "connections": [
    ["dht1:VCC", "esp:3V3", "red", []],
    ["dht1:SDA", "esp:15", "green", []],
    ["dht1:GND", "esp:GND.1", "black", []],
    ["lcd1:VCC", "esp:5V", "red", []],
    ["lcd1:GND", "esp:GND.2", "black", []],
    ["lcd1:SDA", "esp:21", "blue", []],
    ["lcd1:SCL", "esp:22", "purple", []]
  ]
}
```

### Reto 7 — Radar de distancia
```cpp
const int PIN_TRIG = 5;
const int PIN_ECHO = 18;

void setup() {
  Serial.begin(115200);
  pinMode(PIN_TRIG, OUTPUT);
  pinMode(PIN_ECHO, INPUT);
}

float medirDistancia() {
  digitalWrite(PIN_TRIG, LOW);
  delayMicroseconds(2);
  digitalWrite(PIN_TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(PIN_TRIG, LOW);
  long dur = pulseIn(PIN_ECHO, HIGH);
  return dur * 0.0343 / 2.0;
}

void loop() {
  float dist = medirDistancia();
  int barras = constrain(dist, 0, 100) / 2;  // Max 50 caracteres

  Serial.print(dist, 1);
  Serial.print(" cm\t|");
  for (int i = 0; i < barras; i++) {
    Serial.print("=");
  }
  Serial.println();
  delay(200);
}
```

---

## Lección 14: Estructuras y clases básicas

### Reto 1 — Método toggle
Añadir a la clase Led:
```cpp
void toggle() {
  estado = !estado;
  digitalWrite(pin, estado ? HIGH : LOW);
}
```
Uso: `ledRojo.toggle();`

### Reto 2 — Struct sensor
```cpp
struct SensorInfo {
  String nombre;
  int pin;
  float ultimaLectura;
};

void setup() {
  Serial.begin(115200);

  SensorInfo temp = {"Temperatura", 15, 25.3};
  SensorInfo hum  = {"Humedad", 15, 60.5};

  Serial.print("Sensor: "); Serial.print(temp.nombre);
  Serial.print(", Pin: "); Serial.print(temp.pin);
  Serial.print(", Lectura: "); Serial.println(temp.ultimaLectura);

  Serial.print("Sensor: "); Serial.print(hum.nombre);
  Serial.print(", Pin: "); Serial.print(hum.pin);
  Serial.print(", Lectura: "); Serial.println(hum.ultimaLectura);
}

void loop() {}
```

### Reto 3 — Array de objetos
```cpp
class Led {
private:
  int pin;
  bool estado;
  unsigned long intervalo;
  unsigned long ultimoCambio;
public:
  Led(int p, unsigned long i) : pin(p), estado(false), intervalo(i), ultimoCambio(0) {}
  void iniciar() { pinMode(pin, OUTPUT); }
  void actualizar() {
    if (millis() - ultimoCambio >= intervalo) {
      ultimoCambio = millis();
      estado = !estado;
      digitalWrite(pin, estado);
    }
  }
};

Led leds[] = { Led(23, 500), Led(22, 1000), Led(21, 250) };
const int NUM_LEDS = 3;

void setup() {
  for (int i = 0; i < NUM_LEDS; i++) {
    leds[i].iniciar();
  }
}

void loop() {
  for (int i = 0; i < NUM_LEDS; i++) {
    leds[i].actualizar();
  }
}
```

### Reto 4 — Clase Boton
```cpp
class Boton {
private:
  int pin;
  bool lecturaAnterior;
  unsigned long ultimoRebote;
  const int RETARDO = 50;
public:
  Boton(int p) : pin(p), lecturaAnterior(HIGH), ultimoRebote(0) {}
  void iniciar() { pinMode(pin, INPUT_PULLUP); }
  bool fuePulsado() {
    bool lectura = digitalRead(pin);
    bool pulsado = false;
    if (lectura != lecturaAnterior) ultimoRebote = millis();
    if ((millis() - ultimoRebote) > RETARDO) {
      if (lectura == LOW && lecturaAnterior == HIGH) pulsado = true;
    }
    lecturaAnterior = lectura;
    return pulsado;
  }
};

class Led {
private:
  int pin;
  bool estado;
public:
  Led(int p) : pin(p), estado(false) {}
  void iniciar() { pinMode(pin, OUTPUT); }
  void toggle() { estado = !estado; digitalWrite(pin, estado); }
};

Boton boton(14);
Led led(23);

void setup() {
  boton.iniciar();
  led.iniciar();
}

void loop() {
  if (boton.fuePulsado()) {
    led.toggle();
  }
}
```

### Reto 5 — Método de información
Añadir a la clase Led:
```cpp
void info() {
  Serial.print("Led pin ");
  Serial.print(pin);
  Serial.print(": ");
  Serial.print(estado ? "ENCENDIDO" : "APAGADO");
  Serial.print(", intervalo ");
  Serial.print(intervalo);
  Serial.println(" ms");
}
```

### Reto 6 — Clase Semaforo
```cpp
class Led {
private:
  int pin;
public:
  Led() : pin(0) {}
  Led(int p) : pin(p) {}
  void iniciar() { pinMode(pin, OUTPUT); }
  void encender() { digitalWrite(pin, HIGH); }
  void apagar() { digitalWrite(pin, LOW); }
};

class Semaforo {
private:
  Led rojo, amarillo, verde;
  int fase;
  unsigned long tiempoFase;
  unsigned long duraciones[3];
public:
  Semaforo(int pR, int pA, int pV) : rojo(pR), amarillo(pA), verde(pV), fase(0), tiempoFase(0) {
    duraciones[0] = 3000;  // Rojo
    duraciones[1] = 1000;  // Amarillo
    duraciones[2] = 2000;  // Verde
  }
  void iniciar() {
    rojo.iniciar();
    amarillo.iniciar();
    verde.iniciar();
    tiempoFase = millis();
    rojo.encender();
  }
  void actualizar() {
    if (millis() - tiempoFase >= duraciones[fase]) {
      tiempoFase = millis();
      rojo.apagar(); amarillo.apagar(); verde.apagar();
      fase = (fase + 1) % 3;
      switch (fase) {
        case 0: rojo.encender(); break;
        case 1: amarillo.encender(); break;
        case 2: verde.encender(); break;
      }
    }
  }
};

Semaforo semaforo(23, 21, 22);

void setup() { semaforo.iniciar(); }
void loop() { semaforo.actualizar(); }
```

### Reto 7 — Struct con función
```cpp
#include <math.h>

struct Punto {
  float x;
  float y;
};

float distancia(Punto a, Punto b) {
  return sqrt(pow(b.x - a.x, 2) + pow(b.y - a.y, 2));
}

void setup() {
  Serial.begin(115200);

  Punto p1 = {0.0, 0.0};
  Punto p2 = {3.0, 4.0};

  Serial.print("Distancia entre (");
  Serial.print(p1.x, 0); Serial.print(","); Serial.print(p1.y, 0);
  Serial.print(") y (");
  Serial.print(p2.x, 0); Serial.print(","); Serial.print(p2.y, 0);
  Serial.print(") = ");
  Serial.println(distancia(p1, p2), 2);
}

void loop() {}
```

---

## Lección 15: ESP32 — WiFi, servidor web, Bluetooth y deep sleep

### Reto 1 — Mostrar info WiFi
```cpp
#include <WiFi.h>

const char* SSID = "Wokwi-GUEST";
const char* PASSWORD = "";

void setup() {
  Serial.begin(115200);
  WiFi.begin(SSID, PASSWORD);
  while (WiFi.status() != WL_CONNECTED) { delay(500); Serial.print("."); }

  Serial.println("\n--- Info WiFi ---");
  Serial.print("Red: "); Serial.println(WiFi.SSID());
  Serial.print("IP: "); Serial.println(WiFi.localIP());
  Serial.print("RSSI: "); Serial.print(WiFi.RSSI()); Serial.println(" dBm");
  Serial.print("MAC: "); Serial.println(WiFi.macAddress());
}

void loop() {}
```

### Reto 2 — Página personalizada
Modificar `generarHTML()` para incluir:
```cpp
html += "<p>Servidor de Juan - Activo: ";
html += String(millis() / 1000);
html += " s</p>";
```

### Reto 3 — Dos LEDs desde la web
```cpp
#include <WiFi.h>
#include <WebServer.h>

const char* SSID = "Wokwi-GUEST";
const char* PASSWORD = "";
const int LED1 = 23;
const int LED2 = 22;

WebServer servidor(80);

String pagina() {
  bool e1 = digitalRead(LED1);
  bool e2 = digitalRead(LED2);
  String h = "<html><body><h1>Control 2 LEDs</h1>";
  h += "<h2>LED 1: " + String(e1 ? "ON" : "OFF") + "</h2>";
  h += "<a href='/led1on'><button>ON</button></a> ";
  h += "<a href='/led1off'><button>OFF</button></a><br><br>";
  h += "<h2>LED 2: " + String(e2 ? "ON" : "OFF") + "</h2>";
  h += "<a href='/led2on'><button>ON</button></a> ";
  h += "<a href='/led2off'><button>OFF</button></a>";
  h += "</body></html>";
  return h;
}

void setup() {
  Serial.begin(115200);
  pinMode(LED1, OUTPUT);
  pinMode(LED2, OUTPUT);
  WiFi.begin(SSID, PASSWORD);
  while (WiFi.status() != WL_CONNECTED) delay(500);
  Serial.print("IP: "); Serial.println(WiFi.localIP());

  servidor.on("/", []() { servidor.send(200, "text/html", pagina()); });
  servidor.on("/led1on", []() { digitalWrite(LED1, HIGH); servidor.send(200, "text/html", pagina()); });
  servidor.on("/led1off", []() { digitalWrite(LED1, LOW); servidor.send(200, "text/html", pagina()); });
  servidor.on("/led2on", []() { digitalWrite(LED2, HIGH); servidor.send(200, "text/html", pagina()); });
  servidor.on("/led2off", []() { digitalWrite(LED2, LOW); servidor.send(200, "text/html", pagina()); });
  servidor.begin();
}

void loop() { servidor.handleClient(); }
```

### Reto 4 — Sensor en la web
```cpp
#include <WiFi.h>
#include <WebServer.h>

const char* SSID = "Wokwi-GUEST";
const char* PASSWORD = "";
const int PIN_POT = 34;

WebServer servidor(80);

void setup() {
  Serial.begin(115200);
  pinMode(PIN_POT, INPUT);
  WiFi.begin(SSID, PASSWORD);
  while (WiFi.status() != WL_CONNECTED) delay(500);
  Serial.print("IP: "); Serial.println(WiFi.localIP());

  servidor.on("/", []() {
    int valor = analogRead(PIN_POT);
    int pct = map(valor, 0, 4095, 0, 100);
    String html = "<html><head><meta http-equiv='refresh' content='2'></head>";
    html += "<body><h1>Potenciometro</h1>";
    html += "<p>Valor ADC: " + String(valor) + "</p>";
    html += "<p>Porcentaje: " + String(pct) + "%</p>";
    html += "</body></html>";
    servidor.send(200, "text/html", html);
  });
  servidor.begin();
}

void loop() { servidor.handleClient(); }
```

### Reto 5 — Contador de despertares
```cpp
const int PIN_LED = 23;

RTC_DATA_ATTR int contador = 0;  // Sobrevive al deep sleep

void setup() {
  Serial.begin(115200);
  pinMode(PIN_LED, OUTPUT);
  delay(500);

  contador++;
  Serial.print("Despertar #");
  Serial.println(contador);

  // Parpadear para indicar despertar
  for (int i = 0; i < contador && i < 10; i++) {
    digitalWrite(PIN_LED, HIGH); delay(100);
    digitalWrite(PIN_LED, LOW); delay(100);
  }

  Serial.println("Durmiendo 3 segundos...");
  esp_sleep_enable_timer_wakeup(3000000);  // 3 s
  Serial.flush();
  esp_deep_sleep_start();
}

void loop() {}
```

### Reto 6 — API REST
```cpp
#include <WiFi.h>
#include <WebServer.h>

const char* SSID = "Wokwi-GUEST";
const char* PASSWORD = "";
const int PIN_LED = 23;
bool estadoLed = false;

WebServer servidor(80);

void setup() {
  Serial.begin(115200);
  pinMode(PIN_LED, OUTPUT);
  WiFi.begin(SSID, PASSWORD);
  while (WiFi.status() != WL_CONNECTED) delay(500);
  Serial.print("IP: "); Serial.println(WiFi.localIP());

  servidor.on("/api/status", []() {
    String json = "{\"led\":" + String(estadoLed ? "true" : "false");
    json += ",\"uptime\":" + String(millis() / 1000);
    json += ",\"rssi\":" + String(WiFi.RSSI()) + "}";
    servidor.send(200, "application/json", json);
  });

  servidor.on("/api/toggle", []() {
    estadoLed = !estadoLed;
    digitalWrite(PIN_LED, estadoLed);
    String json = "{\"led\":" + String(estadoLed ? "true" : "false") + "}";
    servidor.send(200, "application/json", json);
  });

  servidor.begin();
}

void loop() { servidor.handleClient(); }
```

### Reto 7 — Deep sleep con botón
```cpp
const int PIN_LED = 23;
const int PIN_BOTON = 14;

void setup() {
  Serial.begin(115200);
  pinMode(PIN_LED, OUTPUT);
  pinMode(PIN_BOTON, INPUT_PULLUP);
  delay(500);

  Serial.println("Despierto! Encendiendo LED 2 segundos...");
  digitalWrite(PIN_LED, HIGH);
  delay(2000);
  digitalWrite(PIN_LED, LOW);

  Serial.println("Configurando despertar por boton (GPIO 14)...");
  esp_sleep_enable_ext0_wakeup(GPIO_NUM_14, 0);  // 0 = LOW para despertar

  Serial.println("Entrando en deep sleep...");
  Serial.flush();
  esp_deep_sleep_start();
}

void loop() {}
```

---

## Lección 16: Proyecto final integrador

### Reto 1 — Fahrenheit en la web
Dentro de `generarPaginaPrincipal()`, reemplazar la tarjeta de temperatura por:
```cpp
float tempF = temperatura * 9.0 / 5.0 + 32.0;
html += "<span class='valor temp'>" + String(temperatura, 1) + "</span>";
html += "<span class='unidad'> °C / " + String(tempF, 1) + " °F</span>";
```

### Reto 2 — Umbral configurable
Cambiar `TEMP_ALERTA` a variable (no const):
```cpp
float tempAlerta = 30.0;
```
Añadir ruta:
```cpp
servidor.on("/umbral", []() {
  if (servidor.hasArg("valor")) {
    tempAlerta = servidor.arg("valor").toFloat();
    servidor.send(200, "text/html", "Umbral cambiado a " + String(tempAlerta, 1) + " C. <a href='/'>Volver</a>");
  } else {
    servidor.send(400, "text/html", "Usa /umbral?valor=35");
  }
});
```

### Reto 3 — Historial de lecturas
```cpp
const int MAX_HISTORIAL = 10;
float histTemp[MAX_HISTORIAL];
float histHum[MAX_HISTORIAL];
int indiceHist = 0;
int totalHist = 0;

// En leerSensor(), después de lectura válida:
histTemp[indiceHist] = temperatura;
histHum[indiceHist] = humedad;
indiceHist = (indiceHist + 1) % MAX_HISTORIAL;
if (totalHist < MAX_HISTORIAL) totalHist++;

// En generarPaginaPrincipal(), añadir tabla:
html += "<div class='card'><h2>Historial</h2><table style='width:100%'>";
html += "<tr><th>#</th><th>Temp</th><th>Hum</th></tr>";
for (int i = 0; i < totalHist; i++) {
  int idx = (indiceHist - totalHist + i + MAX_HISTORIAL) % MAX_HISTORIAL;
  html += "<tr><td>" + String(i + 1) + "</td>";
  html += "<td>" + String(histTemp[idx], 1) + " C</td>";
  html += "<td>" + String(histHum[idx], 1) + " %</td></tr>";
}
html += "</table></div>";
```

### Reto 4 — Sensación térmica
```cpp
// En leerSensor():
float heatIndex = dht.computeHeatIndex(temperatura, humedad, false);

// En generarPaginaPrincipal(), añadir tarjeta:
html += "<div class='card ok'><h2>Sensacion Termica</h2>";
html += "<span class='valor' style='color:#ffa502;'>" + String(heatIndex, 1) + "</span>";
html += "<span class='unidad'> °C</span></div>";
```

### Reto 5 — Página de estadísticas
```cpp
float tempMin = 100.0, tempMax = -40.0;
float humMin = 100.0, humMax = 0.0;

// En leerSensor():
if (temperatura < tempMin) tempMin = temperatura;
if (temperatura > tempMax) tempMax = temperatura;
if (humedad < humMin) humMin = humedad;
if (humedad > humMax) humMax = humedad;

// Nueva ruta:
servidor.on("/stats", []() {
  String html = "<html><head><meta charset='UTF-8'></head><body>";
  html += "<h1>Estadisticas</h1>";
  html += "<p>Temp min: " + String(tempMin, 1) + " C</p>";
  html += "<p>Temp max: " + String(tempMax, 1) + " C</p>";
  html += "<p>Hum min: " + String(humMin, 1) + " %</p>";
  html += "<p>Hum max: " + String(humMax, 1) + " %</p>";
  html += "<p>Lecturas: " + String(totalLecturas) + "</p>";
  html += "<p>Uptime: " + String(millis()/1000) + " s</p>";
  html += "<p><a href='/'>Volver</a></p></body></html>";
  servidor.send(200, "text/html", html);
});
```

### Reto 6 — Gráfico ASCII por API
```cpp
const int MAX_GRAFICO = 20;
float histGrafico[MAX_GRAFICO];
int idxGrafico = 0;
int totalGrafico = 0;

// En leerSensor(), guardar:
histGrafico[idxGrafico] = temperatura;
idxGrafico = (idxGrafico + 1) % MAX_GRAFICO;
if (totalGrafico < MAX_GRAFICO) totalGrafico++;

// Ruta:
servidor.on("/api/grafico", []() {
  String texto = "=== Grafico de Temperatura ===\n\n";
  for (int i = 0; i < totalGrafico; i++) {
    int idx = (idxGrafico - totalGrafico + i + MAX_GRAFICO) % MAX_GRAFICO;
    float t = histGrafico[idx];
    int barras = constrain((int)t, 0, 50);
    texto += String(t, 1) + " |";
    for (int j = 0; j < barras; j++) texto += "#";
    texto += "\n";
  }
  servidor.send(200, "text/plain", texto);
});
```

### Reto 7 — Modo automático con LED RGB
```cpp
const int PIN_ROJO  = 23;
const int PIN_VERDE = 22;
const int PIN_AZUL  = 21;
String colorActual = "ninguno";

// En setup():
pinMode(PIN_ROJO, OUTPUT);
pinMode(PIN_VERDE, OUTPUT);
pinMode(PIN_AZUL, OUTPUT);

// En leerSensor(), reemplazar alerta LED:
digitalWrite(PIN_ROJO, LOW);
digitalWrite(PIN_VERDE, LOW);
digitalWrite(PIN_AZUL, LOW);
if (temperatura < 20.0) {
  digitalWrite(PIN_AZUL, HIGH);
  colorActual = "Azul (frio)";
} else if (temperatura <= 30.0) {
  digitalWrite(PIN_VERDE, HIGH);
  colorActual = "Verde (comodo)";
} else {
  digitalWrite(PIN_ROJO, HIGH);
  colorActual = "Rojo (caliente)";
}

// En generarPaginaPrincipal():
html += "<div class='card'><h2>Estado LED</h2>";
html += "<p>" + colorActual + "</p></div>";
```

### Reto 8 — Deep sleep cuando no hay clientes
```cpp
RTC_DATA_ATTR unsigned long totalLecturasRTC = 0;
unsigned long ultimaPeticion = 0;
const unsigned long TIMEOUT_SLEEP = 60000;  // 60 s

// En cada handle:
void handleRaiz() {
  ultimaPeticion = millis();
  servidor.send(200, "text/html", generarPaginaPrincipal());
}

// Al final de loop():
void loop() {
  leerSensor();
  servidor.handleClient();

  if (millis() - ultimaPeticion > TIMEOUT_SLEEP && ultimaPeticion > 0) {
    Serial.println("Sin clientes. Entrando en deep sleep 30 s...");
    totalLecturasRTC = totalLecturas;
    esp_sleep_enable_timer_wakeup(30000000);
    Serial.flush();
    esp_deep_sleep_start();
  }
}

// En setup(), restaurar:
totalLecturas = totalLecturasRTC;
```
