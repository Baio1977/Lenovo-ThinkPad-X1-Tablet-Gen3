[![Update Artifacts and Release](https://github.com/Baio1977/Lenovo-ThinkPad-X1-Tablet-Gen3/actions/workflows/Main.yml/badge.svg)](https://github.com/Baio1977/Lenovo-ThinkPad-X1-Tablet-Gen3/actions/workflows/Main.yml)

<br>

<a href="https://github.com/Baio1977">
  <img src="https://img.shields.io/badge/Repositories-Baio1977-informational?style=for-the-badge&logo=apple&logoColor=white&color=2ea44f" alt="Repositories" />
</a>
<a href="https://t.me/Baio1977">
  <img src="https://img.shields.io/badge/Telegram-Baio1977-informational?style=for-the-badge&logo=telegram&logoColor=white&color=26A5E4" alt="Telegram" />
</a>
<a href="https://paypal.me/Baio1977">
  <img src="https://img.shields.io/badge/PayPal-Supportami-informational?style=for-the-badge&logo=paypal&logoColor=white&color=00457C" alt="PayPal" />
</a>

# Lenovo ThinkPad X1 Tablet 3°Gen Type 20KK Hackintosh MacOS Tahoe (NOT Used, PC boots but loses USB TouchPad and I2C TouchScreen functionality. NOT working, plus audio on Tahoe needs further patching.) Sequoia\Sonoma\Ventura\Monterey

![Lenovo](./Screenshot/1.jpg)
![Lenovo](./Screenshot/2.jpg)

# NOTE: 
- If you want to try Hackintosh on this Tablet MOST likely the NVME SSD you have installed is NOT compatible with MacOS, YOU MUST REPLACE IT.

## Specification:

- CPU: 1.6GHz Intel Core i5-8250U (Kaby Lake-R)
- Memory: 2x4GB 1,867MHz LPDDR3
- Harddrive: 256GB PCIe-NVMe M.2 SSD
- Display: 13-inch IPS-Touch Screen (3000×2000) 
- GPU: Intel UHD 620
- Camera: Front: 2MP, rear: 8MP
- WLAN: Intel dual-band 8265 Wireless 802.11ac (2 x 2) & Bluetooth 4.1
- Battery: Integrate Li-Polymer 42Wh internal battery
- Audio: Realtek HDA ALC295
- 2 x USB-C/Thunderbolt 3 Alpine Ridge (power delivery, DisplayPort, data transfer)
- NanoSIM card/microSD combo slot
- Headphone / mic combo 

## BIOS Settings:V 1.51

The bios must be properly configured prior to installing macOS.
In Security menu, set the following settings:

-  `Security > Security Chip`: must be **Disabled**
-  `Memory Protection > Execution Prevention`: must be **Enabled**
-  `Virtualization > Intel Virtualization Technology`: must be **Enabled**
-  `Virtualization > Intel VT-d Feature`: must be **Enabled**
-  `Anti-Theft > Computrace -> Current Setting`: must be **Disabled**
-  `Secure Boot > Secure Boot`: must be **Disabled**
-  `Intel SGX -> Intel SGX Control`: must be **Disabled**
-  `Device Guard`: must be **Disabled**

In Thunderbolt menu, set the following options:

-  `Thunderbolt BIOS Assist Mode`: **UEFI Only**
-  `Wake by Thunderbolt(TM) 3`: **No**
-  `Security Level`: **No**
-  `Support in Pre Boot Environment > Thunderbolt(TM) device`: **No**

In Display menu, set the following options:
         
-  `Boot Display Device` : **LCD**
-  `Shared Display Priority` **HDMI**
-  `Total Garphics Memory` : **256MB**
-  `Boot Time Extension` : **Disabled**	   
   
## Working:

 - Keyboard (USB)
 - Touchscreen with gestures and Pen (Fix 10\9\2023) Thank [Lorys89](https://github.com/Lorys89)
 - Battery indicator
 - Audio (Internal)
 - GPU acceleration
 - Camera
 - Intel Wireless / Bluetooth
 - Native CPU power management
 - MicroSD card reader
 - HDMI video and audio 
 - Thunderbolt JHL6540 Alpine Ridge Work whit HotPlug 
 - Sleep\Wake Fix 30\8\2023 Thank [Vorshim92](https://github.com/Vorshim92)
 - Trackpad (USB) 9\9\2023 Thank [Lorys89](https://github.com/Lorys89)
  
## Not Work:

 - Internal Microphone

## USB Map:

![Lenovo](./Screenshot/3.png)

## Video Output:

![Lenovo](./Screenshot/4.png)
![Lenovo](./Screenshot/11.png)

## SSDT Full Hack

![Lenovo](./Screenshot/5.png)
![Lenovo](./Screenshot/6.png)

## HWMonitor

![Lenovo](./Screenshot/12.png)
![Lenovo](./Screenshot/13.png)

## Patch IGPU:

```
                <key>PciRoot(0x0)/Pci(0x2,0x0)</key>
                <dict>
                    <key>AAPL,GfxYTile</key>
                    <data>AQAAAA==</data>
                    <key>AAPL,ig-platform-id</key>
                    <data>BQDAhw==</data>
                    <key>AAPL,slot-name</key>
                    <string>Internal</string>
                    <key>device-id</key>
                    <data>wIcAAA==</data>
                    <key>device_type</key>
                    <string>VGA compatible controller</string>
                    <key>disable-agdc</key>
                    <data>AQAAAA==</data>
                    <key>force-online</key>
                    <data>AQAAAA==</data>
                    <key>framebuffer-patch-enable</key>
                    <data>AQAAAA==</data>
                    <key>framebuffer-stolenmem</key>
                    <data>AACgAQ==</data>
                    <key>framebuffer-unifiedmem</key>
                    <data>AAAAwA==</data>
                    <key>model</key>
                    <string>Intel Graphics UHD 620</string>
                </dict>
```

## REYogaSMC Partial functions "keyboard USB"

![Lenovo](./Screenshot/7.png)

![Lenovo](./Screenshot/8.png)

![Lenovo](./Screenshot/9.png) 

## Credits

- [Apple](https://apple.com) for macOS.
- [Acidanthera](https://github.com/acidanthera) for OpenCore and all the lovely hackintosh work.
- [Dortania](https://dortania.github.io/OpenCore-Install-Guide/config-laptop.plist/icelake.html) For great and detailed guides.
- [Hackintoshlifeit](https://github.com/Hackintoshlifeit) Support group for installation and post installation.
