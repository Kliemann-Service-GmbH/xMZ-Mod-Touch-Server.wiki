* [[Hinweis|hinweis]]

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