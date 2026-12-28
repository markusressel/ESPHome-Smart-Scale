<h1 align="center">
  ESPHome-Smart-Scale
</h1>

<h4 align="center">An ESPHome based Smart Scale.</h4>

<p align="center"><img src="images/hass-dashboard.png" width=512 alt="Home Assistant Example Card"></p>
<p align="center"><img src="images/scale-hardware.jpg" width=512 alt="Modified Scale Hardware"></p>

## Features

* [x] Based on [ESPHome][esphome]
* [x] Realtime transmission to Home Assistant
* [x] On-device mapping of raw sensor values to Kg scale (or whatever unit you want to use instead)
* [x] Automatically accounts for sensor shifts due to temperature changes
* [x] Instant tare with a click of a button

## Bill of materials

| Part | Image | Details | Shop |
|------|-------|---------|------|
| Bathroom scale | <img src="images/scale-hardware.jpg" width="110" alt="Bathroom scale"> | Any digital scale with four load cells, one in each foot. Its own electronics are not used. | One you already have |
| 4 × load cell, 50 kg | <img src="images/part-load-cell.svg" width="110" alt="Load cell"> | Usually already in the scale: only buy them to replace broken ones. Half-bridge type with 3 wires, 200 kg in total. | [BerryBase][shop-cell-berrybase], [SparkFun][shop-cell-sparkfun] |
| HX711 module | <img src="images/part-hx711.svg" width="110" alt="HX711 module"> | 24-bit ADC for load cells. Green board with the pins `E+` `E-` `A-` `A+` `B-` `B+` and `GND` `DT` `SCK` `VCC`. | [BerryBase][shop-hx711-berrybase] |
| Seeed Studio XIAO ESP32-C6 | <img src="images/part-xiao-esp32c6.svg" width="110" alt="XIAO ESP32-C6"> | 2.4 GHz Wi-Fi 6, USB-C, onboard antenna, 21 × 17.8 mm. Other ESP32 and ESP8266 boards work as well, see [Wiring](#wiring). | [Seeed Studio][shop-xiao-seeed], [BerryBase][shop-xiao-berrybase] |
| USB power supply and USB-C cable | <img src="images/part-usb-power-supply.svg" width="110" alt="USB power supply"> | 5 V, 1 A is enough. The cable stays connected, since the scale is always on. | Any |

You also need thin wire, a soldering iron and solder.

## Flashing the firmware

* Create a new ESPHome configuration YAML file
* Copy the contents of [esphome_hx711_smart_scale.yaml](esphome_hx711_smart_scale.yaml) into it
* The scale itself is a [package](https://esphome.io/components/packages/). Let ESPHome download it from GitHub, instead of
  using the file in this repository:

  ```yaml
  packages:
    smart_scale: github://markusressel/ESPHome-Smart-Scale/packages/smart-scale.yaml@master
  ```

  Use a commit instead of `master` if the scale should only change when you want it to.
* Customize the basic device configuration (Board, WiFi, etc.) to your liking. The pins of the HX711 are the substitutions
  `dout_pin` (default: `D0`) and `clk_pin` (default: `D1`).
* Flash it onto your ESP based board

## Wiring

Connect the load cells to the HX711, and the HX711 to the ESP board as shown:

![Wiring diagram: four 50 kg load cells, HX711 and XIAO ESP32-C6](images/wiring-diagram.svg)

The white and black wires join the four load cells into a ring. The red wires go to the HX711:

| Load cell        | HX711 |
|------------------|-------|
| 1 (top left)     | `E+`  |
| 2 (top right)    | `A-`  |
| 3 (bottom left)  | `A+`  |
| 4 (bottom right) | `E-`  |

`B+` and `B-` stay unconnected.

| HX711 | XIAO ESP32-C6 | Substitution |
|-------|---------------|--------------|
| `GND` | `GND`         |              |
| `DT`  | `D0` (GPIO0)  | `dout_pin`   |
| `SCK` | `D1` (GPIO1)  | `clk_pin`    |
| `VCC` | `3V3`         |              |

* Power the HX711 with 3.3 V, not 5 V: its `DT` output uses the same voltage as `VCC`, and the pins of the ESP are made
  for 3.3 V.
* The wire colors and the order of the pins can differ between manufacturers. The red wire in the diagram is the center tap
  of the load cell: the resistance between the other two wires is about twice as high as from the center tap to either of
  them.
* For another board, change `board`, the pin of `status_led` and, if needed, `dout_pin` and `clk_pin`. Remove the two
  antenna switches, they are only for the XIAO ESP32-C6. A NodeMCU v2 (ESP8266) uses `esp8266:` with
  `board: nodemcuv2` instead of `esp32:`, the `status_led` pin `GPIO2`, and the same pins `D0` and `D1` for the HX711.

## Connect to Home Assistant

Add the ESPHome device to Home Assistant via the "Integrations" page.
The sensors and buttons will automatically appear.

The configuration for the card as seen at the top relies on the 
[multiple-entity-row](https://github.com/benct/lovelace-multiple-entity-row) custom component.

<img src="images/hass-dashboard.png" width=420 alt="Dashboard Card for this Smart Scale"></p>

Lovelace Configuration:

```yaml
title: Devices
type: vertical-stack
cards:
  - type: entities
    show_header_toggle: false
    state_color: false
    entities:
      - entities:
          - entity: switch.smart_scale_continuous_tare_enabled
            name: Auto Tare
            toggle: true
          - entity: button.smart_scale_manual_tare_action
            name: Manual Tare
            type: Button
            icon: mdi:scale-balance
            tap_action:
              action: call-service
              service: button.press
              service_data:
                entity_id: button.smart_scale_manual_tare_action
          - entity: sensor.smart_scale_hx711_value
            name: Current
        entity: input_number.weight_markus
        name: Smart Scale
        icon: mdi:scale-bathroom
        secondary_info: last-changed
        state_header: Markus
        type: custom:multiple-entity-row
```

## Initial Calibration

The HX711 only delivers a raw number without a unit. To convert it to kg, the scale needs two measurements: one while it is
empty, and one with a weight you know. Everything in between is calculated from these two points.

You need a known weight, the heavier the better: a small error matters less when the two measurements are far apart. The
easiest one is yourself, weighed on another scale right before. A 20 liter water container works as well, but weigh it too
instead of relying on its volume.

### 1. Read the raw value of the empty scale

1. Place the scale on a hard, level floor, with nothing on it, and wait about 5 seconds.
2. Press the button "Smart Scale Update Raw Value" in Home Assistant.
3. Write down the value of the sensor "Smart Scale HX711 Raw Value". It can be negative.

The sensor only changes when you press the button. The value fluctuates a bit each time, which is fine.

### 2. Read the raw value with the known weight

1. Put the known weight on the scale, or step on it and stand still, and wait about 5 seconds.
2. Press "Smart Scale Update Raw Value" again while the weight is still on the scale. Use your phone, or ask someone else.
3. Write down the new value of "Smart Scale HX711 Raw Value".

It has to be clearly different from the first one. If it isn't, check the [wiring](#wiring).

### 3. Set the values in the YAML configuration

| Substitution             | Value                                    | Example   |
|--------------------------|------------------------------------------|-----------|
| `raw_value_empty`        | raw value of the empty scale (step 1)    | `-481989` |
| `raw_value_known_weight` | raw value with the known weight (step 2) | `1339163` |
| `known_weight`           | the known weight in kg                   | `88.3`    |

```yaml
substitutions:
  raw_value_empty: "-481989"
  raw_value_known_weight: "1339163"
  known_weight: "88.3"
```

Then flash the firmware again.

### 4. Tare and check

1. With nothing on the scale, press "Smart Scale Manual Tare Action". Don't skip this: the scale remembers its old tare
   offset, even after flashing.
2. "Smart Scale HX711 Value" now shows 0 kg.
3. Put the known weight on the scale again. It should show the weight you entered. If it doesn't, repeat the calibration.

### Without Home Assistant

The raw values are also in the logs of ESPHome, which you can read over USB or Wi-Fi. Set the log level to `DEBUG` first,
the example configuration only logs errors:

```yaml
logger:
  level: DEBUG
```

Look for lines with `Got value`. Set the level back after the calibration, since the scale logs several values per second.

## Auto Tare

The raw values drift slightly over time, f.ex. with the room temperature. "Smart Scale Continuous Tare Enabled" (on by
default) corrects this by slowly shifting the zero point, as long as the scale shows less than 10 kg.

This is intentionally slow: with the example values above about 0.15 kg per minute. Don't leave things lighter than 10 kg
on the scale, since they are slowly tared away as well.

## Manual Tare

If the Auto Tare is too slow, press "Smart Scale Manual Tare Action" to make the current load the new 0 kg. Only do this
while the scale is empty. If you pressed it with a load by accident, press it again with nothing on the scale.


# License

CC0 see [LICENSE](LICENSE)

[esphome]: https://esphome.io/
[shop-cell-berrybase]: https://www.berrybase.de/en/load-cell-load-sensor-50kg
[shop-cell-sparkfun]: https://www.sparkfun.com/load-sensor-50kg-generic.html
[shop-hx711-berrybase]: https://www.berrybase.de/en/hx711-24-bit-a-d-weight-sensor
[shop-xiao-seeed]: https://www.seeedstudio.com/Seeed-Studio-XIAO-ESP32C6-p-5884.html
[shop-xiao-berrybase]: https://www.berrybase.de/en/seeed-xiao-esp32-c6-wi-fi-6-ble-5.0-zigbee-thread-512kb-sram-4mb-flash-uart-spi-risc-v-019f466b67fa700690e84a8dff9cbf19
