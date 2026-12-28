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
* [x] Instant tare with a click of a button, or by tapping on the scale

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

## Calibration

Every scale has to be calibrated once. Bought scales are calibrated in the factory, but that calibration is stored in the
original electronics, which the HX711 and the ESP board replace. Afterwards the scale keeps its calibration, even without
power.

You need a known weight, the heavier the better. The easiest one is yourself, weighed on another scale right before.

1. Place the scale on a hard, level floor, with nothing on it.
2. In Home Assistant, set "Smart Scale Calibration Weight" to the known weight in kg.
3. Press "Smart Scale Start Calibration" and leave the scale empty. "Smart Scale Calibration Status" shows what to do next.
4. After about 15 seconds it shows "Step 2 of 2": put the weight on the scale, or step on it and stand still.
5. When it shows "Done", the scale is calibrated. "Smart Scale HX711 Value" now shows the known weight.

If it shows "Cancelled", the raw values were not changed. If no weight was detected although it was on the scale, check the
[wiring](#wiring).

### Change the calibration by hand

The calibration consists of three values. You can change them in Home Assistant at any time, without flashing again:

| Entity                                          | Value                                  | Example   |
|-------------------------------------------------|----------------------------------------|-----------|
| "Smart Scale Calibration Weight"                | the known weight in kg                 | `88.3`    |
| "Smart Scale Calibration Raw Value Empty"       | raw value of the empty scale           | `-481989` |
| "Smart Scale Calibration Raw Value With Weight" | raw value with the known weight         | `1339163` |

If you calibrated with the wrong weight, just correct "Smart Scale Calibration Weight". Write the three values down before
you erase the flash or replace the board, then you can enter them again instead of repeating the calibration.

## Auto Tare

Since the raw values will drift slightly due to room temperature etc., over time the scale might
shift up or down a bit. To combat this you can use the "Auto Tare" feature, which will automatically
shift the whole curve to keep it at 0 Kg. The adjustment is only done while there is less than 10 Kg on the scale.
It is enabled by default and can be turned off using the "Smart Scale Continuous Tare Enabled" switch.

This process is intentionally very slow (about 0.15 Kg per minute in my case), so don't expect it to adjust
within a minute. In practice no big differences should occur though, if the scale is powered at all times.

Note that this also means that anything lighter than 10 Kg will slowly be tared away if you leave it on the scale.

### How does this relate to the calibration?

Auto Tare does **not** change your calibration. Instead, it uses a separate **offset**, which is added to the raw value
before it is converted to Kg. This way the values you calibrated always stay the way they are, and you can
see how far the scale has drifted since then.

If you want to watch this live, have a look at these sensors:

* **Smart Scale Auto Tare Zero Calibration Offset**: The current offset. This is a raw value, so to get an idea of what it
  means in Kg you have to compare it to your calibration. In my case a value of about `20600` is equal to 1 Kg.
* **Smart Scale Calibration Deviance**: The difference between the current raw value and the raw value that is currently
  used as 0 Kg. While the scale is empty, this is what Auto Tare still has to correct.

Since only the 0 Kg point is shifted, Auto Tare can not fix a wrong calibration. If the scale shows 0 Kg when it is empty,
but your weight is off, you need to do the [calibration](#calibration) again.

Auto Tare is paused while the calibration is running. The offset is reset to 0 when the calibration is done, or when you
change the "Smart Scale Calibration Raw Value Empty" yourself.

## Manual Tare

If the Auto Tare is too slow or you want to force a manual tare at any point you can use the "Smart Scale Manual Tare Action"
button. This will immediately set the offset to make the current weight be the 0 Kg value, so make sure that there is
nothing on the scale when you press it. If you did this by accident, simply press it again when the scale is empty.

## Tap Tare

Just like with a lot of "normal" scales, you can also tare by shortly tapping on the scale with your foot. To detect this,
the scale looks for a short load of at least 3 Kg (for less than 1.5 seconds), and then waits until the
scale is calm again for a couple of seconds before it does the tare.

Since stepping on the scale to measure yourself takes longer than that, it is not detected as a tap. The same goes for moving
around while you are standing on it, since taps are only detected while there is less than 10 Kg on the scale.

If you don't want this, you can turn it off using the "Smart Scale Tap Tare Enabled" switch.

## When was the last tare?

The "Smart Scale Last Tare" sensor shows when the last tare was done, no matter if it was done by Auto Tare, by tapping on
the scale, by pressing the button or by the calibration. Since Auto Tare does a lot of tiny adjustments, it only counts
after it has shifted the scale by 0.1 Kg. The time is provided by Home Assistant, so a tare that is done without a
connection to it since the last restart will not show up here.


# License

CC0 see [LICENSE](LICENSE)

[esphome]: https://esphome.io/
[shop-cell-berrybase]: https://www.berrybase.de/en/load-cell-load-sensor-50kg
[shop-cell-sparkfun]: https://www.sparkfun.com/load-sensor-50kg-generic.html
[shop-hx711-berrybase]: https://www.berrybase.de/en/hx711-24-bit-a-d-weight-sensor
[shop-xiao-seeed]: https://www.seeedstudio.com/Seeed-Studio-XIAO-ESP32C6-p-5884.html
[shop-xiao-berrybase]: https://www.berrybase.de/en/seeed-xiao-esp32-c6-wi-fi-6-ble-5.0-zigbee-thread-512kb-sram-4mb-flash-uart-spi-risc-v-019f466b67fa700690e84a8dff9cbf19
