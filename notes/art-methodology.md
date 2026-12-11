Notes on Chained BLDC motors
===

* [2803 bldc with AS5600 encoder](https://www.dfrobot.com/product-3005.html) ($20) ([docs](https://wiki.dfrobot.com/fit1034/#docs))
* [mks simplefoc v3.2/v3.3](https://www.aliexpress.us/item/3256810367211561.html?gatewayAdapt=glo2usa4itemAdapt) ($40)
* [sn65hvd230 can board transceiver](https://www.amazon.com/dp/B0HC3FGZLD) ($20?)

The idea is to have two BLDCs per MKS, with a single esp32 to contral each MKS.
Each esp32 is attached to a CAN bus and there's a manager microcontroller/computer to coordainte all esp32s.

The 2803 is 12v (7.4v-16v), 0.4a (max 1a), 5.1ohm/2.8mH winding, 2.3ohm/0.86mH phase, 0.03 Nm (300g.cm).
AS5600 is 12-bit (0.087deg), i2c (and pwm) 3.3v.

M2.5 mounting screw holes at 13.4mm distance, radius 16mm.

---

* [Elegoo Saturn 4 Ultra 16k](https://www.amazon.com/ELEGOO-Saturn-3D-Printer-Printing/dp/B0DT8PV51T)
* [Elegoo Mercury Plus V3.0 Wash and Cure Station](https://www.amazon.com/ELEGOO-Mercury-Capacity-Compatible-Printers/dp/B0DHRBCWKM/140-7915213-1472240)
* [Siraya Tech Fast ABS-like](https://www.amazon.com/ABS-Like-Curing-Non-Brittle-Printing-Resin/dp/B08Q4F4DWL)
* [Elegoo ABS-Like 3.0+](https://www.amazon.com/ELEGOO-Photopolymer-Heat-Resistance-Precision-Non-Brittle/dp/B0D7BQW81B)
* [Siraya Tech Blu](https://www.amazon.com/Siraya-Tech-Printer-Strength-Precision/dp/B0D14J4YT3)
* [Phrozen Aqua-Gray 8k](https://www.amazon.com/phrozen-Printing-Ultra-High-Miniatures-Optimized/dp/B09Q33CS62)

Workhorse is probably cheap elegoo abs-like. Siraya is maybe for higher detail? Mix in some blu for stronger parts.
Phrozen for high detail but is brittle.

---

* [Tamiya Gray Fine Surface Primer L](https://www.amazon.com/Tamiya-Surface-Primer-180ml-Spray/dp/B000BMXRUM)
* [Tamiya TAM85026 85026 Lacquer Spray Paint (white, gloss)](https://www.amazon.com/Tamiya-TAM85026-Spray-Lacquer-TS-26/dp/B0014BJ730)
* [Liquitex Professional Acrylic Ink](https://www.amazon.com/Liquitex-Professional-Acrylic-5-1-oz-Carbon/dp/B004RGINNE)
* [Vallejo - Airbrush Flow Improver for Acrylic Paints](https://www.amazon.com/Vallejo-Airbrush-Improver-200ml-Paint/dp/B00QD780G0)
* [Vallejo White](https://www.amazon.com/Vallejo-White-Model-Color-Paint/dp/B000PH9JW8)
* [GOLDEN Matte Archival Varnish](https://www.amazon.com/GOLDEN-0007781-X-Matte-Archival-Varnish/dp/B0CT3XFMLR)

primer -> white gloss -> black wash (ink) -> dry brush highlight (vallejo) (optional) -> archival varnish

wash mix: 1 part in 5-10 parts water + flow improver


---

* [devcon epoxy](https://www.amazon.com/Devcon-Epoxy-Ounce-Syringe-GLU-731-00/dp/B0058ED3XO)

Gluing pieces together.
