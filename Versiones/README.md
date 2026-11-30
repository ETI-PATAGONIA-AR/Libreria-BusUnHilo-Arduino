En esta sección les iré comentando las ideas que estoy trabajando para futuras versiones... (Actualizado el 30-11-2026)

BusUnHilo v0.2.0-beta (Guía de Desarrollo y Banco de Pruebas)
Bus casero de un solo hilo, bidireccional, de 8 bits, con un maestro y hasta 254 esclavos sobre un único cable de datos en drenador abierto (open-drain) más una resistencia pull-up.
> **Nota de trabajo:** Este documento actúa como bitácora viva para la rama `v0.2.0-beta`. Describe la arquitectura de interrupciones, la ceguera temporal y la máquina de estados del esclavo antes de consolidar la versión estable final.
---
1. Novedades y Evolución respecto a v0.1.3
Despertar por hardware: Se elimina la dependencia del `poll()` ciego y constante. El esclavo despierta por interrupción de pin (flanco de bajada `FALLING`) solo ante un pulso de RESET.
Ceguera Temporal Selectiva (`[T_min, T_max]`): Al leer la cabecera, si la dirección no coincide con el esclavo (y no es difusión `0x00`), el nodo se vuelve "ciego", desarmando su interrupción durante el tiempo estimado que dura la transacción ajena.
Reenganche Limpio en Reposo (`REARM_WAIT_IDLE`): Tras expirar `T_min`, el esclavo no re-arma la interrupción a ciegas: espera a que la línea vuelva a estado `HIGH` durante un tiempo de guarda para evitar interpretar bits a mitad de vuelo como falsos RESET.
Compatibilidad e API Flexible: Se incorpora `begin(pin, dir, pullup, usarInterrupciones)` y la función `update()` (manteniendo `poll()` como alias). Si la placa o el pin no soportan IRQ, la librería conmuta de forma transparente al modo de sondeo tradicional.
---
2. Esquema de Cableado
```text
 +5V ──[4,7 kΩ]──┬────────── cable de datos ──┬──────────┬──>>>
                 │                            │          │
                 ┴                            ┴          ┴
          |Maestro (pin 8)|              |Esclavo 1|  |Esclavo 2|
 GND ─────────────┴────────── GND común ──────┴──────────┴──>>>
```
GND común obligatorio entre todos los nodos.
Resistencia Pull-up: 4,7 kΩ recomendada en el maestro. La pull-up interna del micro (`INPUT_PULLUP`) es débil y solo sirve para cables cortos de laboratorio.
---
3. Ejemplo Rápido de Uso (Beta)
Maestro
```cpp
#include <BusUnHilo.h>

BusUnHiloMaster master;

void setup() {
  master.begin(8); // Pin digital 8
}

void loop() {
  // Escribe valor 1 en el registro 0x01 del Esclavo 1
  master.write(1, 0x01, 1);
  
  uint8_t valorLectura;
  if (master.read(1, 0x02, valorLectura)) {
    // Lectura exitosa del registro 0x02
  }
  delay(500);
}
```
Esclavo con Interrupciones
```cpp
#include <BusUnHilo.h>

BusUnHiloSlave esclavo;

void alEscribir(uint8_t reg, uint8_t val) {
  // Callback de escritura (ejecutado fuera de secciones críticas)
}

uint8_t alLeer(uint8_t reg) {
  // Callback de lectura
  return 42; 
}

void setup() {
  // pin: 8, direccion: 1, pullupInterna: false, usarInterrupcion: true
  esclavo.begin(8, 1, false, true);
  esclavo.onWrite(alEscribir);
  esclavo.onRead(alLeer);
}

void loop() {
  // Avanza la maquina de estados de la IRQ / Ceguera
  esclavo.update(); 
}
```
---
4. Máquina de Estados del Esclavo (`BuhSlaveState`)
```text
  [BUH_SLV_IDLE_ARMED]  ── (Flanco FALLING) ──>  [BUH_SLV_WAKE_RESET]
           ▲                                             │
           │                                      (Valida RESET)
           │                                             │
           │                     ┌───────────────────────┴───────────────────────┐
           │                     ▼                                               ▼
           │           (Trama NO es para mí)                            (Trama ES para mí)
           │                     │                                               │
           │                     ▼                                               ▼
           │           [BUH_SLV_BLIND_WINDOW]                          [BUH_SLV_ACTIVE_MINE]
           │             (Silencio en T_min)                                     │
           │                     │                                         (Procesa y ACK)
           │                     ▼                                               │
           └────── [BUH_SLV_REARM_WAIT_IDLE] <─────────────────────────────────────┘
                 (Espera HIGH + Guard Time)
```
`BUH_SLV_IDLE_ARMED`: Bus en reposo (`HIGH`). Interrupción por flanco de bajada armada.

`BUH_SLV_WAKE_RESET`: La ISR del pin se dispara y se desactiva inmediatamente. Mide el ancho del pulso bajo. Si no cumple `[MIN_RESET, MAX_RESET]`, se descarta por ruido y vuelve a armarse.

`BUH_SLV_ACTIVE_MINE`: Dirección válida (o difusión en escritura). Ejecuta lectura/escritura, calcula CRC8 y envía el ACK.

`BUH_SLV_BLIND_WINDOW`: Trama ajena. Carga `T_min` y `T_max` según la longitud esperada y mantiene desarmada la IRQ para liberar CPU.

`BUH_SLV_REARM_WAIT_IDLE`: Vencido `T_min`, monitorea el bus hasta que permanezca en `HIGH` al menos `BUH_IDLE_GUARD_US` antes de rearmar la IRQ.

---
5. Plataformas Soportadas y Mecanismos de IRQ
- ATtiny85 (`__AVR_ATtiny85__`): Usa `PCINT0_vect` sobre los registros `GIMSK`, `PCMSK` y `GIFR`.
- Arduino UNO / Nano (`__AVR_ATmega328P__`): Soporte en todos los pines vía `PCINT0` (D8-D13), `PCINT1` (A0-A5) y `PCINT2` (D0-D7).
- Arduino Mega 2560 (`__AVR_ATmega2560__`): Interrupciones externas dedicadas (`INTx`) y bancos de puerto `PCINT0` / `PCINT2`.
- ESP8266 / ESP32 (`ESP8266` / `ESP32`): Mapeo con `attachInterrupt` y decorador `IRAM_ATTR` en la ISR.
- STM32 (Futuro): Fallback automático a `update()` mediante sondeo clásico.

---
6. Lista de Chequeo para Banco de Pruebas
[ ] Validar con `BusMETER` / Osciloscopio la reducción efectiva del tiempo de atención de interrupciones en esclavos no aludidos.

[ ] Probar estabilidad en `BUH_MODO_LENTO` vs. Modo Normal.

[ ] Evaluar el comportamiento durante transmisiones de bloques (`READ_BLOCK` / `WRITE_BLOCK`) de 16 bytes.

[ ] Verificar que la espera de guarda en `REARM_WAIT_IDLE` no pierda la trama inmediata posterior.

---
Autor: ETI PATAGONIA | prof.martintorres@educ.ar  
Repositorios: https://github.com/ETI-PATAGONIA-AR


