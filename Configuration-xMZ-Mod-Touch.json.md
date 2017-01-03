# Inhalt
* <a href="#beispiele">Beispiele</a>
 * <a href="#minimale-konfiguration">minimale Konfiguration</a>
 * <a href="#komplette-konfiguration">komplette Konfiguration</a>
* <a href="#hinweis">Hinweis</a>

Der Server Prozess wird mit einer Konfigurationsdatei im JSON Format konfiguriert.

#Beispiele
## minimale Konfiguration
Diese Konfigurationsdatei kann verwendet werden wenn eine Anlage ganz neu eingerichtet werden soll. Die Fehlenden Felder werden vom Serverprozess beim ersten Schreiben der Konfigurationsdatei ersetzt.
```json
{
  "server": {
    "serial_interface": "/dev/ttyUSB0",
    "baud": 9600
  },
  "kombisensors": [
    {
      "modbus_address": 1
    },
    {
      "modbus_address": 2
    },
    {
      "modbus_address": 3
    }
  ]
}
```

## komplette Konfiguration

```json
{
  "server": {
    "serial_interface": "/dev/ttyUSB0",
    "baud": 9600
  },
  "kombisensors": [
    {
      "modbus_address": 247,
      "version": "0.0.0",
      "sensors": [
        {
          "number": 0,
          "adc_value": 0,
          "min_value": 0,
          "max_value": 0,
          "adc_value_at_nullgas": 0,
          "adc_value_at_messgas": 0,
          "concentration_at_nullgas": 0,
          "concentration_at_messgas": 0,
          "sensor_type": "NemotoNO2",
          "si": "ppm",
          "config": 0,
          "error_count": 0
        },
        {
          "number": 0,
          "adc_value": 0,
          "min_value": 0,
          "max_value": 0,
          "adc_value_at_nullgas": 0,
          "adc_value_at_messgas": 0,
          "concentration_at_nullgas": 0,
          "concentration_at_messgas": 0,
          "sensor_type": "NemotoCO",
          "si": "ppm",
          "config": 0,
          "error_count": 0
        }
      ]
    },
    {
      "modbus_address": 247,
      "version": "0.0.0",
      "sensors": [
        {
          "number": 0,
          "adc_value": 0,
          "min_value": 0,
          "max_value": 0,
          "adc_value_at_nullgas": 0,
          "adc_value_at_messgas": 0,
          "concentration_at_nullgas": 0,
          "concentration_at_messgas": 0,
          "sensor_type": "NemotoNO2",
          "si": "ppm",
          "config": 0,
          "error_count": 0
        },
        {
          "number": 0,
          "adc_value": 0,
          "min_value": 0,
          "max_value": 0,
          "adc_value_at_nullgas": 0,
          "adc_value_at_messgas": 0,
          "concentration_at_nullgas": 0,
          "concentration_at_messgas": 0,
          "sensor_type": "NemotoCO",
          "si": "ppm",
          "config": 0,
          "error_count": 0
        }
      ]
    },
    {
      "modbus_address": 247,
      "version": "0.0.0",
      "sensors": [
        {
          "number": 0,
          "adc_value": 0,
          "min_value": 0,
          "max_value": 0,
          "adc_value_at_nullgas": 0,
          "adc_value_at_messgas": 0,
          "concentration_at_nullgas": 0,
          "concentration_at_messgas": 0,
          "sensor_type": "NemotoNO2",
          "si": "ppm",
          "config": 0,
          "error_count": 0
        },
        {
          "number": 0,
          "adc_value": 0,
          "min_value": 0,
          "max_value": 0,
          "adc_value_at_nullgas": 0,
          "adc_value_at_messgas": 0,
          "concentration_at_nullgas": 0,
          "concentration_at_messgas": 0,
          "sensor_type": "NemotoCO",
          "si": "ppm",
          "config": 0,
          "error_count": 0
        }
      ]
    },
    {
      "modbus_address": 247,
      "version": "0.0.0",
      "sensors": [
        {
          "number": 0,
          "adc_value": 0,
          "min_value": 0,
          "max_value": 0,
          "adc_value_at_nullgas": 0,
          "adc_value_at_messgas": 0,
          "concentration_at_nullgas": 0,
          "concentration_at_messgas": 0,
          "sensor_type": "NemotoNO2",
          "si": "ppm",
          "config": 0,
          "error_count": 0
        },
        {
          "number": 0,
          "adc_value": 0,
          "min_value": 0,
          "max_value": 0,
          "adc_value_at_nullgas": 0,
          "adc_value_at_messgas": 0,
          "concentration_at_nullgas": 0,
          "concentration_at_messgas": 0,
          "sensor_type": "NemotoCO",
          "si": "ppm",
          "config": 0,
          "error_count": 0
        }
      ]
    }
  ]
}
```

# Hinweis
Es ist unbedingt darauf zu achten das keine Kommata `,` zu viel in der JSON Datei verwendet werden!

Hier ist ein falsches Beispiel
```json
{
  "server": {
    "serial_interface": "/dev/ttyUSB0",
    "baud": 9600
  },
  "kombisensors": [
    {
      "modbus_address": 1
    },
  ]
}
```

Diese Konfiguration ist gültig. Der einzige Unterschied ist das Komma nach der Modbus Adresse.
```json
{
  "server": {
    "serial_interface": "/dev/ttyUSB0",
    "baud": 9600
  },
  "kombisensors": [
    {
      "modbus_address": 1
    }
  ]
}
```