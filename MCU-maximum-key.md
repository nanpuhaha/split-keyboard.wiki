### Pro Micro

https://www.reddit.com/r/MechanicalKeyboards/comments/8vy58g/pro_micro_maximum_key_supported/

Pro Micro has 18 pins available for I/O, so 9x9.

https://www.reddit.com/r/MechanicalKeyboards/comments/3rk5cn/atmega32u4_max_number_of_keys_i_can_run/


---

### nice!nano

3 extra GPIO pins offering a total of 21 GPIO pins

https://nicekeyboards.com/nice-nano/#find-a-store
https://nicekeyboards.com/docs/nice-nano/

[How is the nice!nano powered/how do the split boards power each other?](https://nicekeyboards.com/docs/nice-nano/faq/#how-is-the-nicenano-poweredhow-do-the-split-boards-power-each-other)
They don't charge or power each other. Each side has an individual Li-Po battery connected to it via 2 extra pins at the top of the board (called B+ and B-).

The nice!nano has 23 pins available, which should give you a maximum of 132 keys (12 × 11)
https://www.reddit.com/r/olkb/comments/xqzzxm/nice_nano_pin_limitations/

---

### nRFMicro

Q. How many free GPIO pins does nRFMicro have?
A. 18 side pins, 2 XTAL/data pins at the top, 8 through-hole pads at the bottom, so 28 free GPIO pins total.

https://github.com/joric/nrfmicro/wiki

---

### SeeedStudio XIAO

XIAO RP2040 has 11 freely usable GPIO Pins

- 6 x 5 = 30
- 7 x 4 = 28

https://www.seeedstudio.com/XIAO-RP2040-v1-0-p-5026.html
https://www.seeedstudio.com/Seeed-XIAO-BLE-nRF52840-p-5201.html

Multiple Development Interfaces: 2x buttons, 11x digital / 4x analog pins, 1x I2C interface, 1x UART port, 1x SPI port, and 1x SWD Bonding pad interface


---

diodless

https://www.reddit.com/r/MechanicalKeyboards/comments/ts87m8/max_keys_elite_c_can_handle_without_diodes_plus/

how many keys without diode

https://www.reddit.com/r/ErgoMechKeyboards/comments/pg4klw/i_saw_a_post_that_mentioned_a_34key_keyboard_that/

if you have enough gpio pins to directly connect each switch then you don't need a matrix. there are micro controllers with 40+ pins, so especially on spilt keyboards with dual controllers a matrix isn't always needed.




