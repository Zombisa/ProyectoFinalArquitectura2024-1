# Sistema de Seguridad y Monitoreo Ambiental con Arduino

Proyecto final de **Arquitectura Computacional (2024-1)**, Universidad del Cauca.

Es un sistema embebido para **Arduino Mega** que protege el acceso con contraseña y monitorea en tiempo real la temperatura, la humedad, la luz y el campo magnético. Activa una alarma cuando algún valor supera los umbrales configurados. Está modelado como una **máquina de estados finitos** y usa **tareas asíncronas** para no bloquear el microcontrolador.

**[Probar la simulación en Wokwi](https://wokwi.com/projects/399619002793379841)**

---

## Funcionalidades

- **Acceso con contraseña** desde un teclado matricial 4x4. Tras 3 intentos fallidos, el sistema se bloquea durante 10 segundos.
- **Menú de configuración** en la pantalla LCD para ajustar los umbrales de temperatura, luz y campo magnético.
- **Monitoreo ambiental**: muestra en el LCD la temperatura, la humedad y el nivel de luz.
- **Monitoreo de eventos**: mide la intensidad del campo magnético con un sensor de efecto Hall.
- **Alarma** con buzzer y LED RGB cuando se supera un umbral.
- **Retroalimentación visual y sonora**: un LED de color y un tono distintos para cada estado.

## Máquina de estados

```mermaid
stateDiagram-v2
    [*] --> Inicio
    Inicio --> Config: Clave correcta
    Inicio --> Bloqueo: 3 intentos fallidos
    Bloqueo --> Inicio: 10 s
    Config --> MonAmbiental: Botón
    MonAmbiental --> MonEventos: 7 s
    MonAmbiental --> Config: Botón
    MonAmbiental --> Alarma: Temperatura o luz fuera de rango
    MonEventos --> MonAmbiental: 3 s
    MonEventos --> Config: Botón
    MonEventos --> Alarma: Campo magnético fuera de rango
    Alarma --> MonAmbiental: 4 s
    Alarma --> Inicio: Botón
```

## Tecnologías y componentes

**Lenguaje:** C++ (Arduino)

**Hardware:**
Arduino Mega · Pantalla LCD 16x2 · Teclado matricial 4x4 · Sensor DHT (temperatura y humedad) · Fotorresistencia · Sensor de efecto Hall · Buzzer · LED RGB · Pulsador

**Librerías:**
`StateMachineLib` · `AsyncTaskLib` · `LiquidCrystal` · `LiquidMenu` · `Keypad` · `DHT sensor library` · `OneButton`

**Documentación:** generada con [Doxygen](https://www.doxygen.nl/) (carpetas `html/` y `latex/`).

## Estructura del código

| Archivo | Contenido |
|---|---|
| `sketch/sketch.ino` | Punto de entrada: `setup()` y `loop()` |
| `sketch/stateMachine.h` | Definición de los estados, transiciones y acciones |
| `sketch/seguridad.h` | Lógica de la contraseña y del bloqueo |
| `sketch/menu.h` | Menú de configuración de umbrales |
| `sketch/monitor.h` | Lectura de sensores y detección de eventos |
| `sketch/utilidad.h` | Tareas asíncronas y la alarma |
| `sketch/variables.h` | Pines, constantes y variables globales |

## Cómo ejecutarlo

**En el simulador (lo más fácil):** abre el [proyecto en Wokwi](https://wokwi.com/projects/399619002793379841) y presiona el botón de iniciar simulación. La contraseña por defecto es `1234`.

**En hardware real:**
1. Instala las librerías de la lista anterior desde el gestor de librerías del IDE de Arduino.
2. Arma el circuito según `diagram.json`.
3. Abre `sketch/sketch.ino` y súbelo a un Arduino Mega.

## Autoras

- **Isabela Sánchez Saavedra**: [@Zombisa](https://github.com/Zombisa)
- **Isabela Mosquera Fernández**: [@isa0813](https://github.com/isa0813)
