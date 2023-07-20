First, If you own an F150 year model before 2021, stop reading your vehicle is not supported.

Technical details related to Ford Architecture related to Comma3 and OpenPilot can be found here: 
[OpenPilot Wiki](https://github.com/commaai/openpilot.wiki.git)


***

## Is my vehicle compatible:
The 2021+ F150 comes with many confusing packages, and the supply chain shortages also meant some placeholder packages existed such as: "Prep" packages.

I've tried distilling the information I found from various sites into the chart below. I've created an Appendix at the end with screenshots of the data I've found related to the Co-Pilot 360 packages.

In summary, Adaptive Cruise Control with Lane Centering is needed for Comma 3 (C3) to assist with driving. Using the Co-Pilot 360 table below is a guide but additional steps should be taken to confirm the vehicle is compatible. 

**First**, ensure you have these options on your steering wheel:

<img src="https://github.com/sheaduncan/openpilot/assets/22713956/718da1c8-5d02-4e43-ac26-aeecd16321db" width="250" height="250">

&nbsp;

**Second**, using the touchscreen navigation, go to: Features > Driver Assistance > Cruise Control and confirm the "Lane Centering" option is available.

<img src="https://github.com/sheaduncan/openpilot/assets/22713956/4eb2dd3c-38a3-432d-8e2d-cab2469dc6cb" width="500" height="350">

_*Ford F-150 Co-Pilot 360 Assist 2.0 video how-to: [Ford.com](https://www.ford.com/support/vehicle/f150/2021/how-to-videos/video-library/ford-technology/6288146179001?name=ford-co-pilot360-assist-20-on-f-150)_

&nbsp;
&nbsp;

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->

Ford Co-Pilot 360 Options (21+ F150) | Co-Pilot 360 | Assist | Assist+ | Active 2.0 | Co-Pilot 360 2.0 (2023+) | Assist 2.0 (2023+) | BlueCruise 1.0 w/ Active Park Assist 2.0 (2023+)
-- | :---: | :---: | :---: | :---: | :---: | :---: | :---:
Auto High-Beam Headlamps | X | X | X | X | X | X | X
BLIS (Blind Spot Information System) | X | X | X | X | X | X | X
Cross-Traffic Alert | X | X | X | X | X | X | X
Lane-Keeping* | X | X | X | X | X | X | X
Lane-Centering |   |   | X | X |   | X | X
Pre-Collision Assist with Automatic Emergency Braking (AEB) | X | X | X | X |   | X | X
Post-Collision Braking |   |   | X | X | X | X | X
Rear View Camera | X | X | X | X | X | X | X
Adaptive Cruise Control |   |   | X | X |   | X | X
Stop-and-Go |   |   | X | X |   | X | X
Voice-Activated Touchscreen Navigation |   |   | X | X |   | X | X
Connected Built-in Navigation |   |   |   | X |   | X | X
Evasive Steering Assist |   |   | X | X |   | X | X
Reverse Brake Assist |   |   |   | X | X | X | X
Reverse Sensing System |   |   |   | X | X | X | X
Intelligent Adaptive Cruise Control |   |   |   | X |   | X | X
Speed Sign Recognition |   |   |   | X |   | X | X
Intersection Assist |   |   |   | X |   | X | X
BlueCruise |   |   |   | X |   |   | X
Active Park Assist 2.0 |   |   |   | X |   |   | X
<!--EndFragment-->
_*Lane keep assist will alert drivers if they drift outside of the marked lines for their lane. This is done with a vibration tactile feedback in the wheel, and a small amount of automatic wheel turning if needed. The car will not steer itself or stay centered in the lane._


***

## Purchasing a Comma 3, Q4 Harness and Red Panda Kit:

Comma's Website: [Comma 3](https://comma.ai/shop/comma-three)



Example purchase screen:

<img src="https://github.com/sheaduncan/openpilot/assets/22713956/3b555deb-4080-4635-9b2e-c3d96a08e2f2" width="450" height="400">

_Note: Ford Q4 Harness is toward the bottom under "Development Harnesses"_

**Additional hardware recommendations:**

[USB OTG Cable - 3.3FT (3.1 Gen 2)](https://www.amazon.com/dp/B09Y92XBC3?psc=1&ref=ppx_yo2ov_dt_b_product_details)

[USB-A to USB-A - 5FT (USB 3.0)](https://www.amazon.com/dp/B08LNCTCJS?psc=1&ref=ppx_yo2ov_dt_b_product_details)


***

## Installation:

<img src="https://github.com/sheaduncan/openpilot/assets/22713956/8d7c6f9d-cfad-46f0-afc0-2281fc253624" width="750" height="500">


***


### Additional Resources Data:
![image](https://github.com/sheaduncan/openpilot/assets/22713956/d9f48d36-efc3-4ae5-ae96-46a180cdc843)
![image](https://github.com/sheaduncan/openpilot/assets/22713956/1e6df061-3d14-46ea-9ae6-ab2d083dcf9f)
![image](https://github.com/sheaduncan/openpilot/assets/22713956/46739d5c-b7b1-4c22-9b5d-c166c4cdced9)
![image](https://github.com/sheaduncan/openpilot/assets/22713956/6e260bc9-33ea-47a2-b7c0-dde36f065168)
![image](https://github.com/sheaduncan/openpilot/assets/22713956/37a359fb-3de8-4708-b2d8-2fdc67c48248)





