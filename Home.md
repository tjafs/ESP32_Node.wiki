## ESP32 Loboris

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