# DIY Guide
A guide on building this yourself!

> [!NOTE]
> I highly recommend ordering your PCBs with [PCBWay](https://pcbway.com/g/rDWuzI), the sponsor of my PCB prototypes in this project!
> Every user who joins PCBWay gets a $5 coupon on their first order! 

# Materials needed
* Arduino Nano ATMega328P
* PCB
* 2x 15 pin row headers
* RC522 module
* 1x 8 pin row headers
* Padding tape
* Soldering iron and any solder of your choice

<img width="800" src="https://github.com/user-attachments/assets/9b3f280f-34c1-4a9b-9dc7-9c4f3c89dd33"/>

Optional:
* Flux(to make the solder stick easier)
* Isopropyl alcohol(for cleaning)
* Pliers that can cut the row headers(this just makes the pins not stick out too much!)

<img width="500" src="https://github.com/user-attachments/assets/46b0776c-0f33-4e69-8109-efbd3706bd8b"/>

# Instructions

> [!CAUTION]
> I strongly recommend that you flash your Arduino's earlier rather than later, in case you have a defective Arduino board!

1. Trim the row headers to a shorter length so that they have just enough space to solder onto between the modules and the main board. Also, push the pins just a bit so that they're equal length on both sides!

> [!TIP]
> You can snap the headers into smaller pieces if it makes cutting them easier!

<img height="150" src="https://github.com/user-attachments/assets/edf5e757-8260-4674-8d10-1c4577a221ff"/>

You should end up with something like this: 

<img width="400" src="https://github.com/user-attachments/assets/a639eda6-d880-4bca-a5b2-c8a83ddfeef0"/>

2. Solder the pin headers onto both the RC522 and arduino modules.

> [!TIP]
> I'd recommend soldering a single pin first and adjusting them to ensure that the headers are perfectly levelled! Following that, solder the opposite side's first leg to perfectly balance the row headers.

<img height="150" src="https://github.com/user-attachments/assets/4679cdfb-1f5f-49ba-8e8c-467fa264c938"/>

<img height="150" src="https://github.com/user-attachments/assets/2bd8204f-afa9-40f1-90a1-19695fe259d0"/>

3. **Optional:** cut some of the padded tape so that the RC522 module doesnt droop down when soldering it onto the main board.

<img height="150" src="https://github.com/user-attachments/assets/b3da89fa-804b-4904-93d8-f0bb7c8f5200"/>

4. Solder both the Arduino and RC522 modules to the main board. 

> [!TIP]
> Again, i'd like to recommend soldering a single pin first to adjust the board so that it is neat!
> If the solder isn't sticking to the pins, try using some flux! Remember to use some isopropyl alcohol to clean off additional flux.

<img height="150" src="https://github.com/user-attachments/assets/e41413b9-86b7-4b6c-a35d-34cad7ea7d39"/>

5. Now the board is done with soldering!

<img width="500" src="https://github.com/user-attachments/assets/7bf14738-20cc-4051-a14e-02f28691eea9"/>

# Flashing the arduino
You can go to your [Arduino software](https://www.arduino.cc) to flash your Arduino with the RC522 software!

The [RC522 examples](https://github.com/miguelbalboa/rfid) can be used, or create your own!

<img width="400" alt="Screenshot 2025-01-16 at 12 43 02 PM" src="https://github.com/user-attachments/assets/749200b8-ff14-4e4a-9443-5d26377a345d" />

<img width="400" alt="Screenshot 2025-01-16 at 12 42 08 PM" src="https://github.com/user-attachments/assets/a91e7e66-4a47-4f2f-923c-a3388b91ab26" />
