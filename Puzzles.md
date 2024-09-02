Here is a detailed guide on how to implement each of the puzzles the project comes with into your game!

## -Power Poles-
Power pillars are one of the most common puzzles in Poppy Playtime. To add them to your level, instance the _"power_pole"_ scene.

https://github.com/user-attachments/assets/77af0d38-cb92-4d4e-8723-feacb9e18fb4

These poles will emit signals when they are powered/lose power. These signals are: pole_powered(), and pole_disabled()

https://github.com/user-attachments/assets/a9d66f78-5cfb-48cd-b8c4-080e9d4573d4

These pillars are designed to be used along-side a_**Power Source**_ and **_Power Receiver_**. To add a _**Power Source**_, instance the _"power_source"_ scene.

https://github.com/user-attachments/assets/2c16adbc-c20a-4af7-a171-021dc5f70d46

Power Source's have a setting called _**Can Power**_. When enabled, the Power Source supplies power to the **_Grabpack_** when grabbed. Finally we have the _**Power Receiver**_. To add one, instance the _"power_reciever"_ scene.

https://github.com/user-attachments/assets/a264f2dc-729e-45a4-a584-989ed7493262

The **_Power Receiver_** has a setting called _**Required Power Poles**_. Set this to the amount of _**Power Pole's**_ in your puzzle. Another setting you can enable is _**Play Complete Sound**_. If enabled, the puzzle complete sound will play when the **_Power Receiver_** is powered.

https://github.com/user-attachments/assets/89c14a72-1489-4a00-8fba-8aa5564086f3

When the _**Power Receiver**_ is powered while the required amount of _**Puzzle Pole's**_ are also powered, the **_Power Receiver_** emits a signal. This signal is: power_recieved()

https://github.com/user-attachments/assets/960fb7a0-b0ae-4c7e-83ee-55c1ca1538e8

## Green Hand Puzzles
