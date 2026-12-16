# nodemcu-dht11

Temperatur/luftfuktighetsmätning med DHT11 och NodeMCU-12e

## Val av anslutningsPin på NodeMCU

Anslutningspinnarna på en NodeMCU (och andra modeller också) har två benämningar. En anslutning kan heta **GPIO16** eller **D0**. **GPIO16** är det riktiga hårdvarunumret i ESP-chippet. D0-numret är märkningen invid anslutningen på kortet. 

När en sketch kompileras så länkas automatiskt en fil kallad *Arduino.h* in. I denna fil finns länk till ytterligare en fil som heter *pins_arduino.h* där en översättningstabell mellan Dx och GPIOx existerar. Av nedanstående framkommer att..

* Anger man pin ```5``` (alltså ```GPIO5```) är detta anslutningspin ```D1``` på kortet
* Anger man pin ```D1``` så är detta ```D1``` på kortet
* Anger man pin ```GPIO5``` så blir detta fel elftersom det inte finns någon fördeklarerad variabel vid namn ```GPIO5```
* Ta för vana att ange ```Dx``` för enkelhets skull

```cpp
/*
  pins_arduino.h - Pin definition functions for Arduino
  Part of Arduino - http://www.arduino.cc/

  Copyright (c) 2007 David A. Mellis
  Modified for ESP8266 platform by Ivan Grokhotkov, 2014-2015.

  This library is free software; you can redistribute it and/or
  modify it under the terms of the GNU Lesser General Public
  License as published by the Free Software Foundation; either
  version 2.1 of the License, or (at your option) any later version.

  This library is distributed in the hope that it will be useful,
  but WITHOUT ANY WARRANTY; without even the implied warranty of
  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU
  Lesser General Public License for more details.

  You should have received a copy of the GNU Lesser General
  Public License along with this library; if not, write to the
  Free Software Foundation, Inc., 59 Temple Place, Suite 330,
  Boston, MA  02111-1307  USA

  $Id: wiring.h 249 2007-02-03 16:52:51Z mellis $
*/

#ifndef Pins_Arduino_h
#define Pins_Arduino_h

#define PIN_WIRE_SDA (4)
#define PIN_WIRE_SCL (5)

static const uint8_t SDA = PIN_WIRE_SDA;
static const uint8_t SCL = PIN_WIRE_SCL;

#ifndef LED_BUILTIN
#define LED_BUILTIN 2
#endif
#define LED_BUILTIN_AUX 16

static const uint8_t D0   = 16;
static const uint8_t D1   = 5;
static const uint8_t D2   = 4;
static const uint8_t D3   = 0;
static const uint8_t D4   = 2;
static const uint8_t D5   = 14;
static const uint8_t D6   = 12;
static const uint8_t D7   = 13;
static const uint8_t D8   = 15;
static const uint8_t D9   = 3;
static const uint8_t D10  = 1;

#include "../generic/common.h"

#endif /* Pins_Arduino_h */
```

## Val av pin's i projekt

Använd inte vilka anslutningspinnar som helst, de kan användas för flera uppgifter.

| NodeMCU Label |	ESP8266 GPIO |	Primary Function | Boot Behavior & Internal Pulls |Safe for General I/O? |
|----|----|----|----|----|
D0 |	GPIO16 |	Wake from Deep Sleep | No internal pull-up/down. Must be tied to RST for deep sleep wake | No (No PWM/Interrupts) |
D1 |	GPIO5	| General I/O, I2C SCL |	None. Safe at boot	| Yes |
D2 | GPIO4 |	General I/O, I2C SDA |	None. Safe at boot |	Yes |
D3 | GPIO0	| Flash Mode Select	| Internal pull-UP. If LOW at boot, enters UART download mode	| Yes (Avoid pulling LOW at boot) |
D4 | GPIO2	| Onboard LED, Boot Select | Internal pull-UP. Must be HIGH at boot	| Yes (Mind the LED load) |
D5 | GPIO14	| SPI SCK	| None. Safe at boot |	Yes |
D6 |	GPIO12	| SPI MISO |	None. Safe at boot  |	Yes |
D7| GPIO13	| SPI MOSI, UART TX	| None. Safe at boot |	Yes |
D8| GPIO15	| SPI CS, Boot Select	| Internal pull-DOWN. Must be LOW at boot |	Yes (Never pull HIGH at boot)
A0 |ADC0	| Analog Input (0-1.0V)	| N/A. Max input is 1.0V (3.3V on some V3 boards with divider) |	Yes (Check board voltage divider) |
SD1/CMD	| GPIO8 / 11	| SDIO / Flash SPI | Used internally for SPI flash memory on ESP-12E/F |	No (Will crash board) |

## Testad och fungerande kod

```cpp
/** Library DHT11 by Dhruba Saha **/

#include <DHT11.h>
DHT11 dht11(D2);

void setup() {
    Serial.begin(115200);
    // Uncomment the line below to set a custom delay between sensor readings (in milliseconds).
    // dht11.setDelay(500); // Set this to the desired delay. Default is 500ms.
}

void loop() {
    int temperature = 0;
    int humidity = 0;

    int result = dht11.readTemperatureHumidity(temperature, humidity);

    if (result == 0) {
        Serial.print("Temperature: ");
        Serial.print(temperature);
        Serial.print(" °C\tHumidity: ");  // \t = tab
        Serial.print(humidity);
        Serial.println(" %");
    } else {
        Serial.println(DHT11::getErrorString(result));
    }
}
```

![DHT11](images/dht11_module_2.webp "DHT11 pinout")

Anslutningar

| ESP8266 PIN | Notering | DHT11 pin |
|-----|-----|-----|
| 3V3 | Spänning | Pin 1 |
| D2 | Sense | Pin 2 |
| GND |  | Pin 4 |


## Körning

Biblioteket upplevs lite rassligt, följande är mina resultat

![DHT11](images/Screenshot.png "DHT11 pinout")
