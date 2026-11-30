# Conexiones en la protoboard

Circuito del nodo con el ESP32 DevKit V1 en una protoboard de 30 filas (de a1 a j30) sin líneas de alimentación en los bordes. Es el mismo circuito que `diagram.json`: para verlo, peguen ese archivo en un proyecto ESP32 de Wokwi.

## Cómo leer los huecos

- En cada número hay dos grupos de 5 huecos unidos por dentro: de a a e, y de f a j. El canal del centro los separa. Por ejemplo, a8, b8, c8, d8 y e8 están unidos, pero f8 no.
- El ESP32 es muy ancho para esta protoboard, así que va afuera, al lado. Pónganlo boca abajo para que los pines queden hacia arriba y conecten cada pin con un cable macho-hembra: la punta hembra en el pin y la punta macho en el hueco.
- El sensor ultrasónico y el buzzer también van con cables macho-hembra. Si los cables del sensor de turbidez terminan en conector hembra, usen cables macho-macho.
- El pin D25 del ESP32 queda libre. El firmware lo usa para un relé de bomba opcional y, sin nada conectado, no afecta al resto del circuito.
- Armen todo con el ESP32 desconectado del USB.

Material: 8 resistencias de 330 Ohm, un LED verde, un LED rojo, 3 cables macho-macho para los puentes y 16 cables macho-hembra.

## 1. Resistencias

Todas son de 330 Ohm y no tienen polaridad. Las que van de d a h cruzan el canal del centro.

| Resistencia | Pata 1 | Pata 2 | Qué une |
|---|---|---|---|
| R1 | d8 | h8 | ECHO del sensor ultrasónico con D18 |
| R2 | c2 | c8 | D18 con el punto medio del divisor del ECHO |
| R3 | d2 | h2 | Punto medio del divisor del ECHO con GND |
| R4 | d10 | h10 | Salida del sensor de turbidez con D34 |
| R5 | c10 | c16 | D34 con el punto medio del divisor de turbidez |
| R6 | d16 | h16 | Punto medio del divisor de turbidez con GND |
| R7 | d15 | h15 | D26 con la pata larga del LED verde |
| R8 | d18 | h18 | D27 con la pata larga del LED rojo |

## 2. LEDs

| LED | Pata larga (ánodo) | Pata corta (cátodo) |
|---|---|---|
| Verde | j15 | j16 |
| Rojo | j18 | j19 |

## 3. Puentes de GND

Cables macho-macho que unen los grupos de huecos que van a GND.

| Desde | Hasta |
|---|---|
| i2 | g19 |
| i16 | h19 |
| e22 | f19 |

## 4. Cables del ESP32

| Pin del ESP32 | Hueco |
|---|---|
| D18 | a8 |
| D19 | a9 |
| D34 | a10 |
| D26 | a15 |
| D27 | a18 |
| D13 | a20 |
| GND | a22 |
| VIN | a24 |
| 3V3 | a26 |

Cualquiera de los dos pines GND del ESP32 sirve.

## 5. Módulos

### Sensor ultrasónico HC-SR04

| Pin | Hueco |
|---|---|
| VCC | b24 |
| TRIG | e9 |
| ECHO | j8 |
| GND | j2 |

### Sensor de turbidez

| Pin | Hueco |
|---|---|
| + | c24 |
| - | c22 |
| Salida (A) | j10 |

### Buzzer de 3 pines

| Pin | Hueco |
|---|---|
| S | e20 |
| + | e26 |
| - | d22 |

## Qué hay en cada grupo de huecos

Sirve para revisar: si un cable quedó en un grupo que no es el de su señal, está mal puesto.

| Huecos | Señal |
|---|---|
| 2 (a-e) | Punto medio del divisor del ECHO |
| 2 (f-j) | GND |
| 8 (a-e) | D18 (el ECHO ya bajado a 3.3 V) |
| 8 (f-j) | ECHO del sensor ultrasónico (5 V, antes del divisor) |
| 9 (a-e) | TRIG (D19) |
| 10 (a-e) | D34 (la turbidez ya bajada a 3 V como máximo) |
| 10 (f-j) | Salida del sensor de turbidez (hasta 4.5 V) |
| 15 (a-e) | D26 (LED verde) |
| 15 (f-j) | Pata larga del LED verde |
| 16 (a-e) | Punto medio del divisor de turbidez |
| 16 (f-j) | GND |
| 18 (a-e) | D27 (LED rojo) |
| 18 (f-j) | Pata larga del LED rojo |
| 19 (f-j) | GND |
| 20 (a-e) | S del buzzer (D13) |
| 22 (a-e) | GND |
| 24 (a-e) | 5 V (VIN del ESP32) |
| 26 (a-e) | 3.3 V (3V3 del ESP32) |

## Antes de conectar el USB

Con el multímetro en continuidad, midiendo en los pines del ESP32:

1. VIN y GND: no debe pitar.
2. 3V3 y GND: no debe pitar.
3. VIN y 3V3: no debe pitar.
4. GND y la pata corta de cada LED: debe pitar.

Un pitido corto al empezar a medir es normal por los capacitores de la placa; un pitido continuo no.

Con el circuito encendido y el sensor de turbidez en agua limpia, el voltaje en a10 (D34) debe ser cerca de 2/3 del voltaje en j10. Si sale bastante menos, el sensor no aguanta la corriente del divisor y hay que armarlo con dos resistencias arriba y cuatro abajo.
