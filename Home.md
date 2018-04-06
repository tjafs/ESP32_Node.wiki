## Struktur av programvare

Hver enkel komponent får en egen fil der metoder, klasser og funksjoner for denne finnes.
Disse kan så kalles opp i main.py
lora_read(), lora_write() eller kanskje litt mer ordentlig med objekter lora.read(), lora.write() etc bør brukes. 

main.py kjører en loop som henter inn data, filtrerer dette, pakker og sender dataene.
main kjører kun så lenge som en eller annen pinne ligger høy/lav, slik at vi kan hoppe ut av loopen og debugge.

## ANSI fargekoder av logger

µP viser meldinger prioritert i hendhold til følgende fargekoder.

debug = fet grå

info = hvit

warn = fet gul

warning = fet gul

error = rød

critical = fet rød

## ESP32 Loboris

Det skal i prinsipper være helt mulig å bygge på Linux, men her blir det fort biblioteksversjonskrøll. Kanskje noen burde laget en flatpack eller liknende.  

Bygging på Windows og brenning av fastvare:

Last ned ferdig byggemiljø til windows fra [[https://dl.espressif.com/dl/esp32_win32_msys2_environment_and_toolchain-20180110.zip|her]]

Kopilering:

Pakk ut og start minigw32.exe

`git clone https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo.git`

`cd MicroPython_ESP32_psRAM_LoBo/MicroPython_BUILD`

`./BUILD.sh menuconfig`

`./BUILD.sh all`

Bruk flash script i firmware mappen eller

`./BUILD.sh flash`

#Bruk Putty, Screen etc eller

`./BUILD.sh monitor`

Dersom det oppstår feil så fungerer det stort sett å bare kjøre kommandoene på ny. Poenget med å kjøre flashing script et at den flasher mer enn en fil (bootloader etc).