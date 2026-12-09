# WipperSnapper Boards - Hardware Description Models for Adafruit IO WipperSnapper

This repository contains Adafruit and user-submitted description models of hardware for use with Adafruit.io.

These hardware description models (HDMs) are similar in concept to IoT "digital twins", virtual representations of physical development boards. They contain everything Adafruit.io needs to know about the device connecting to it.

# Contributing
If you do not see the board you want to use with Adafruit IO on this repository, [follow this how-to guide on the Adafruit Learning System for full instructions about adding a board to this repository](https://learn.adafruit.com/how-to-add-a-new-board-to-wippersnapper).

https://learn.adafruit.com/how-to-add-a-new-board-to-wippersnapper/overview

# What is a hardware description model?
A hardware description model (HDM) describes the contents (information, properties, physical components) of a development board.

## Information
Information related to the hardware including the hardware's name, description and unique identifiers.

| Property    | Required | Data Type | description                                             |
|-------------|----------|-----------|---------------------------------------------------------|
| boardName   | Yes      | String    | Hardware name                                           |
| mcuName     | Yes      | String    | Microcontroller name                                    |
| mcuRefVoltage     | Yes      | Float    | Microcontroller's maximum voltage reference, in Volts.                                    |
| displayName | Yes      | String    | Adafruit IO Device name                                 |
| description  | No      | String    | Device description                                       |
| productURL | Yes      | String      | Link to board's homepage. |
| documentationURL | Yes      | String      | Link to board's documentation. |


### Naming Scheme, boardName
A `boardName` MAY ONLY contain lower case ASCII letters, numbers, and the dash character (“-”).


## Components

Components are ports such as digital pins or analog pins. These components are defined within the `components` array.

\
Each hardware component is defined by adding the following to the `.json` description file:

| Property       | Required | Data Type | description                                                                            |
|----------------|----------|-----------|----------------------------------------------------------------------------------------|
| name           | yes      | string    | Component type. Components connected to hardware externally are prefixed by `external_`|
| displayName    | yes       | string    | Human-readable display name for Adafruit IO                                            |
| dataType       | yes      | string    | Expected data type from component                                                      |
| max_resolution | no       | int16     | Max resolution of an analog component, in bits                                         |


The following properties are set by the WipperSnapper web application. **You do not need to define these values**:

| Property       | Required | Data Type | description                                                                            |
|----------------|----------|-----------|----------------------------------------------------------------------------------------|
| mode  | no       | int16     | Component mode. See `mode` for type descriptions.                              |
| direction      | no       | bool      | Defines the direction of a component, either input (`0`) or output (`1`).              |
| pull           | no       | bool      | Defines the pull direction of a component, either up (`0`) or down (`1`).              |
| period         | no       | float     | Number of milliseconds between measurements.   |


### Sensor Components

## I2C Components

Hardware exposing the I2C bus may add an `i2cPorts` array to its HDM.

The following HDM snippet defines an I2C interface on port 0 with a `SDA` GPIO pin of `34` and a `SCL` GPIO pin of 33.

```
"i2cPorts": [
    {
        "i2cPortId": "0",
        "SDA": 34,
        "SCL": 33
    }
],
```

Each `i2cPorts` entry may also include an optional `default` boolean (defaults to `false`) marking the port that is enabled/selected by default. If no port is flagged, the port with the lowest `i2cPortId` is the default. Boards with more than one I2C port (for example, a STEMMA QT connector on a second port) should flag the default port explicitly:

```
"i2cPorts": [
    {
        "i2cPortId": 0,
        "SDA": 41,
        "SCL": 40
    },
    {
        "i2cPortId": 1,
        "SDA": 41,
        "SCL": 40,
        "default": true
    }
],
```

## SPI Components

Every HDM must include a `spiBuses` array describing the SPI buses the hardware exposes. Each entry has `miso`, `mosi`, and `sck` keys, and each value is the `name` of a pin in the `digitalPins` array. Hardware without an SPI bus should use an empty array: `"spiBuses": []`.

The following HDM snippet defines an SPI bus using the `D37` pin for MISO, the `D35` pin for MOSI, and the `D36` pin for SCK.

```
"spiBuses": [
    {
        "miso": "D37",
        "mosi": "D35",
        "sck": "D36"
    }
],
```

Boards with more than one SPI bus (for example, a Raspberry Pi's `SPI0` and `SPI1`) add an entry for each one:

```
"spiBuses": [
    {
        "miso": "D9",
        "mosi": "D10",
        "sck": "D11"
    },
    {
        "miso": "D19",
        "mosi": "D20",
        "sck": "D21"
    }
],
```

# Examples

Example hardware descriptions can be found in the `boards/` directory.

# Automatic Configuration File - magic.json

The magic.json file is a metadata file that provides information about the export of the board from Adafruit IO. It contains details about the board's on-board components such as sensors, actuators, LEDs, and other peripherals. This file is used by Adafruit IO to understand the capabilities of the board and how to interact with it.
