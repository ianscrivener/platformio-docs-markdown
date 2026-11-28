<!-- Copyright (c) 2014-present PlatformIO <contact@platformio.org>
Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at
   http://www.apache.org/licenses/LICENSE-2.0
Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License. -->

<a id="framework-esp8266-rtos-sdk"></a>

# ESP8266 RTOS SDK

* **Configuration:**
  [framework](../projectconf/sections/env/options/platform/framework.md#projectconf-env-framework) = `esp8266-rtos-sdk`

Espressif ESP8266 SDK based on FreeRTOS

> ##### Contents
> 
> * [Platforms](#platforms)
> * [Examples](#examples)
> * [Boards](#boards)

## Platforms

| Name                                                                   | Description                                                                                                                                                                                                                             |
|------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | ESP8266 is a cost-effective and highly integrated Wi-Fi MCU with built-in TCP/IP networking software for IoT applications. ESP8266 integrates an enhanced version of Tensilica’s L106 Diamond series 32-bit processor and on-chip SRAM. |

## Examples

* [ESP8266 RTOS SDK for Espressif 8266](https://github.com/platformio/platform-espressif8266/tree/master/examples?utm_source=platformio.org&utm_medium=docs)

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by horizontally.

### 4D Systems

| Name                                                                                        | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [4D Systems gen4 IoD Range](../boards/espressif8266/gen4iod.md#board-espressif8266-gen4iod) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 512KB   | 80KB  |

### Adafruit

| Name                                                                                    | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [Adafruit HUZZAH ESP8266](../boards/espressif8266/huzzah.md#board-espressif8266-huzzah) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |

### Amperka

| Name                                                                            | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [WiFi Slot](../boards/espressif8266/wifi_slot.md#board-espressif8266-wifi-slot) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |

### Doit

| Name                                                                                              | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [ESP-Mx DevKit (ESP8285)](../boards/espressif8266/espmxdevkit.md#board-espressif8266-espmxdevkit) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 1MB     | 80KB  |
| [ESPDuino (ESP-13 Module)](../boards/espressif8266/espduino.md#board-espressif8266-espduino)      | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |

### DycodeX

| Name                                                                              | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [ESPectro Core](../boards/espressif8266/espectro.md#board-espressif8266-espectro) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |

### ESPert

| Name                                                                                                  | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [ESPresso Lite 1.0](../boards/espressif8266/espresso_lite_v1.md#board-espressif8266-espresso-lite-v1) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |
| [ESPresso Lite 2.0](../boards/espressif8266/espresso_lite_v2.md#board-espressif8266-espresso-lite-v2) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |

### ESPino

| Name                                                                   | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [ESPino](../boards/espressif8266/espino.md#board-espressif8266-espino) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |

### Espressif

| Name                                                                                                    | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [Espressif ESP-WROOM-02](../boards/espressif8266/esp_wroom_02.md#board-espressif8266-esp-wroom-02)      | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 2MB     | 80KB  |
| [Espressif ESP8266 ESP-12E](../boards/espressif8266/esp12e.md#board-espressif8266-esp12e)               | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |
| [Espressif Generic ESP8266 ESP-01 1M](../boards/espressif8266/esp01_1m.md#board-espressif8266-esp01-1m) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 1MB     | 80KB  |
| [Espressif Generic ESP8266 ESP-01 512k](../boards/espressif8266/esp01.md#board-espressif8266-esp01)     | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 512KB   | 80KB  |
| [Espressif Generic ESP8266 ESP-07 1MB](../boards/espressif8266/esp07.md#board-espressif8266-esp07)      | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 1MB     | 80KB  |
| [Espressif Generic ESP8266 ESP-07S](../boards/espressif8266/esp07s.md#board-espressif8266-esp07s)       | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |
| [Generic ESP8285 Module](../boards/espressif8266/esp8285.md#board-espressif8266-esp8285)                | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 1MB     | 80KB  |
| [Phoenix 1.0](../boards/espressif8266/phoenix_v1.md#board-espressif8266-phoenix-v1)                     | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |
| [Phoenix 2.0](../boards/espressif8266/phoenix_v2.md#board-espressif8266-phoenix-v2)                     | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |
| [WifInfo](../boards/espressif8266/wifinfo.md#board-espressif8266-wifinfo)                               | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 1MB     | 80KB  |

### Heltec

| Name                                                                                                    | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [Heltec Wifi kit 8](../boards/espressif8266/heltec_wifi_kit_8.md#board-espressif8266-heltec-wifi-kit-8) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |

### ITEAD

| Name                                                                                     | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [Sonoff Basic](../boards/espressif8266/sonoff_basic.md#board-espressif8266-sonoff-basic) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 1MB     | 80KB  |
| [Sonoff S20](../boards/espressif8266/sonoff_s20.md#board-espressif8266-sonoff-s20)       | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 1MB     | 80KB  |
| [Sonoff SV](../boards/espressif8266/sonoff_sv.md#board-espressif8266-sonoff-sv)          | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 1MB     | 80KB  |
| [Sonoff TH](../boards/espressif8266/sonoff_th.md#board-espressif8266-sonoff-th)          | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 1MB     | 80KB  |

### Invent One

| Name                                                                             | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [Invent One](../boards/espressif8266/inventone.md#board-espressif8266-inventone) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |

### Lifely.cc

| Name                                                                                                   | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [Lifely Agrumino Lemon v4](../boards/espressif8266/agruminolemon.md#board-espressif8266-agruminolemon) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 2MB     | 80KB  |

### NodeMCU

| Name                                                                                               | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [NodeMCU 0.9 (ESP-12 Module)](../boards/espressif8266/nodemcu.md#board-espressif8266-nodemcu)      | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |
| [NodeMCU 1.0 (ESP-12E Module)](../boards/espressif8266/nodemcuv2.md#board-espressif8266-nodemcuv2) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |

### Olimex

| Name                                                                                            | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [Olimex MOD-WIFI-ESP8266(-DEV)](../boards/espressif8266/modwifi.md#board-espressif8266-modwifi) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 2MB     | 80KB  |

### Schirmilabs

| Name                                                                                            | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [Schirmilabs Eduino WiFi](../boards/espressif8266/eduinowifi.md#board-espressif8266-eduinowifi) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |

### SeeedStudio

| Name                                                                         | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [Wio Link](../boards/espressif8266/wio_link.md#board-espressif8266-wio-link) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |
| [Wio Node](../boards/espressif8266/wio_node.md#board-espressif8266-wio-node) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |

### SparkFun

| Name                                                                                               | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [SparkFun Blynk Board](../boards/espressif8266/sparkfunBlynk.md#board-espressif8266-sparkfunblynk) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |
| [SparkFun ESP8266 Thing](../boards/espressif8266/thing.md#board-espressif8266-thing)               | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 512KB   | 80KB  |
| [SparkFun ESP8266 Thing Dev](../boards/espressif8266/thingdev.md#board-espressif8266-thingdev)     | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 512KB   | 80KB  |

### SweetPea

| Name                                                                             | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [SweetPea ESP-210](../boards/espressif8266/esp210.md#board-espressif8266-esp210) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |

### ThaiEasyElec

| Name                                                                                      | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [ThaiEasyElec ESPino](../boards/espressif8266/espinotee.md#board-espressif8266-espinotee) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |

### WEMOS

| Name                                                                                        | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [WEMOS D1 R1](../boards/espressif8266/d1.md#board-espressif8266-d1)                         | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |
| [WeMos D1 R2 and mini](../boards/espressif8266/d1_mini.md#board-espressif8266-d1-mini)      | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |
| [WeMos D1 mini Pro](../boards/espressif8266/d1_mini_pro.md#board-espressif8266-d1-mini-pro) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 16MB    | 80KB  |

### WeMos

| Name                                                                                            | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [WeMos D1 ESP-WROOM-02](../boards/espressif8266/d1_wroom_02.md#board-espressif8266-d1-wroom-02) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 2MB     | 80KB  |

### WifiDuino

| Name                                                                            | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [WiFiduino](../boards/espressif8266/wifiduino.md#board-espressif8266-wifiduino) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |

### XinaBox

| Name                                                                                     | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [XinaBox CW01](../boards/espressif8266/xinabox_cw01.md#board-espressif8266-xinabox-cw01) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |
