As discussed in the [Working Requirements](/ONEARMY/project-kamp-weather-station/wiki/Workign-Requirements) we will need to measure 8 parameters. To match power self-sufficiency and cost requirements we will divide the sensors in two categories: low consumption and standard consumption:

Standard consumption: (we can accept a higher power consumption for these sensors since mounted on the master)
1. rainfall
2. solar radiation

Low consumption:
<ol start=3>
<li>ambient light</li>
<li>wind intensity</li>
<li>wind direction</li>
<li>temperature</li>
<li>humidity</li>
<li>acoustic sound level</li>
</ol>

For each parameter we will here discuss what sensors have been considered, attempts, tests and results.
It would be nice to include: paper citations (DOI or other if not doi not available), exact hardware, materials source and availability. 


## 1. rainfall
* tipping bucket: 
  * PROS: low power, available off the shelf (might require reverse-engineering?)
  * CONS: mechanical (wear and tear), harder to DIY and calibrate
  * attemps: ...
* piezoelectric disdrometer: 
  * PROS: high resolution, no mechanical parts, cheap, easy to DIY
  * CONS: sensor rusting (for unenclosed design), not available off the shelf
  * resources: [M.T. Charact. and Design of Circuit for Piezoelectric Acoustic Disdrometer, Ravi Bagree, Delft](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.1028.3905&rep=rep1&type=pdf)
  * Hardware: (?)
  * attemps: [Piezo Disdrometer](/ONEARMY/project-kamp-weather-station/wiki/Piezo-Disdrometer), @Anze-, in progress
## 3. ambient light
attempt by @jerzeek
We want to measure ambient light to where it is best to place solar panels. the intensity of light is measured in Lux, 100.000 lux is direct sunlight, 20.000 lux is in the shade on a bright day, 400 lux is sunset, 0.2 lux is a full moon at night. If we power the system by solar we could also derive the light intensity from the power generation

**Options**

* LDR (light dependent resistor)
  * pro: cheap
  * con: resistance does not tell much, no liniar response, requires analog pin
  * price: €0.37

* BH1750
  * pro: i2c communication
  * con: only up to 65000 lux
  * price: €3.30
* TSL2591
  * pro: up to 88.000 lux
  * con: more expensice
  * price: €8.35
* Solar panel
  * pro: provides power
  * con: requires a volt and amp meter to know how much it is generating (ina201)

Conclusion: bh1750 works good, but only measuring solarpanel would also work



## 4. wind intensity
* 2 Axis Ultrasonic Anemometer
  * PROS: measures both intensity and direction, inexpensive, DIY, high precision, high reliability, low power
  * CONS: challenging electronics
  * resources: [Soldernerd.com](https://soldernerd.com/arduino-ultrasonic-anemometer/),[Digital Measurement (getting 81kS/s ++) ](http://www.optiloading.be/willem/Arduino/speeding.pdf), [Analog phase shift measurement (flow)](http://dx.doi.org/10.1063/1.1140614)
  * Hardware: (?)
  * attempt by @Anze-, not yet started
## 5. wind direction
## 6. temperature
attempt by @jerzeek, in progress
We want to measure temperature over time to see hotspots and cold places on the camp.

* DS18B20 waterproof
  * pro: accurate, waterproof housing
  * con: one-wire interface(?)
  * price: €3.55

* DHT11 temperature and humidity sensor
  * pro: cheap, also humidity
  * con: not accurate
  * price: €2.80

* BME280 temperature, humidity pressure sensor
  * pro: also humidity and pressure, I2C communication
  * con: sensor on a pcb
  * price: €4.50

* Pi Pico CPU temperature sensor
  * pro: built into microcontroller, but is often a few degrees warmer than ambient

conclusion: except for the DHT11 All sensors seem to work good, the temperature and humidity sensor should be placed in a place where ambient air can easily get, but where moisture can not harm the electronics, this is easily done with the DS18B20, but more difficult with the BME280


## 7. humidity
attempt by @jerzeek, in progress
as mentioned above, BME280 works well but should be outside the box.

## 8. acoustic sound level
*  Microphone:
  * PROS: cannot provide a full audio noise spectrum (know if loud sounds are low or high pitched)
  * CONS: needs to run the whole time
  * Hardware:MAX9814+ADS1015
*  Microphone+Programmable Comparator:
  * PROS: the programmable comparator circuit lets the microcontroller sleep -> low power
  * CONS: more expensive, ADS1015 only goes up to 3 kHz, cannot provide a full audio noise spectrum( a mixed approach could get both)
  * Hardware:MAX9814+ADS1015
  * attempt by @Anze-, not yet started

## 9. Other sensors
system monitoring
* INA219 current and voltage sensor
  * makes it possible to see how the battery and solar are doing
  * price: €3.00
* SD card storage
  * SPI connected SD card storage to save measurement data
  * price: €1.95
* Real Time Clock
  * DS1307, did not work on battery power since it had no 5v


Soil sensor
* used a capacitive soil sensor, and seems to work well, one with 2 rods instead of the pcb type

## 10. Power
For the MVP I used a 6v1a solar cell from waveshare, with a 1n4001 diode inline to the TP4056 charge IC, this is connected to a 2200mah battery, the TP4056 makes sure it is charged correctly, and protects the battery.