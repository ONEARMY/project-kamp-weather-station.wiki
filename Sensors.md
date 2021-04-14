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
* attempt by @jerzeek
## 4. wind intensity
* 2 Axis Ultrasonic Anemometer
  * PROS: measures both intensity and direction, inexpensive, DIY, high precision, high reliability, low power
  * CONS: challenging electronics
  * resources: [Soldernerd.com](https://soldernerd.com/arduino-ultrasonic-anemometer/),[Digital Measurement (getting 81kS/s ++) ](http://www.optiloading.be/willem/Arduino/speeding.pdf), [Analog phase shift measurement (flow)](http://dx.doi.org/10.1063/1.1140614)
  * Hardware: (?)
  * attempt by @Anze-, not yet started
## 5. wind direction
## 6. temperature
* attempt by @jerzeek, in progress
## 7. humidity
* attempt by @jerzeek, in progress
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
