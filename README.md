# Curso de C++ para Arduino IDE con ESP32

Curso práctico completo para aprender a programar microcontroladores ESP32 desde cero. 16 lecciones con teoría justa, mucha práctica y más de 100 ejercicios resueltos.

## Para quién es

- Principiantes sin experiencia previa en programación.
- Makers que quieran pasar de Arduino Uno a ESP32.
- Cualquiera que quiera aprender C++ aplicado a hardware real.

## Qué necesitas

- Un navegador web (para usar el simulador [Wokwi](https://wokwi.com)).
- Opcionalmente, una placa **ESP32 DevKit V4** y un cable USB con datos.
- No necesitas instalar nada para empezar.

## Estructura del curso

```
curso-esp32/
├── 00-INDICE.md              Mapa del curso y test de nivel
├── 00-GUIA-DE-USO.md         Cómo usar Wokwi y pasar a la placa real
├── 99-SOLUCIONES.md           Soluciones de todos los retos
└── lecciones/
    ├── 01-salidas-digitales.md
    ├── 02-variables-y-tipos.md
    ├── 03-condicionales.md
    ├── 04-bucles.md
    ├── 05-funciones.md
    ├── 06-entradas-digitales.md
    ├── 07-monitor-serie.md
    ├── 08-entradas-analogicas.md
    ├── 09-pwm.md
    ├── 10-arrays-y-cadenas.md
    ├── 11-millis.md
    ├── 12-interrupciones.md
    ├── 13-librerias-y-sensores.md
    ├── 14-estructuras-y-clases.md
    ├── 15-esp32-wifi-bt-sleep.md
    └── 16-proyecto-final.md
```

## Contenido de las lecciones

| #  | Tema | Dificultad | Tiempo |
|----|------|-----------|--------|
| 01 | Salidas digitales (LED, parpadeo) | Basico | 45-60 min |
| 02 | Variables, tipos de datos y constantes | Basico | 45-60 min |
| 03 | Condicionales (if/else) y operadores | Basico | 60 min |
| 04 | Bucles (for, while) | Basico | 60 min |
| 05 | Funciones propias | Basico-Intermedio | 60 min |
| 06 | Entradas digitales (pulsadores, debounce) | Intermedio | 60-90 min |
| 07 | Monitor serie y depuracion | Intermedio | 45-60 min |
| 08 | Entradas analogicas (ADC, potenciometro) | Intermedio | 60 min |
| 09 | PWM (brillo de LED, buzzer) | Intermedio | 60-90 min |
| 10 | Arrays y cadenas de texto | Intermedio | 60-90 min |
| 11 | Temporizacion con millis() | Intermedio-Avanzado | 60-90 min |
| 12 | Interrupciones | Avanzado | 60-90 min |
| 13 | Librerias y sensores (DHT22, HC-SR04, LCD) | Intermedio-Avanzado | 90-120 min |
| 14 | Estructuras y clases basicas | Avanzado | 90 min |
| 15 | ESP32: WiFi, servidor web, Bluetooth, sleep | Avanzado | 120+ min |
| 16 | Proyecto final integrador | Avanzado | 180+ min |

## Que incluye cada leccion

- **Objetivo** claro en 1-2 frases.
- **Repaso expres** para poder entrar sin haber hecho las anteriores.
- **Concepto** explicado con analogias cotidianas.
- **Montaje en Wokwi** con `diagram.json` completo para copiar y pegar.
- **Codigo de ejemplo** comentado y funcional, con explicacion linea por linea.
- **3 errores tipicos** de principiante con sintomas y solucion.
- **6-8 retos** en tres niveles (facil, medio, dificil) con pistas.
- **Mini test** de 5 preguntas con respuestas.

## Como empezar

1. Abre [00-INDICE.md](00-INDICE.md) y haz el **test de nivel** (10 preguntas).
2. Segun tu resultado, empieza por la leccion recomendada.
3. Si nunca programaste, ve directo a la **Leccion 01**.
4. Lee [00-GUIA-DE-USO.md](00-GUIA-DE-USO.md) para aprender a usar Wokwi.

## Reglas del curso

- Las soluciones estan en `99-SOLUCIONES.md`. Intenta resolver cada reto antes de mirar.
- Todo el codigo compila para ESP32 en Arduino IDE.
- Se senalan las diferencias entre ESP32 y Arduino Uno en cada leccion.
- Los `diagram.json` son validos para Wokwi con la placa `board-esp32-devkit-c-v4`.

## Licencia

Este proyecto esta bajo la licencia MIT. Ver [LICENSE.md](LICENSE.md).
