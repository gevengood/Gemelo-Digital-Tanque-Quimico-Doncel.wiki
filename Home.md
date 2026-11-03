# Gemelo Digital y Ecosistema IIoT: Control y Monitoreo de Nivel de Tanque Químico

**Universidad de La Sabana — Facultad de Ingeniería**  
**Asignatura:** Automatización Industrial e Internet Industrial de las Cosas (IIoT)  
**Autor:** Jorge Doncel  
**Entregable:** Actividad RA#3.2 — Digital Twin & IoT Ecosystem  
**Fecha:** Noviembre 3, 2026  

---

## Tabla de Contenido
1. [Resumen del Sistema y Objetivos de Ingeniería](#1-resumen-del-sistema-y-objetivos-de-ingeniería)
2. [Arquitectura del Gemelo Digital (Hardware, Red y Software)](#2-arquitectura-del-gemelo-digital-hardware-red-y-software)
3. [Diseño Lógico Combinacional y Diagnóstico de Fallas](#3-diseño-lógico-combinacional-y-diagnóstico-de-fallas)
4. [Implementación del Activo Virtual en CODESYS V3.5 (IEC 61131-3)](#4-implementación-del-activo-virtual-en-codesys-v35-iec-61131-3)
5. [Implementación del Activo Físico y Pasarela Modbus TCP (ESP32)](#5-implementación-del-activo-físico-y-pasarela-modbus-tcp-esp32)
6. [Ecosistema IoT en la Nube: Telemetría y Control Bidireccional (Ubidots)](#6-ecosistema-iot-en-la-nube-telemetría-y-control-bidireccional-ubidots)
7. [Validación Experimental y Pruebas del Sistema Integrado](#7-validación-experimental-y-pruebas-del-sistema-integrado)
8. [Viabilidad Económica: Prototipo vs. Solución Industrial Real](#8-viabilidad-económica-prototipo-vs-solución-industrial-real)
9. [Conclusiones](#9-conclusiones)
10. [Referencias Bibliográficas](#10-referencias-bibliográficas)

---

## 1. Resumen del Sistema y Objetivos de Ingeniería

### 1.1 Planteamiento del Problema Industrial
En la industria química y farmacéutica, el almacenamiento, mezcla y dosificación de reactivos líquidos en tanques de proceso exige esquemas de monitoreo continuo, control determinista y alta tolerancia a fallos de instrumentación. Un desbordamiento o fuga química acarrea consecuencias medioambientales, riesgos críticos de seguridad laboral y pérdidas considerables de reactivo.

El presente desarrollo responde a la interrogante central de automatización:
> *"¿Cómo puede utilizarse la automatización industrial y las tecnologías IIoT para crear un Gemelo Digital de un sistema de tanques químicos, reduciendo el desperdicio de fluido reactivo y optimizando la eficiencia energética del bombeo?"*

Se implementó un **Gemelo Digital completamente sincronizado y bidireccional**, compuesto por:
1. **Activo Físico:** Banco de pruebas gobernado por microcontrolador **ESP32 DevKit V1**, instrumentado con entradas digitales en configuración *Active-High* (resistencias *Pull-Down* de 10 kΩ) para simulación de sensores de nivel y mandos de marcha/paro, junto a un arreglo de diodos LED de señalización alimentados con desacoplamiento de fuentes y tierra común (*GND unificado*).
2. **Activo Virtual:** PLC emulado en entorno industrial **CODESYS Control Win V3 x64** ejecutando lógica de contactos estándar **IEC 61131-3 (LD)** y una interfaz HMI gráfica (*CODESYS Visualization*) con representación animada en tiempo real.
3. **Protocolo de Comunicación Industrial:** Enlace determinista mediante **Modbus TCP** sobre red Wi-Fi local, donde CODESYS opera como **Modbus Client (Maestro)** y el ESP32 actúa como **Modbus Server (Esclavo)** en el puerto estándar 502.
4. **Capa IIoT en la Nube:** Telemetría en tiempo real y mando remoto bidireccional a través de la plataforma **Ubidots STEM** mediante peticiones seguras HTTP REST (publicación periódica de variables de proceso y lectura de parada remota de emergencia).

---

## 2. Arquitectura del Gemelo Digital (Hardware, Red y Software)

### 2.1 Diagrama de Bloques de Control y Arquitectura del Sistema

El sistema implementa el modelo canónico de teoría de control en lazo cerrado (*Closed-Loop Feedback Control*) acoplado al ecosistema de supervisión IIoT:

![Diagrama de Bloques de Control - Gemelo Digital](images/diagrama_bloques_control.png)

#### Descripción de Elementos del Lazo de Control:
1. **Entrada de Referencia r(t):** Consigna de operación del sistema (`START = 1`).
2. **Punto de Suma / Comparador (Σ):** Evalúa la discrepancia entre el estado deseado y la condición física realimentada `ym(t)`, generando el error de control `e(t)`.
3. **Controlador Lógico Gc(s) (CODESYS Control Win V3 x64):** Ejecuta cíclicamente la lógica de contactos (Ladder IEC 61131-3), manteniendo el autoenclavamiento de marcha/paro (`bAutoRunning`), corte preventivo de flujo en B3 y diagnóstico continuo de averías en instrumentación mediante la ecuación canónica mínima de Karnaugh `H5 = (B2 AND NOT B1) OR (B3 AND NOT B2)`. Genera la señal de control `u(t)` hacia la válvula.
4. **Actuador Ga(s) (Válvula Solenoide de Llenado):** Conmuta el caudal de reactivo químico `Qin(t)` hacia el tanque en función de la señal `bValveInlet`.
5. **Planta / Proceso Gp(s) (Tanque Químico):** Acumulación hidrostática gobernada por la ecuación diferencial de balance de masa:
   `A · dh(t)/dt = Qin(t) − Qout(t)`
   Donde `h(t)` representa la altura real del líquido en el recipiente.
6. **Lazo de Realimentación H(s) (Instrumentación & Pasarela ESP32):** Arreglo de sensores de nivel discretos (B1, B2, B3) con resistencias *Pull-Down*, filtro digital antirrebote por software y servidor Modbus TCP (Canal FC02) que realimenta el vector de estados discretos `ym(t)` al PLC y al comparador.
7. **Perturbación Externa d(t):** Modela fugas o consumo de fluido `Qout(t)`, así como incoherencias de instrumentación forzadas mediante el switch de diagnóstico.
8. **Capa Superior de Supervisión IIoT (Human-in-the-Loop):** Sincronización continua con la pantalla gráfica **CODESYS Visualization (HMI)** y la plataforma **Ubidots STEM Cloud** para telemetría periódica (HTTP POST c/ 3 s) y parada remota de emergencia (HTTP GET).

---

### 2.2 Diagrama de Secuencia (Interacción entre Módulos)
El flujo determinista de eventos entre el operario físico, la pasarela ESP32, el controlador CODESYS y la nube de Ubidots se ilustra en el siguiente diagrama de secuencia:

```mermaid
sequenceDiagram
    participant Operario as Operario Planta
    participant ESP as ESP32 Gateway
    participant PLC as CODESYS Control Win
    participant HMI as CODESYS HMI
    participant UBI as Ubidots Cloud

    Note over Operario,UBI: 1. Ciclo de Arranque y Llenado
    Operario->>ESP: Pulsa boton START (GPIO 18)
    ESP->>ESP: Filtro antirrebote valida senal
    PLC->>ESP: Modbus FC02 Read Inputs
    ESP-->>PLC: Retorna bStart = 1
    PLC->>PLC: Enclava bAutoRunning = 1 y energiza valvula
    PLC->>HMI: Actualiza estado (Valvula verde, H4 activo)
    PLC->>ESP: Modbus FC15 Write Coils (H4 = 1)
    ESP->>Operario: Enciende LED H4 fisico

    Note over ESP,UBI: 2. Telemetria Cloud cada 3s
    ESP->>UBI: HTTP POST JSON (nivel=0, alarma=0)
    UBI->>UBI: Actualiza Dashboard Web

    Note over Operario,UBI: 3. Control Bidireccional de Parada Remota
    UBI->>ESP: HTTP GET parada-remota retorna 1.0
    ESP->>PLC: Modbus FC02 inyecta bStop = 1
    PLC->>PLC: Desenclava bAutoRunning y cierra valvula
    PLC->>HMI: Desenergiza valvula y apaga indicadores
    PLC->>ESP: Modbus FC15 Write Coils (Todos en 0)
    ESP->>Operario: Apaga todos los LEDs fisicos
```

---

## 3. Diseño Lógico Combinacional y Diagnóstico de Fallas

### 3.1 Tabla de Verdad del Proceso

| # | B3 | B2 | B1 | Condición Física del Tanque | H1 | H2 | H3 | H4 | H5 |
| :---: | :---: | :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| **0** | 0 | 0 | 0 | **Tanque Vacío** — Ningún sensor detecta fluido (Válido) | 0 | 0 | 0 | **1** | 0 |
| **1** | 0 | 0 | 1 | **Nivel Muy Bajo** — Fluido solo en el fondo B1 (Válido) | 0 | **1** | 0 | 0 | 0 |
| **2** | 0 | 1 | 0 | **Falla de Sensor** — B2 activo pero B1 inactivo (Imposible) | 0 | 0 | 0 | 0 | **1** |
| **3** | 0 | 1 | 1 | **Nivel Correcto** — Fluido cubre B1 y B2 sin llegar a B3 (Válido) | **1** | 0 | 0 | 0 | 0 |
| **4** | 1 | 0 | 0 | **Falla de Sensor** — B3 activo sin B2 ni B1 (Imposible) | 0 | 0 | 0 | 0 | **1** |
| **5** | 1 | 0 | 1 | **Falla de Sensor** — B3 y B1 activos pero B2 inactivo (Imposible) | 0 | 0 | 0 | 0 | **1** |
| **6** | 1 | 1 | 0 | **Falla de Sensor** — B3 y B2 activos pero B1 inactivo (Imposible) | 0 | 0 | 0 | 0 | **1** |
| **7** | 1 | 1 | 1 | **Nivel Muy Alto (Rebose)** — Los 3 sensores detectan fluido (Válido) | 0 | 0 | **1** | 0 | 0 |

---

### 3.2 Ecuaciones Booleanas y Simplificación por Karnaugh

#### A) Ecuaciones de Operación Normal:
- **Tanque Vacío (H4):** `H4 = NOT B3 AND NOT B2 AND NOT B1` (Minitérmino m0)
- **Nivel Muy Bajo (H2):** `H2 = NOT B3 AND NOT B2 AND B1` (Minitérmino m1)
- **Nivel Correcto (H1):** `H1 = NOT B3 AND B2 AND B1` (Minitérmino m3)
- **Sobrellenado (H3):** `H3 = B3 AND B2 AND B1` (Minitérmino m7)

#### B) Simplificación de la Alarma de Error (H5):
La condición de falla de instrumentación abarca los minitérminos inconsistentes:  
`H5 = Suma de m(2, 4, 5, 6)`  
`H5 = (NOT B3 AND B2 AND NOT B1) OR (B3 AND NOT B2 AND NOT B1) OR (B3 AND NOT B2 AND B1) OR (B3 AND B2 AND NOT B1)`

**Mapa de Karnaugh de 3 variables (columnas B2 B1):**

| B3 \ B2 B1 | 00 | 01 | 11 | 10 |
| :---: | :---: | :---: | :---: | :---: |
| **0** | 0 (m0) | 0 (m1) | 0 (m3) | **1** (m2) |
| **1** | **1** (m4) | **1** (m5) | 0 (m7) | **1** (m6) |

**Agrupación de Implicantes:**
1. **Grupo 1 (Fila B3=1, Columnas 00 y 01 — m4, m5):**  
   B3 permanece en 1, B2 permanece en 0 (NOT B2), B1 conmuta.  
   **Término resultante: B3 AND NOT B2**
2. **Grupo 2 (Columna 10, Filas B3=0 y B3=1 — m2, m6):**  
   B3 conmuta, B2 permanece en 1, B1 permanece en 0 (NOT B1).  
   **Término resultante: B2 AND NOT B1**

**Ecuación Mínima Final:**  
`H5 = (B2 AND NOT B1) OR (B3 AND NOT B2)`

> **Interpretación Física:** Se genera alarma cuando el sensor medio B2 se activa sin el sensor inferior B1, o cuando el sensor superior B3 se activa sin el intermedio B2. La simplificación reduce el circuito de 12 contactos a **4 contactos en dos ramas paralelas**.

---

### 3.3 Diagrama de Transición de Estados

```mermaid
stateDiagram-v2
    [*] --> Reposo
    Reposo --> Vacio : START presionado (H4)
    Vacio --> Bajo : Fluido alcanza B1 (H2)
    Bajo --> Correcto : Fluido alcanza B2 (H1)
    Correcto --> Sobrellenado : Fluido alcanza B3 (H3)
    Sobrellenado --> Correcto : Nivel baja de B3
    Correcto --> Bajo : Nivel baja de B2
    Bajo --> Vacio : Nivel baja de B1
    Vacio --> Reposo : STOP o Parada Remota
    Bajo --> Reposo : STOP o Parada Remota
    Correcto --> Reposo : STOP o Parada Remota
    Sobrellenado --> Reposo : STOP o Parada Remota
    Reposo --> Alarma : Falla de Sensores (H5)
    Vacio --> Alarma : Falla de Sensores (H5)
    Bajo --> Alarma : Falla de Sensores (H5)
    Correcto --> Alarma : Falla de Sensores (H5)
    Sobrellenado --> Alarma : Falla de Sensores (H5)
    Alarma --> Reposo : Correccion de Falla
```

---

## 4. Implementación del Activo Virtual en CODESYS V3.5 (IEC 61131-3)

### 4.1 Declaración de Variables en `PLC_PRG`
En el controlador virtual `CODESYS Control Win V3 x64` se implementó el principio de desacoplamiento de señales de mando:

```pascal
PROGRAM PLC_PRG
VAR
    // --- CONTROL DE MARCHA Y PARADA (FÍSICO + HMI) ---
    bStart          : BOOL;  // Pulsador físico START (vía Modbus %IX0.0)
    bStart_HMI      : BOOL;  // Pulsador virtual START en pantalla HMI
    bStop           : BOOL;  // Pulsador físico STOP (vía Modbus %IX0.1)
    bStop_HMI       : BOOL;  // Pulsador virtual STOP en pantalla HMI
    bAutoRunning    : BOOL;  // Marca de sistema en marcha y enclavamiento

    // --- ACTUADOR HIDRÁULICO ---
    bValveInlet     : BOOL;  // Válvula solenoide de llenado químico

    // --- SENSORES DE COTA DEL TANQUE (FÍSICOS) ---
    B1              : BOOL;  // Sensor de fondo (Modbus %IX0.2)
    B2              : BOOL;  // Sensor intermedio (Modbus %IX0.3)
    B3              : BOOL;  // Sensor de rebose / alto (Modbus %IX0.4)

    // --- INDICADORES LUMINOSOS (LEDS FÍSICOS & HMI) ---
    H1              : BOOL;  // Nivel Correcto (Modbus %QX0.2)
    H2              : BOOL;  // Nivel Muy Bajo (Modbus %QX0.1)
    H3              : BOOL;  // Sobrellenado (Modbus %QX0.3)
    H4              : BOOL;  // Tanque Vacío (Modbus %QX0.0)
    H5              : BOOL;  // Alarma de Falla de Sensor (Modbus %QX0.4)

    // --- INTERRUPTOR DE DIAGNÓSTICO EN HMI ---
    bFalla_B2       : BOOL;  // Switch en HMI para forzar incoherencia
END_VAR
```

---

### 4.2 Diagrama Ladder en CODESYS (7 Rungs Completos)

![Diagrama Ladder Final en CODESYS](images/codesys_ladder_final.png)

A continuación se detalla la lógica de cada uno de los 7 peldaños implementados en el controlador industrial CODESYS:

### Rung 1: Control de Marcha, Parada y Enclavamiento Dual con Seguridad

**Ecuación Booleana:**  
`bAutoRunning = ((bStart OR bStart_HMI) OR bAutoRunning) AND NOT bStop AND NOT bStop_HMI AND NOT H5`

```text
  +---[ ] bStart------+----[/] bStop----[/] bStop_HMI----[/] H5----( ) bAutoRunning
  |                   |
  +---[ ] bStart_HMI--+
  |                   |
  +---[ ] bAutoRunning+
```

Permite la puesta en marcha concurrente mediante el botón físico (`bStart`) o la botonera virtual en pantalla (`bStart_HMI`), manteniendo la señal memorizada a través de `bAutoRunning`. Se interrumpe instantáneamente ante la activación del `bStop` físico, el `bStop_HMI` virtual, la orden de parada remota desde Ubidots o la activación de la alarma de falla `H5`.

---

### Rung 2: Control de Válvula de Llenado con Protección de Rebose

**Ecuación Booleana:**  
`bValveInlet = bAutoRunning AND NOT B3`

```text
  +---[ ] bAutoRunning----[/] B3-----------------------------------( ) bValveInlet
```

Energiza la válvula solenoide de llenado (`bValveInlet = 1`) únicamente si el sistema está en marcha y el fluido no ha alcanzado la cota superior B3. Al activarse B3, el contacto normalmente cerrado se abre de inmediato, cortando el ingreso de reactivo para evitar derrames.

---

### Rung 3: Indicador H4 — Tanque Vacío

**Ecuación Booleana:**  
`H4 = bAutoRunning AND NOT B3 AND NOT B2 AND NOT B1`

```text
  +---[ ] bAutoRunning----[/] B3----[/] B2----[/] B1---------------( ) H4
```

Señaliza condición de tanque vacío cuando el sistema está activo y ninguno de los sensores físicos detecta presencia de líquido. En reposo (STOP) permanece apagado.

---

### Rung 4: Indicador H2 — Nivel Muy Bajo (Fondo B1)

**Ecuación Booleana:**  
`H2 = bAutoRunning AND NOT B3 AND NOT B2 AND B1`

```text
  +---[ ] bAutoRunning----[/] B3----[/] B2----[ ] B1---------------( ) H2
```

Se activa cuando el fluido cubre el sensor de fondo B1 sin haber alcanzado aún la cota intermedia B2.

---

### Rung 5: Indicador H1 — Nivel Correcto (Operación Nominal)

**Ecuación Booleana:**  
`H1 = bAutoRunning AND NOT B3 AND B2 AND B1`

```text
  +---[ ] bAutoRunning----[/] B3----[ ] B2----[ ] B1---------------( ) H1
```

Indica que el tanque se encuentra en el rango óptimo de operación continua (sensores B1 y B2 activos simultáneamente).

---

### Rung 6: Indicador H3 — Sobrellenado (Alerta de Rebose)

**Ecuación Booleana:**  
`H3 = bAutoRunning AND B3 AND B2 AND B1`

```text
  +---[ ] bAutoRunning----[ ] B3----[ ] B2----[ ] B1---------------( ) H3
```

Señal de advertencia visual luminosa en caso de que el nivel alcance la cota crítica superior B3 con el sistema activo.

---

### Rung 7: Indicador H5 — Alarma Crítica por Falla de Sensores

**Ecuación Booleana (Simplificada por Mapas de Karnaugh):**  
`H5 = (B2 AND NOT B1) OR (B3 AND NOT B2) OR bFalla_B2`

```text
  +---[ ] B2----------[/] B1----+----------------------------------( ) H5
  |                             |
  +---[ ] B3----------[/] B2----+
  |                             |
  +---[ ] bFalla_B2-------------+
```

Monitorea la coherencia hidrostática en tiempo real. **No depende de `bAutoRunning`**, por lo que opera de manera continua incluso con el tanque detenido. Si se detecta una inconsistencia física (como líquido en B2 sin que exista en B1), la alarma H5 se dispara al instante, enciende la señalización roja, despliega el aviso en el HMI y abre el circuito del Rung 1 impidiendo el arranque.

---

### 4.3 Diseño y Pruebas del HMI en CODESYS Visualizations
La pantalla HMI reproduce el gemelo visual del tanque químico con animación dinámica de altura de fluido, cambio cromático en válvula solenoide, señalización de las 5 lámparas de proceso y panel de mando de planta.

![Vista General del HMI en CODESYS](images/codesys_hmi_overview.png)

![Simulación Operativa en CODESYS con Nivel 1 Activo](images/codesys_run_level1.png)

---

## 5. Implementación del Activo Físico y Pasarela Modbus TCP (ESP32)

### 5.1 Circuito Electrónico y Esquemático de Conexión
El banco de pruebas físico implementa una arquitectura de alimentación desacoplada con tierra unificada para aislar el ruido eléctrico y evitar microcortes en el controlador:

```text
  [ALIMENTACIÓN USB PC: 5V/3.3V]                     [FUENTE EXTERNA: 5V DC (Potencia)]
              |                                                    |
              v                                                    v
      +---------------+                                  +-------------------+
      |  ESP32 DEVKIT |                                  | Riel Rojo (+5V)   |
      |      V1       |                                  | Riel Azul (GND)   |
      +---------------+                                  +---------+---------+
              |                                                    |
              +-------------- [PUENTE DE TIERRA COMÚN] ------------+
              |
      [ENTRADAS DIGITALES - PULL DOWN 10 kΩ]
      GPIO 18 <--- Pulsador START <--- +3.3V (con 10k a GND)
      GPIO 19 <--- Pulsador STOP  <--- +3.3V (con 10k a GND)
      GPIO 21 <--- Pulsador B1    <--- +3.3V (con 10k a GND)
      GPIO 22 <--- Pulsador B2    <--- +3.3V (con 10k a GND)
      GPIO 23 <--- Pulsador B3    <--- +3.3V (con 10k a GND)
              |
      [SALIDAS DIGITALES - RESISTENCIAS LIMITADORAS 330 Ω]
      GPIO 25 ---> [330 Ω] ---> [>| LED H4 (Blanco/Rojo: Vacío)   ] ---> GND COMÚN
      GPIO 26 ---> [330 Ω] ---> [>| LED H2 (Amarillo: Nivel Bajo) ] ---> GND COMÚN
      GPIO 27 ---> [330 Ω] ---> [>| LED H1 (Verde: Nivel Óptimo)  ] ---> GND COMÚN
      GPIO 32 ---> [330 Ω] ---> [>| LED H3 (Azul/Rojo: Sobrelleno)] ---> GND COMÚN
      GPIO 33 ---> [330 Ω] ---> [>| LED H5 (Rojo: Falla Alarma)   ] ---> GND COMÚN
```

---

### 5.2 Mapeo Modbus TCP (Canales de E/S en CODESYS)
En CODESYS se configuró el árbol de red: `Ethernet -> Modbus_TCP_Client -> Modbus_TCP_Server` apuntando a la IP asignada por DHCP al ESP32 (`10.240.237.190`, puerto 502):

![Configuración General Modbus TCP](images/modbus_tcp_general.png)

![Mapeo de Canales y Asignación de E/S Modbus](images/modbus_io_mapping.png)

| Canal Modbus | Código de Función | Dirección / Offset | Tipo de Dato | Bit IEC | Variable CODESYS | Pin Físico ESP32 | Descripción Funcional |
| :--- | :---: | :---: | :---: | :---: | :--- | :---: | :--- |
| **Canal_Botones** | FC 02 (Read Discrete Inputs) | `0x0000` | BOOL | `%IX0.0` | `PLC_PRG.bStart` | GPIO 18 | Pulsador de Marcha |
| **Canal_Botones** | FC 02 (Read Discrete Inputs) | `0x0001` | BOOL | `%IX0.1` | `PLC_PRG.bStop` | GPIO 19 | Pulsador de Parada / Reset |
| **Canal_Botones** | FC 02 (Read Discrete Inputs) | `0x0002` | BOOL | `%IX0.2` | `PLC_PRG.B1` | GPIO 21 | Sensor Nivel Fondo (Toggle) |
| **Canal_Botones** | FC 02 (Read Discrete Inputs) | `0x0003` | BOOL | `%IX0.3` | `PLC_PRG.B2` | GPIO 22 | Sensor Nivel Medio (Toggle) |
| **Canal_Botones** | FC 02 (Read Discrete Inputs) | `0x0004` | BOOL | `%IX0.4` | `PLC_PRG.B3` | GPIO 23 | Sensor Nivel Alto (Toggle) |
| **Canal_LEDs** | FC 15 (Write Multiple Coils) | `0x0005` | BOOL | `%QX0.0` | `PLC_PRG.H4` | GPIO 25 | LED Tanque Vacío |
| **Canal_LEDs** | FC 15 (Write Multiple Coils) | `0x0006` | BOOL | `%QX0.1` | `PLC_PRG.H2` | GPIO 26 | LED Nivel Muy Bajo |
| **Canal_LEDs** | FC 15 (Write Multiple Coils) | `0x0007` | BOOL | `%QX0.2` | `PLC_PRG.H1` | GPIO 27 | LED Nivel Correcto |
| **Canal_LEDs** | FC 15 (Write Multiple Coils) | `0x0008` | BOOL | `%QX0.3` | `PLC_PRG.H3` | GPIO 32 | LED Sobrellenado |
| **Canal_LEDs** | FC 15 (Write Multiple Coils) | `0x0009` | BOOL | `%QX0.4` | `PLC_PRG.H5` | GPIO 33 | LED Alarma de Sensores |

---

### 5.3 Firmware C++ del ESP32 (Arduino IDE)
El microcontrolador ejecuta tres tareas concurrentes en su ciclo de escaneo:
1. **Filtro Antirrebote & Lógica Toggle:** Transforma los pulsadores momentáneos de B1, B2 y B3 en conmutadores biestables para simular la persistencia física del líquido sin fatiga manual.
2. **Detección de Doble Toque en STOP:** Un algoritmo cronométrico evalúa si el pulsador STOP se presiona dos veces en menos de 800 ms, disparando un vaciado y reset general de niveles hacia CODESYS.
3. **Servidor Modbus TCP & Cliente HTTP:** Atiende las tramas cíclicas de CODESYS en el puerto 502 y transmite la telemetría periódica a la nube.

```cpp
// =========================================================================
// GEMELO DIGITAL: MODBUS TCP SERVER (CODESYS) + UBIDOTS REST IIoT
// =========================================================================
#include <WiFi.h>
#include <ModbusIP_ESP8266.h>
#include <HTTPClient.h>

const char* ssid          = "TU_RED_WIFI";
const char* password      = "TU_PASSWORD_WIFI";
const char* UBIDOTS_TOKEN = "TU_TOKEN_UBIDOTS";
const char* DEVICE_LABEL  = "tanque-quimico";

ModbusIP mb;

const int inputPins[]         = {18, 19, 21, 22, 23}; // Start, Stop, B1, B2, B3
const int modbusInAddr[]      = {0, 1, 2, 3, 4};
const int outputPins[]        = {25, 26, 27, 32, 33}; // H4, H2, H1, H3, H5
const int modbusOutAddr[]     = {5, 6, 7, 8, 9};

bool estadosFiltrados[5]      = {false, false, false, false, false};
bool estadosPrevios[5]        = {false, false, false, false, false};
bool estadoModbus[5]          = {false, false, false, false, false};
int contadoresRebote[5]       = {0, 0, 0, 0, 0};
const int UMBRAL_FILTRO       = 15;

unsigned long ultimoStop      = 0;
const unsigned long T_DOBLE   = 800; // ms
unsigned long ultimoUbidots   = 0;
const unsigned long T_UBIDOTS = 3000; // ms

bool leerFiltrado(int pin, int &cnt, bool actual) {
  bool val = (digitalRead(pin) == HIGH);
  if (val != actual) {
    if (++cnt >= UMBRAL_FILTRO) { cnt = 0; return val; }
  } else { cnt = 0; }
  return actual;
}

int calcularNivel() {
  bool b1 = estadoModbus[2], b2 = estadoModbus[3], b3 = estadoModbus[4];
  if ((b2 && !b1) || (b3 && !b2)) return -1; // Falla H5
  if (b3 && b2 && b1) return 3;               // Sobrellenado H3
  if (b2 && b1) return 2;                     // Correcto H1
  if (b1) return 1;                           // Bajo H2
  return 0;                                   // Vacío H4
}

void sincronizarUbidots() {
  if (WiFi.status() != WL_CONNECTED) return;
  HTTPClient http;
  http.setTimeout(1500);

  // 1. Publicar Telemetría de Proceso
  http.begin("http://industrial.api.ubidots.com/api/v1.6/devices/" + String(DEVICE_LABEL));
  http.addHeader("Content-Type", "application/json");
  http.addHeader("X-Auth-Token", UBIDOTS_TOKEN);

  int nivel = calcularNivel();
  String body = "{"nivel":" + String(nivel) + ","b1":" + String(estadoModbus[2]) +
                ","b2":" + String(estadoModbus[3]) + ","b3":" + String(estadoModbus[4]) +
                ","alarma":" + String(nivel == -1 ? 1 : 0) + "}";
  http.POST(body);
  http.end();

  // 2. Leer Parada Remota de Emergencia
  http.begin("http://industrial.api.ubidots.com/api/v1.6/devices/" + String(DEVICE_LABEL) + "/parada-remota/lv");
  http.addHeader("X-Auth-Token", UBIDOTS_TOKEN);
  if (http.GET() == 200) {
    if (http.getString().toFloat() >= 1.0) {
      estadoModbus[1] = true; // Forzar Parada de Emergencia en CODESYS
    }
  }
  http.end();
}

void setup() {
  Serial.begin(115200);
  for (int i = 0; i < 5; i++) {
    pinMode(outputPins[i], OUTPUT);
    digitalWrite(outputPins[i], LOW);
    mb.addCoil(modbusOutAddr[i]);
    pinMode(inputPins[i], INPUT);
    mb.addIsts(modbusInAddr[i]);
  }
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) { delay(500); }
  mb.server();
}

void loop() {
  mb.task();

  for (int i = 0; i < 5; i++) {
    estadosFiltrados[i] = leerFiltrado(inputPins[i], contadoresRebote[i], estadosFiltrados[i]);
    if (estadosFiltrados[i] && !estadosPrevios[i]) {
      if (i == 1) { // STOP / DOBLE TOQUE
        unsigned long ahora = millis();
        if (ahora - ultimoStop <= T_DOBLE) {
          estadoModbus[2] = estadoModbus[3] = estadoModbus[4] = false; // Reset
          ultimoStop = 0;
        } else { ultimoStop = ahora; }
        estadoModbus[1] = true;
      } else if (i == 0) { estadoModbus[0] = true; } // START
      else { estadoModbus[i] = !estadoModbus[i]; }    // TOGGLE SENSORES
    } else if (!estadosFiltrados[i] && estadosPrevios[i]) {
      if (i < 2) estadoModbus[i] = false;
    }
    estadosPrevios[i] = estadosFiltrados[i];
    mb.Ists(modbusInAddr[i], estadoModbus[i]);
  }

  for (int i = 0; i < 5; i++) {
    digitalWrite(outputPins[i], mb.Coil(modbusOutAddr[i]));
  }

  if (millis() - ultimoUbidots >= T_UBIDOTS) {
    ultimoUbidots = millis();
    sincronizarUbidots();
  }
  delay(5);
}
```

---

## 6. Ecosistema IoT en la Nube: Telemetría y Control Bidireccional (Ubidots)

### 6.1 Telemetría Industrial
A través de peticiones HTTP REST encapsuladas en formato JSON, el ESP32 transmite el estado consolidado de la planta hacia la plataforma **Ubidots STEM**. En la vista de dispositivo se verifican las variables registradas: `nivel`, `b1`, `b2`, `b3`, `alarma` y `parada-remota`:

![Variables en Ubidots Devices](images/ubidots_device_variables.png)

---

### 6.2 Panel de Supervisión Web y Control Bidireccional
Se diseñó un Dashboard en tiempo real que integra:
1. **Widget de Nivel de Tanque:** Escala configurada de 0 a 3, representando los estados operativos (Vacío, Bajo, Correcto y Sobrellenado).
2. **Widget Indicador de Alarma (H5):** Conmuta a rojo brillante ante cualquier incoherencia en los sensores físicos o al accionar el switch de diagnóstico en CODESYS.
3. **Switch de Parada de Emergencia Remota:** Permite al operador en cualquier parte accionar un corte de seguridad. Al colocarse en posición `ON (1)`, el microcontrolador lee el valor en su ciclo de escaneo, bloquea las órdenes de marcha y apaga instantáneamente los actuadores en CODESYS y la protoboard.

![Dashboard de Control y Telemetría en Ubidots](images/ubidots_dashboard.png)

---

## 7. Validación Experimental y Pruebas del Sistema Integrado

El protocolo de pruebas evaluó la correspondencia en tiempo real entre el **activo físico**, el **gemelo virtual** y la **nube IoT**:

| Prueba | Acción en Banco Físico | Estado CODESYS (Ladder & HMI) | Estado Ubidots IoT | LED Físico Activo | Validación |
| :---: | :--- | :--- | :--- | :---: | :---: |
| **P1** | Pulsar `START` (GPIO 18) | `bAutoRunning = 1`, Válvula abierta, H4 encendido | `nivel = 0`, `alarma = 0` | LED H4 (GPIO 25) ON | Aprobado |
| **P2** | Pulsar B1 (GPIO 21) | Sección 1 azul, H4 apaga, H2 enciende | `nivel = 1`, `b1 = 1` | LED H2 (GPIO 26) ON | Aprobado |
| **P3** | Pulsar B2 (GPIO 22) | Sección 1 y 2 azul, H2 apaga, H1 enciende | `nivel = 2`, `b1=1, b2=1` | LED H1 (GPIO 27) ON | Aprobado |
| **P4** | Pulsar B3 (GPIO 23) | Tanque lleno, válvula corta flujo, H3 enciende | `nivel = 3`, `b3 = 1` | LED H3 (GPIO 32) ON | Aprobado |
| **P5** | Forzar falla (B2 sin B1) | Alarma H5 activa, paro de seguridad | `nivel = -1`, `alarma = 1` | LED H5 (GPIO 33) ON | Aprobado |
| **P6** | Activar Switch en Ubidots | Paro total de proceso, enclavamiento caído | `parada-remota = 1` | Todos los LEDs OFF | Aprobado |
| **P7** | Doble toque en `STOP` | Reset total: variables B1, B2, B3 en 0 | Sincronización a cero | Regreso a reposo total | Aprobado |

### Registro Fotográfico del Prototipo Físico Operativo

![Montaje Físico en Protoboard - Vista Superior con Indicador H2 Activo](images/protoboard_real_top.jpg)

![Montaje Físico en Protoboard - Vista Frontal y Cableado de E/S](images/protoboard_real_front.jpg)

---

## 8. Viabilidad Económica: Prototipo vs. Solución Industrial Real

A continuación se presenta el estudio de viabilidad económica y comparación técnica entre el prototipo experimental desarrollado en laboratorio y su equivalente industrial para operación continua y segura en una planta química real. Se evalúan criterios de robustez operativa, aislamiento galvánico, instrumentación con certificación intrínseca anti-explosión (ATEX), tableros sellados IP66 y alta inmunidad electromagnética:

### 8.1 Estructura de Costos del Prototipo Experimental

| Componente | Especificación Técnica | Cantidad | Costo Unitario (USD) | Costo Total (USD) |
| :--- | :--- | :---: | :---: | :---: |
| **Microcontrolador** | ESP32 DOIT DevKit V1 (Dual Core 240 MHz, Wi-Fi/BLE) | 1 | $6.50 | $6.50 |
| **Protoboard & Jumpers** | Protoboard 830 puntos + Kit cables dupont M-M / M-H | 1 | $4.20 | $4.20 |
| **Pulsadores & Resistencias** | 5 pulsadores táctiles + 5 resistencias 10 kΩ + 5 res. 330 Ω | 1 | $2.00 | $2.00 |
| **Indicadores LED** | LEDs difusos 5 mm (Rojo, Amarillo, Verde, Azul, Blanco) | 5 | $0.20 | $1.00 |
| **Fuente de Alimentación** | Cargador USB 5V 2A DC regulado | 1 | $4.50 | $4.50 |
| **Software PLC** | CODESYS V3.5 SP22 (Licencia Demo) | 1 | $0.00 | $0.00 |
| **Plataforma IoT** | Ubidots STEM Tier (Licencia para Prototipado) | 1 | $0.00 | $0.00 |
| **TOTAL PROTOTIPO** | | | | **$18.20 USD** |

---

### 8.2 Estructura de Costos de la Solución Industrial Real (Planta Química)

| Equipo Industrial | Modelo / Fabricante | Justificación Técnica | Costo Estimado (USD) |
| :--- | :--- | :--- | :---: |
| **Controlador Lógico (PLC)** | Siemens SIMATIC S7-1200 (CPU 1214C DC/DC/DC) | PLC industrial con aislamiento galvánico y soporte Modbus TCP. | $650.00 |
| **Sensores de Nivel Intrínsecos** | Endress+Hauser Liquiphant FTL31 (3 unidades) | Sensores de horquilla vibrante inox 316L (certificación ATEX/IECEx). | $1,050.00 |
| **Válvula Solenoide Sanitaria** | Burkert Tipo 6213 EV (24V DC, Acero Inoxidable) | Válvula de diafragma servocontrolada resistente a químicos. | $280.00 |
| **Panel de Operador (HMI)** | Siemens SIMATIC HMI KTP700 Basic (7 pulgadas) | Pantalla táctil industrial IP65 con conexión directa de red. | $580.00 |
| **Tablero & Protecciones** | Rittal Gabinete IP66 + Fuentes Phoenix Contact + Breakers | Envolvente hermético con protecciones térmicas y bornas seccionables. | $420.00 |
| **Licenciamiento Cloud IIoT** | Ubidots Industrial IoT Platform (Suscripción Anual) | Servidor dedicado con SLA 99.9% y retención de históricos. | $360.00 |
| **Ingeniería & Comisionamiento** | Montaje eléctrico, tendido de tubería conduit y pruebas | Mano de obra calificada bajo norma NFPA 79 e IEC 60204. | $800.00 |
| **TOTAL SOLUCIÓN REAL** | | | **$4,140.00 USD** |

### 8.3 Retorno de Inversión (ROI) y Beneficio Operativo
- **Ahorro por Pérdida de Químico:** En procesos industriales donde el reactivo tiene un valor significativo por litro, la prevención garantizada de derrames compensa la inversión del sistema automatizado.
- **Eficiencia Energética en Bombeo:** Al desacoplar la electrobomba en sobrellenado y evitar la marcha en vacío mediante el corte en B3, se reduce el consumo energético y se prolonga la vida útil de los actuadores hidráulicos.

---

## 9. Conclusiones

1. **Convergencia IT/OT en Gemelos Digitales:** Se logró una integración fluida y determinista entre el activo físico gobernado por el ESP32, el activo virtual implementado en CODESYS y la nube industrial en Ubidots, demostrando cómo Modbus TCP actúa como pasarela eficiente entre el mundo operativo (OT) y las plataformas de analítica en la nube (IT).
2. **Robustez y Tolerancia a Fallas por Karnaugh:** La simplificación de la condición de diagnóstico de error mediante mapas de Karnaugh a la expresión `H5 = (B2 AND NOT B1) OR (B3 AND NOT B2)` permitió garantizar la detección matemática e instantánea de cualquier inconsistencia hidrostática, desacoplando la alarma del ciclo de marcha para proporcionar una capa de seguridad intrínseca permanente.
3. **Control Bidireccional Seguro:** La incorporación de la parada de emergencia remota desde Ubidots validó la capacidad de gobernar activos físicos en campo desde plataformas en la nube, garantizando que el enclavamiento local de seguridad prevalezca ante cualquier intento de arranque mientras persista una condición de alarma.
4. **Viabilidad de Escalabilidad Industrial:** El prototipo a escala reducida ($18.20 USD) reprodujo la arquitectura funcional y lógica de una solución industrial completa ($4,140.00 USD), constituyendo una prueba de concepto sólida y técnicamente defendible.

---

## 10. Referencias Bibliográficas

1. **J. M. Aranda**, *"Interface ESP32-CODESYS-MODBUS"*, Guía de laboratorio v262, Facultad de Ingeniería, Universidad de La Sabana, Chía, Colombia, 2026.
2. **Freenove**, *"ESP32 Ultimate Starter Kit - Read Me First & Tutorial Guide"*, Freenove Creative Technology Co., Ltd.
3. **J. Doncel**, *"Automatización y Control Combinacional de Tanque Químico con Diagnóstico de Sensores"*, Repositorio y Wiki oficial del proyecto, Universidad de La Sabana, 2026. [Disponible en GitHub](https://github.com/gevengood/Automatizacion-Tanque-Quimico-Doncel/wiki)
