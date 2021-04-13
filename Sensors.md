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
  * attemps: [Piezo Disdrometer](/ONEARMY/project-kamp-weather-station/wiki/Piezo-Disdrometer), @Anze-, in progress
## 3. ambient light
* attempt by @jerzeek
## 4. wind intensity
## 5. wind direction
## 6. temperature
* attempt by @jerzeek, in progress
## 7. humidity
* attempt by @jerzeek, in progress
## 8. acoustic sound level
* attempt by @Anze-, in progress
