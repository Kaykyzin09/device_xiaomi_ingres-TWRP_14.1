# TWRP device tree for Redmi K50 Gaming / Poco F4 GT

The POCO F4 GT (codenamed _"ingres"_) is a high-end gaming smartphone from POCO.

It was globally released in late April 2022.

## Device specifications

Basic   | Spec Sheet
-------:|:-------------------------
Platform | Snapdragon® 8 Gen 1 (SM8450)
RAM & Storage | 8GB/128GB, 12GB/256GB (LPDDR5 RAM, UFS 3.1 storage)
Shipped Android Version | 12
Battery | Non-removable, 4700 mAh
Display | 6.67" flat AMOLED DotDisplay, 120Hz, 2400x1080 (~395 ppi)
Rear camera | 64MP IMX686 wide angle, 8MP ultra wide-angle, 2MP macro
Front camera | 20MP IMX596 in-display

## Device picture

![POCO F4 GT](https://i01.appmifile.com/webfile/globalimg/products/pc/poco-f4-gt/specs01.png "POCO F4 GT in all colours")

## Features

Works:

- [X] ADB
- [X] Decryption
- [X] Display
- [X] Fasbootd
- [X] Flashing
- [X] MTP
- [X] Sideload
- [X] USB OTG
- [X] Vibrator

## To use it:

```
fastboot flash vendor_boot out/target/product/ingres/vendor_boot.img
```

Recovery resources are packaged in `vendor_boot` for this A/B device; back up the
matching stock `vendor_boot` image before flashing. Fastboot flashes the active
slot when `vendor_boot` is used without an explicit slot suffix.
