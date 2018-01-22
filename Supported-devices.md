This page lists the Domoticz device types that are currently supported by Reacticz. When a device is not supported yet, a special widget will be displayed with some debug information.

## Controls

This section lists the interactive widgets that Reacticz can display.

Type | Comment | Screenshot
---- | ------- | ----------
Blinds | Supports Blinds, Blinds Inverted, Venetian Blinds (EU/US), ASP | ![blinds](https://cloud.githubusercontent.com/assets/12050155/24117496/c49d9b0c-0daa-11e7-824e-05298626c6de.png)
Dimmer | Hue lights and other dimmer-type devices are supported. Turns into a simple on/off switch when resized to a 1x1 block. | ![dimmer](https://cloud.githubusercontent.com/assets/1903597/21552962/8a9941d4-ce05-11e6-92d5-65ca7f9d1df1.gif) (needs update)
Door Lock | Since v0.1.21. Icon is hidden when resized to a 1x1 block. | locked:<br> ![lock closed](https://user-images.githubusercontent.com/1903597/34229626-4822ec7c-e5d5-11e7-9f98-8681fa01055e.PNG) <br>unlocked:<br> ![lock open](https://user-images.githubusercontent.com/1903597/34229627-4847f24c-e5d5-11e7-9ff9-b7e84ae2cd79.PNG)
Group | Behaves like an On/Off switch, with an extra 'mixed' state when the controlled devices are not all on or off. | ![group](https://cloud.githubusercontent.com/assets/1903597/21552972/93fd8c6c-ce05-11e6-845d-2b53c8f54f02.gif)
MediaPlayer | Simple On/Off switch only at the moment. Supports Sonos and Squeezebox devices. | ![mediaplayer](https://cloud.githubusercontent.com/assets/11230573/22400757/2a8bc4b2-e5be-11e6-9546-7580fef4257a.png)
On/Off Switch |  | ![switch](https://cloud.githubusercontent.com/assets/1903597/21552964/8e6b1710-ce05-11e6-8ed0-cc42b2665cca.gif)
Push On/Off | Looks like the On/Off switch above, but behaves as a push button. |
RGBW | On/Off switch, swatch bar and hue bar. Turns into a simple on/off switch when resized to a 1x1 block. | ![rgbw](https://cloud.githubusercontent.com/assets/12050155/24117690/80f5527c-0dab-11e7-8e09-a08a40012e7b.png)
Selector | Both buttons and select-type layouts are supported. The 'hide off' option from Domoticz is also respected. | ![selector1](https://cloud.githubusercontent.com/assets/1903597/22441172/a3da989c-e736-11e6-9a02-ce02a8c92c4c.png) ![selector2](https://cloud.githubusercontent.com/assets/1903597/22441175/a6527806-e736-11e6-9097-149a2ffccef0.png)
Scene | Stateless, acts like a push button. Clicking on it triggers the scene. | ![scene](https://cloud.githubusercontent.com/assets/1903597/21553174/3c9381fa-ce07-11e6-8c7b-e1a80b1073fe.png)
Thermostat | Value blinks while modified, and stops blinking after it has been updated. | ![thermostat](https://cloud.githubusercontent.com/assets/11230573/22352286/c78de244-e41b-11e6-82da-da51f23e2913.png)

## Sensors & virtual devices

This section lists the non-interactive widgets, such as sensors and other custom information. Since v0.1.20, the icon can be hidden by reducing the widget width to 1 block. 

Type | Comment | Screenshot
---- | ------- | ----------
Alert |  | ![alert](https://cloud.githubusercontent.com/assets/1903597/22441076/282ce22c-e736-11e6-8d5d-073ddf319289.png)
Contact | Also works with "Contact Door" sensors since v0.1.19 | ![closed](https://cloud.githubusercontent.com/assets/11230573/22409277/af1bd41e-e687-11e6-864a-875974144bb1.png) ![open](https://cloud.githubusercontent.com/assets/11230573/22409279/b1578ac0-e687-11e6-994a-156418f08fd0.png)
Energy | P1 smart meter is supported (displays PROD and CONS only). | ![energy](https://cloud.githubusercontent.com/assets/11230573/22352289/ca108422-e41b-11e6-8ab1-41d838cc2639.png)
Gas |  | ![gas](https://cloud.githubusercontent.com/assets/1903597/22573994/481db07a-e9ac-11e6-9af3-8427a52a46a2.png)
Lux sensor |  | ![lux](https://cloud.githubusercontent.com/assets/11230573/22843842/a50efa70-efdb-11e6-93b3-c2076c08423a.png)
Motion sensor |  | ![motion_off](https://cloud.githubusercontent.com/assets/11230573/22843886/dd30a002-efdb-11e6-9665-7bbceb5e4e46.png) ![motion_on](https://cloud.githubusercontent.com/assets/11230573/22843888/df0df294-efdb-11e6-9255-bf069ffb3a02.png)
Percent | The doughnut chart is dynamic and reflects the value. | ![percent](https://cloud.githubusercontent.com/assets/11230573/22352023/ba3b35fc-e41a-11e6-975c-edbc379bdf60.png)
Rain gauge |  | ![rain_gauge](https://cloud.githubusercontent.com/assets/11230573/22843799/6bda1870-efdb-11e6-9fe2-79bbe7197935.png)
RFXMeter | Icon might change depending on the unit type (eg. Gas). | ![meter](https://cloud.githubusercontent.com/assets/1903597/22620105/688b19de-eb04-11e6-83df-969ffff616d9.png)
Smoke detector | Automatic detection for KD101 detector only at the moment. File an issue to add another type. See [#94](https://github.com/t0mg/reacticz/pull/94) for a manual detection method. | ![smoke](https://cloud.githubusercontent.com/assets/11230573/22858137/fb05ea04-f0b4-11e6-9ed1-c75a09743fbc.png)
Text | Virtual Text devices show up as a simple text box. Since v0.1.18, the following HTML tags are supported: `a, b, blockquote, br, caption, code, div, em, h3, h4, h5, h6, hr, i, img, li, nl, ol, p, pre, strike, strong, table, tbody, td, th, thead, tr, ul`. Inline styling and some attributes are removed to prevent common XSS vectors. | 
Weather (Baro) | Temp + Humidity + Baro device type. | ![weather](https://cloud.githubusercontent.com/assets/1903597/21553236/94acbbf4-ce07-11e6-9b05-058c7365c22e.png)
Weather (Temp/Humidity) | Temp, Humidity and Temp + Humidity device type are all supported. | ![temp](https://cloud.githubusercontent.com/assets/11230573/22843968/3230283e-efdc-11e6-802e-09eaa9c3574f.png) ![temp2](https://cloud.githubusercontent.com/assets/11230573/22843969/333b0294-efdc-11e6-9808-6fa0ca6e70c6.png) ![temphum](https://cloud.githubusercontent.com/assets/11230573/22844034/7f3458da-efdc-11e6-87b1-a41d586117f2.png) ![humidity](https://cloud.githubusercontent.com/assets/11230573/22844013/67686c14-efdc-11e6-87c6-1df25e319e15.png)
Weather (Various) | Solar radiation, UV and Visibility device type | ![radiation](https://cloud.githubusercontent.com/assets/11230573/22843965/30a5f87c-efdc-11e6-939b-47c2efe7980d.png) ![uvi](https://cloud.githubusercontent.com/assets/11230573/22843972/34aacdee-efdc-11e6-90ef-3707e27555bf.png) ![visibility](https://cloud.githubusercontent.com/assets/11230573/22843973/35ad7f7a-efdc-11e6-8fa0-61327cfc9f33.png)
Wind | Bearing is indicated by the orientation of the arrow icon. | ![wind](https://cloud.githubusercontent.com/assets/1903597/22501170/e2249062-e867-11e6-8c02-68e66412a7c3.png)