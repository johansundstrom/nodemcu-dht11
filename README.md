# nodemcu-dht11

Temperatur/luftfuktighetsmätning med DHT11 och NodeMCU-12e

![DHT11](images/dht11_module_2.webp "DHT11 pinout")

Anslutningar

| ESP8266 PIN | Notering | DHT11 pin |
|-----|-----|-----|
| 3V3 | Spänning | Pin 1 |
| D2 | Sense | Pin 2 |
| GND |  | Pin 4 |



## Val av anslutningsPin på NodeMCU

När en sketch kompileras så länkas automatiskt en fil kallad *Arduino.h* in. I denna finns en översättningstabell mellan GPIOx och Dx.

Anslutningspinnarna på en NodeMCU (och andra modeller också) har flera namn. En anslutning kan heta **GPIO16** eller **D0**. **GPIO16** är det riktiga hårdvarunumret i ESP-chippet. D-numret är märkningen på Vid anslutningen. 

| NodeMCU-märkning | GPIO-nummer | programmerings namn |
|----|----|----|
| D0	| GPIO16 | 16 |
| D1	| GPIO5 |
| D2	| GPIO4 |
| D3 | GPIO0 |
| D4 | GPIO2 |
| D5 | GPIO14 |
| D6 | GPIO12 |
| D7 | GPIO13 |


| NodeMCU Label |	ESP8266 GPIO |	Primary Function | Boot Behavior & Internal Pulls |Safe for General I/O? |
|----|----|----|----|----|
D0 |	GPIO16 |	Wake from Deep Sleep | No internal pull-up/down. Must be tied to RST for deep sleep wake | No (No PWM/Interrupts) |
D1 |	GPIO5	| General I/O, I2C SCL	None. Safe at boot.	Yes
D2 | GPIO4 |	General I/O, I2C SDA	None. Safe at boot.	Yes
D3 | GPIO0	| Flash Mode Select	Internal pull-UP. If LOW at boot, enters UART download mode.	Yes (Avoid pulling LOW at boot)
D4 | GPIO2	| Onboard LED, Boot Select	Internal pull-UP. Must be HIGH at boot.	Yes (Mind the LED load)
D5 | GPIO14	| SPI SCK	None. Safe at boot.	Yes
D6 |	GPIO12	| SPI MISO	None. Safe at boot.	Yes
D7| GPIO13	| SPI MOSI, UART TX	None. Safe at boot.	Yes
D8| GPIO15	| SPI CS, Boot Select	Internal pull-DOWN. Must be LOW at boot.	Yes (Never pull HIGH at boot)
A0 |ADC0	| Analog Input (0-1.0V)	N/A. Max input is 1.0V (3.3V on some V3 boards with divider).	Yes (Check board voltage divider)
SD1/CMD	| GPIO8 / 11	| SDIO / Flash SPI	Used internally for SPI flash memory on ESP-12E/F.	No (Will crash board)
