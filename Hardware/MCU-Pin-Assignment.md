# Pin Assignment Microcontroller
|Designator|Target|Type|GPIO|AF|
|---|---|:---:|:---:|:---:|
|SCL|*mult.*| OUT | PA9 |I2C1_SCL &rarr; **AF6**|
|SDA|*mult.*| I/O | PA10 |I2C1_SDA &rarr; **AF6**|
|PD_IRQ|PD Controller| IN? | PA14 |-|
|PD_GPIO0| PD Controller| | PA11 |-|
|PD_GPIO1| PD Controller| | PA12 |-|
|PD_GPIO2| PD Controller| | PA13 |-|
|ALRT1| Balancer| | PA3 |-|
|EN_OTG| Charger| | PB7 |-|
|CHRG_OK| Charger| | PA2 |-|
|PROCHOT| Charger| | PA1 |-|
|LED0| Front Panel| OUT | PB0 |-|
|LED1| Front Panel| OUT | PB1 |-|
|LED2| Front Panel| OUT | PB2 |-|
|LED3| Front Panel| OUT | PB3 |-|
|LED4| Front Panel| OUT | PB4 |-|
|BUTTON| Front Panel| IN | PA0 |-|
|SCK| Front Panel| OUT| PA5 |SPI1_SCK &rarr; **AF0**|
|SDO| Front Panel| OUT| PA7 |SPI1_SDO &rarr; **AF0**|
|CD| Front Panel| OUT| PA6 |-|
|CS| Front Panel| OUT| PA4 |SPI1_NSS &rarr; **AF0**|
|RST_DISP| Front Panel| OUT| PA8 |-|
|FLT| USB IO| IN| PC15 |-|