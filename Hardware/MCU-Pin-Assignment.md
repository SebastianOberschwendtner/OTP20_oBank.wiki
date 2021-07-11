# Pin Assignment Microcontroller
|Designator|Target|Type|GPIO|AF|
|---|---|:---:|:---:|:---:|
|SCL|*mult.*| OUT | PA9 |I2C1_SCL &rarr; **AF6**|
|SDA|*mult.*| I/O | PA10 |I2C1_SDA &rarr; **AF6**|
|PD_IRQ|PD Controller| IN? | PA14 |-|
|PD_GPIO0| PD Controller| | PA11 |-|
|PD_GPIO1| PD Controller| | PA12 |-|
|PD_GPIO2| PD Controller| | PA13 |-|
|ALRT1| Balancer| IN | PA3 |-|
|EN_OTG| Charger| OUT | PB5 |-|
|EN_5V_USB| Power Supply| OUT | PB6 |-|
|EN_5V_AUX| Power Supply| OUT | PB7 |-|
|CHRG_OK| Charger| IN | PA2 |-|
|PROCHOT| Charger| IN | PA1 |-|
|LED0| Front Panel| OUT | PB0 |-|
|LED1| Front Panel| OUT | PB1 |-|
|BUTTON (PD_GPIO3)| Front Panel| IN | PA0 |-|
|SCL_DISP|Front Panel|OUT|PA8| I2C3_SCL &rarr; **AF7**|
|SDA_DISP|Front Panel|I/O|PB4| I2C3_SDA &rarr; **AF7**|
|FLT| USB IO| IN| PA4 |-|