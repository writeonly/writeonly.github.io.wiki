# Co pamiętasz?

* Czy można podłączyć zewnątrzny ram?
  * 8051? Można podłączyć zewnątrzny ram. DO kogo jeszcze można było podłączyć zewnętrzny ram?
  * Jakaś atmega? która?
* Największe ośmiobitowce?
  * ATmega1284, SRAM 16KB, EEPROM 4KB, 
  * ATmega2561? SRAM 8KB ERAM -> external memory interface, XMEGA External Bus Interface 
    * For example for an ATMEGA1280 the external memory interface consist of PORTA (multiplexed data and address low byte), PORTC (address high byte), and PORTG[2:0] (RD, WR and ALE). 
    * Arduino mega
  * ATxmega128A4U? SRAM 8KB
  * Pic18? PIC18F? PIC18F67J60? Jaki? SRAM 3808B 
  * Motorole?
* Ośmiobitowce z USB?
  * Atmega42?

## Jak to miałoby działać? 

### Wersja 0 - cross kompilacja
* VM we flashu
* Kombinatory czytane z flasha

### Poprawki
1. Kombinatory czytane z EEPROM
2. Kombinatory czytane z karty i przepisywane do EEPROM
3. Kombinatory czytane z karty z systemem plików
4. Kompilacja in situ i zapisywanie do EEPROM
5. Kompilacja in situ i zapisywanie na kartę
6. Kompilator czytany karty

### Pełny schemat kompilacji in situ
1. Wczytaj kompilator z karty do EEPROM
2. Wczytaj program z karty, skompiluj go i zapisz na kartę
3. Wczytaj program z karty do EEPROM

## Peryferia
Czy to tak działa że wszystko za wyjątkeim karty pamięci i XRAMu można podpiąć po I2C?

* Karta na SPI
* 40x4 LCD, (ZX 24×32), (A 40×24), (C64 40x25, C128 80x50) 
  * ale chcem 80x24, jak?
  * 40x32 to jest 8 wyświetlaczy, z muliplekserem 3 linie plus aktywator czyli 4 linie
  * wyświetlacze na I2C
  * Epapier? https://botland.com.pl/raspberry-pi-pico-hat-klawiatury-i-wyswietlacze/20104-wyswietlacz-e-paper-e-ink-37-480-x-280-px-spi-czarno-bialy-do-raspberry-pi-pico-waveshare-20123-5904422380175.html
* Klawiatura?
  * na I2C - https://botland.com.pl/moduly-rozszerzen-unit/21897-mini-klawiatura-keyboard-cardkb-v11-atmega8a-modul-rozszerzen-unit-do-modulow-deweloperskich-m5stack-u035-b-6972934173782.html
* Podłączenie do komputera?
* Pamięć zewnętrzna? 
  * Porty A C
  * EEPROM 
    * EEPROM - I2C - 256kB - https://botland.com.pl/gravity-konwertery-i-przetworniki/13242-dfrobot-gravity-modul-z-pamiecia-eeprom-i2c-256kb-5903351243667.html
    * https://botland.com.pl/pamieci-eeprom/17704-st25dv16k-tag-rfid-z-pamiecia-eeprom-16kb-i2c-stemma-qtqwiic-adafruit-4701-5904422354541.html
    * EEPROM - I2C Qwiic - 512kb - SparkFun COM-18355 - https://botland.com.pl/pamieci-eeprom/20236-dodatkowa-pamiec-eeprom-i2c-qwiic-512kb-sparkfun-com-18355-5904422352233.html

