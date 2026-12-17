# Curso de C++ para Arduino IDE con ESP32

> Aprende a programar microcontroladores desde cero, con teoría justa y mucha práctica.

---

## Mapa del curso

| #  | Lección                          | Dificultad          | Tiempo estimado | Requisitos previos       |
|----|----------------------------------|---------------------|-----------------|--------------------------|
| 01 | Salidas digitales (LED)          | Básico              | 45–60 min       | Ninguno                  |
| 02 | Variables, tipos y constantes    | Básico              | 45–60 min       | Lección 01               |
| 03 | Condicionales y operadores       | Básico              | 60 min          | Lecciones 01–02          |
| 04 | Bucles (for, while)              | Básico              | 60 min          | Lecciones 01–03          |
| 05 | Funciones propias                | Básico–Intermedio   | 60 min          | Lecciones 01–04          |
| 06 | Entradas digitales (pulsadores)  | Intermedio          | 60–90 min       | Lecciones 01–05          |
| 07 | Monitor serie y depuración       | Intermedio          | 45–60 min       | Lecciones 01–02          |
| 08 | Entradas analógicas (ADC)        | Intermedio          | 60 min          | Lecciones 01–07          |
| 09 | PWM (brillo, servos, buzzer)     | Intermedio          | 60–90 min       | Lecciones 01–08          |
| 10 | Arrays y cadenas de texto        | Intermedio          | 60–90 min       | Lecciones 01–05          |
| 11 | Temporización con millis()       | Intermedio–Avanzado | 60–90 min       | Lecciones 01–07          |
| 12 | Interrupciones                   | Avanzado            | 60–90 min       | Lecciones 01–11          |
| 13 | Librerías y sensores             | Intermedio–Avanzado | 90–120 min      | Lecciones 01–09          |
| 14 | Estructuras y clases básicas     | Avanzado            | 90 min          | Lecciones 01–10          |
| 15 | ESP32: WiFi, web, BT, sleep      | Avanzado            | 120+ min        | Lecciones 01–14          |
| 16 | Proyecto final integrador        | Avanzado            | 180+ min        | Todas las anteriores     |

---

## Ruta recomendada según tu nivel

### Principiante absoluto (nunca programé)
Empieza por la **Lección 01** y sigue el orden numérico. Cada lección construye sobre la anterior.

### Ya hice parpadear un LED
Haz el test de nivel de abajo. Probablemente puedas saltar a la **Lección 02 o 03**.

### Sé programar pero no conozco Arduino/ESP32
Lee la **Guía de uso** (00-GUIA-DE-USO.md) y empieza por la **Lección 06** o **07**. Vuelve atrás solo si algo no te queda claro.

### Conozco Arduino pero no ESP32
Ve directo a la **Lección 09** (PWM en ESP32 es distinto) y luego la **Lección 15** (WiFi, Bluetooth, sleep).

---

## Test de nivel

Responde estas 10 preguntas. Anota cuántas aciertas y mira la recomendación al final.

**1.** ¿Qué hace la función `setup()` en un programa de Arduino?

a) Se ejecuta en bucle infinito  
b) Configura el WiFi automáticamente  
c) Se ejecuta una sola vez al inicio  
d) Apaga la placa tras 10 segundos  

**2.** ¿Qué ocurre en un pin digital cuando escribes HIGH en el ESP32?

a) Se pone a 3,3 V (voltaje lógico alto del ESP32)  
b) Se pone siempre a 5 V  
c) Se desconecta internamente  
d) Depende de la resistencia externa  

**3.** Si necesitas guardar el número 3,14 en una variable, ¿qué tipo usas?

a) `int`  
b) `bool`  
c) `byte`  
d) `float`  

**4.** ¿Qué imprime este código? `if (10 == 5) { Serial.println("Sí"); } else { Serial.println("No"); }`

a) "Sí"  
b) Un error de compilación  
c) Nada  
d) "No"  

**5.** ¿Cuántas veces se ejecuta este bucle? `for (int i = 0; i < 5; i++) { }`

a) 4 veces  
b) 6 veces  
c) 5 veces  
d) Infinitas veces  

**6.** Si configuras un pin como `INPUT_PULLUP` y no hay nada conectado, ¿qué valor lees?

a) LOW (0)  
b) Un valor aleatorio  
c) Siempre da error  
d) HIGH (1)  

**7.** ¿Qué resolución tiene el ADC del ESP32?

a) 8 bits (0–255), igual que Arduino Uno  
b) 16 bits (0–65535)  
c) 10 bits (0–1023)  
d) 12 bits (0–4095)  

**8.** ¿Por qué es problemático usar `delay(1000)` en programas con múltiples tareas?

a) Consume demasiada memoria RAM  
b) Solo funciona en Arduino Uno, no en ESP32  
c) Bloquea todo el programa durante ese tiempo: no puedes leer botones ni hacer nada más  
d) Hace que el LED parpadee demasiado rápido  

**9.** ¿Qué pines del ESP32 NO debes usar como GPIO de propósito general?

a) GPIO 25 y GPIO 26  
b) GPIO 2 y GPIO 4  
c) GPIO 32 y GPIO 33  
d) GPIO 6 a GPIO 11 (conectados a la memoria flash)  

**10.** ¿Qué necesitas para usar WiFi en el ESP32 desde Arduino IDE?

a) Comprar un módulo WiFi externo  
b) Incluir la librería `WiFi.h` que ya viene integrada en el núcleo ESP32  
c) Cambiar el voltaje de la placa a 5 V  
d) Usar obligatoriamente el puerto serie a 9600 baudios  

---

<details><summary>Respuestas del test</summary>

| Pregunta | Respuesta correcta |
|----------|-------------------|
| 1        | c                 |
| 2        | a                 |
| 3        | d                 |
| 4        | d                 |
| 5        | c                 |
| 6        | d                 |
| 7        | d                 |
| 8        | c                 |
| 9        | d                 |
| 10       | b                 |

</details>

### ¿Por dónde empiezo?

| Aciertos | Recomendación                                    |
|----------|--------------------------------------------------|
| 0–2      | Empieza por la **Lección 01**. ¡Bienvenido!      |
| 3–5      | Empieza por la **Lección 03** (condicionales).    |
| 6–7      | Empieza por la **Lección 06** (entradas digitales).|
| 8–9      | Empieza por la **Lección 09** (PWM en ESP32).     |
| 10       | Ve directo a la **Lección 15** (WiFi y Bluetooth).|

---

## Archivos del curso

- **00-INDICE.md** — Este archivo. Mapa y test de nivel.
- **00-GUIA-DE-USO.md** — Cómo usar Wokwi, Arduino IDE y pasar al hardware real.
- **99-SOLUCIONES.md** — Soluciones de todos los retos. ¡No mires sin intentarlo primero!
- **lecciones/** — Carpeta con todas las lecciones (01 a 16).