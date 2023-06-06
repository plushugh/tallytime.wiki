## STM32s

### Naming

> https://www.digikey.hk/en/maker/blogs/2020/understanding-stm32-naming-conventions
 

### Properties

### STM32 F0

- Core:
    - [[ARM Cortex-M0](https://www.wikiwand.com/en/ARM_Cortex-M0)](https://www.wikiwand.com/en/ARM_Cortex-M0) core at a maximum clock rate of 48 [[MHz](https://www.wikiwand.com/en/MHz)](https://www.wikiwand.com/en/MHz).
    - Cortex-M0 options include the SysTick Timer.
- Memory:
    - [[Static RAM](https://www.wikiwand.com/en/Static_RAM)](https://www.wikiwand.com/en/Static_RAM) consists of 4 / 6 / 8 / 16 / 32 KB general purpose with hardware parity checking.
    - Flash consists of 16 / 32 / 64 / 128 / 256 [KB](https://www.wikiwand.com/en/Kilobyte) general purpose.
    - Each chip has a factory-programmed 96-bit unique device identifier number. (except STM32F030x4/6/8/C and STM32F070x6/B,)
- Peripherals:
    - Each F0-series includes various peripherals that vary from line to line.
- [Oscillators](https://www.wikiwand.com/en/Electronic_oscillator) consists of internal (8 MHz, 40 kHz), optional external (1 to 32 MHz, 32.768 to 1000 kHz).
- [IC packages](https://www.wikiwand.com/en/Integrated_circuit_packaging): TSSOP20, UFQFPN32, [LQFP](https://www.wikiwand.com/en/LQFP)/UFQFN48, LQFP64, LQFP/UFBGA100.
- Operating [voltage](https://www.wikiwand.com/en/IC_power_supply_pin) range is 2.0 to 3.6 [volt](https://www.wikiwand.com/en/Volt) with the possibility to go down to 1.65 V.

### STM32 F1

- Core:
    - [ARM Cortex-M3](https://www.wikiwand.com/en/ARM_Cortex-M3) core at a maximum clock rate of 24 / 36 / 48 / 72 [MHz](https://www.wikiwand.com/en/MHz).
- Memory:
    - [Static RAM](https://www.wikiwand.com/en/Static_RAM) consists of 4 / 6 / 8 / 10 / 16 / 20 / 24 / 32 / 48 / 64 / 80 / 96 KB.
    - Flash consists of 16 / 32 / 64 / 128 / 256 / 384 / 512 / 768 / 1024 [KB](https://www.wikiwand.com/en/Kilobyte).
- Peripherals:
    - Each F1-series includes various peripherals that vary from line to line.
- [IC packages](https://www.wikiwand.com/en/Integrated_circuit_packaging): VFQFPN36, VFQFPN48, [LQFP](https://www.wikiwand.com/en/LQFP)48, [WLCSP](https://www.wikiwand.com/en/WLCSP)64, [TFBGA](https://www.wikiwand.com/en/TFBGA)64, LQFP64, LQFP100, [LFBGA](https://www.wikiwand.com/en/LFBGA)100, LQFP144, LFBGA144.

### STM32 F2

- Core:
    - [ARM Cortex-M3](https://www.wikiwand.com/en/ARM_Cortex-M3) core at a maximum clock rate of 120 [MHz](https://www.wikiwand.com/en/MHz).
- Memory:
    - [Static RAM](https://www.wikiwand.com/en/Static_RAM) consists of 64 / 96 / 128 KB general purpose, 4 KB battery-backed, 80 bytes battery-backed with tamper-detection erase.
    - Flash consists of 128 / 256 / 512 / 768 / 1024 [KB](https://www.wikiwand.com/en/Kilobyte) general purpose, 30 KB system boot, 512 bytes one-time programmable (OTP), 16 option bytes.
    - Each chip has a factory-programmed 96-bit unique device identifier number.
- Peripherals:
    - Common peripherals included in all IC packages are USB 2.0 OTG HS, two CAN 2.0B, one SPI + two SPI or I²S, three I²C, four USART, two UART, SDIO/MMC, twelve 16-bit timers, two 32-bit timers, two watchdog timers, temperature sensor, 16 or 24 channels into three ADCs, two DACs, 51 to 140 GPIOs, sixteen DMA, real-time clock (RTC), cyclic redundancy check (CRC) engine, random number generator (RNG) engine. Larger IC packages add 8/16-bit external memory bus capabilities.
    - The STM32F2x7 models add [Ethernet](https://www.wikiwand.com/en/Ethernet) [MAC](https://www.wikiwand.com/en/Media_Independent_Interface), [camera interface](https://www.wikiwand.com/en/Camera_interface), [USB 2.0 OTG](https://www.wikiwand.com/en/USB_On-The-Go) FS.
    - The STM32F21x models add a [cryptographic processor](https://www.wikiwand.com/en/Cryptographic_accelerator) for [DES](https://www.wikiwand.com/en/Data_Encryption_Standard) / [TDES](https://www.wikiwand.com/en/Triple_DES) / [AES](https://www.wikiwand.com/en/Advanced_Encryption_Standard), and a hash processor for [SHA-1](https://www.wikiwand.com/en/SHA-1) and [MD5](https://www.wikiwand.com/en/MD5).
- [Oscillators](https://www.wikiwand.com/en/Electronic_oscillator) consists of internal (16 MHz, 32 kHz), optional external (4 to 26 MHz, 32.768 to 1000 kHz).
- [[IC packages](https://www.wikiwand.com/en/Integrated_circuit_packaging)](https://www.wikiwand.com/en/Integrated_circuit_packaging): [WLCSP](https://www.wikiwand.com/en/WLCSP)64, [[LQFP](https://www.wikiwand.com/en/LQFP)](https://www.wikiwand.com/en/LQFP)64, LQFP100, LQFP144, LQFP176, [UFBGA](https://www.wikiwand.com/en/UFBGA)176.
- Operating [voltage](https://www.wikiwand.com/en/IC_power_supply_pin) range is 1.8 to 3.6 [volt](https://www.wikiwand.com/en/Volt).

### STM32 F3

- Core:
    - [ARM Cortex-M4F](https://www.wikiwand.com/en/ARM_Cortex-M4F) core at a maximum clock rate of 72 [MHz](https://www.wikiwand.com/en/MHz).
- Memory:
    - [Static RAM](https://www.wikiwand.com/en/Static_RAM) consists of 16 / 24 / 32 / 40 KB general purpose with hardware parity check, 0 / 8 KB core coupled memory (CCM) with hardware parity check, 64 / 128 bytes battery-backed with tamper-detection erase.
    - Flash consists of 64 / 128 / 256 [KB](https://www.wikiwand.com/en/Kilobyte) general purpose, 8 [KB](https://www.wikiwand.com/en/Kilobyte) system boot, and option bytes.
    - Each chip has a factory-programmed 96-bit unique device identifier number.
- Peripherals:
    - Each F3-series includes various peripherals that vary from line to line.
- [Oscillators](https://www.wikiwand.com/en/Electronic_oscillator) consists of internal (8 MHz, 40 kHz), optional external (1 to 32 MHz, 32.768 to 1000 kHz).
- [IC packages](https://www.wikiwand.com/en/Integrated_circuit_packaging): [LQFP](https://www.wikiwand.com/en/LQFP)48, LQFP64, LQFP100, [UFBGA](https://www.wikiwand.com/en/UFBGA)100.
- Operating [voltage](https://www.wikiwand.com/en/IC_power_supply_pin) range is 2.0 to 3.6 [volt](https://www.wikiwand.com/en/Volt).

### STM32 F4

- Core:
    - [ARM Cortex-M4F](https://www.wikiwand.com/en/ARM_Cortex-M4F) core at a maximum clock rate of 84 / 100 / 168 / 180 [MHz](https://www.wikiwand.com/en/MHz).
- Memory:
    - [Static RAM](https://www.wikiwand.com/en/Static_RAM) consists of up to 192 KB general-purpose, 64 KB core-coupled memory (CCM), 4 KB battery-backed, 80 bytes battery-backed with tamper-detection erase.
    - Flash consists of 512 / 1024 / 2048 [KB](https://www.wikiwand.com/en/Kilobyte) general-purpose, 30 KB system boot, 512 bytes one-time programmable (OTP), 16 option bytes.
    - Each chip has a factory-programmed 96-bit unique device identifier number.
- Peripherals:
    - Common peripherals included in all IC packages are [USB](https://www.wikiwand.com/en/USB) 2.0 [OTG](https://www.wikiwand.com/en/USB_On-The-Go) HS and FS, two [CAN](https://www.wikiwand.com/en/Controller_area_network) 2.0B, one [SPI](https://www.wikiwand.com/en/Serial_Peripheral_Interface_Bus) + two SPI or full-duplex [I²S](https://www.wikiwand.com/en/I%C2%B2S), three [I²C](https://www.wikiwand.com/en/I%C2%B2C), four [USART](https://www.wikiwand.com/en/USART), two [UART](https://www.wikiwand.com/en/UART), [SDIO](https://www.wikiwand.com/en/Secure_Digital#SDIO) for [SD](https://www.wikiwand.com/en/Secure_Digital)/[MMC](https://www.wikiwand.com/en/MultiMediaCard) cards, twelve 16-bit [timers](https://www.wikiwand.com/en/Timers#Computer_timers), two 32-bit timers, two [watchdog](https://www.wikiwand.com/en/Watchdog_timer) timers, [temperature](https://www.wikiwand.com/en/Temperature) sensor, 16 or 24 channels into three [ADCs](https://www.wikiwand.com/en/Analog-to-digital_converter), two [DACs](https://www.wikiwand.com/en/Digital-to-analog_converter), 51 to 140 [GPIOs](https://www.wikiwand.com/en/General-purpose_input/output), sixteen [DMA](https://www.wikiwand.com/en/Direct_memory_access), improved real-time clock ([RTC](https://www.wikiwand.com/en/Real-time_clock)), [cyclic redundancy check](https://www.wikiwand.com/en/Cyclic_redundancy_check) (CRC) engine, [random number generator](https://www.wikiwand.com/en/Random_number_generation) (RNG) engine. Larger IC packages add 8/16-bit external [memory bus](https://www.wikiwand.com/en/Memory_bus) capabilities.
    - The STM32F4x7 models add [Ethernet](https://www.wikiwand.com/en/Ethernet) [MAC](https://www.wikiwand.com/en/Media_Independent_Interface) and [camera interface](https://www.wikiwand.com/en/Camera_interface).
    - The STM32F41x/43x models add a [cryptographic processor](https://www.wikiwand.com/en/Cryptographic_accelerator) for [DES](https://www.wikiwand.com/en/Data_Encryption_Standard) / [TDES](https://www.wikiwand.com/en/Triple_DES) / [AES](https://www.wikiwand.com/en/Advanced_Encryption_Standard), and a hash processor for [SHA-1](https://www.wikiwand.com/en/SHA-1) and [MD5](https://www.wikiwand.com/en/MD5).
    - The STM32F4x9 models add a [LCD-TFT](https://www.wikiwand.com/en/TFT_LCD) controller.
- [Oscillators](https://www.wikiwand.com/en/Electronic_oscillator) consists of internal (16 MHz, 32 kHz), optional external (4 to 26 MHz, 32.768 to 1000 kHz).
- [IC packages](https://www.wikiwand.com/en/Integrated_circuit_packaging): [WLCSP](https://www.wikiwand.com/en/WLCSP)64, [LQFP](https://www.wikiwand.com/en/LQFP)64, LQFP100, LQFP144, LQFP176, [UFBGA](https://www.wikiwand.com/en/UFBGA)176. STM32F429/439 also offers LQFP208 and [UFBGA](https://www.wikiwand.com/en/UFBGA)216.
- Operating [voltage](https://www.wikiwand.com/en/IC_power_supply_pin) range is 1.8 to 3.6 [volt](https://www.wikiwand.com/en/Volt).

### **STM32 F7**

The STM32 F7-series is a group of STM32 microcontrollers based on the ARM Cortex-M7F core. Many of the F7 series are [pin-to-pin compatible](https://www.wikiwand.com/en/Pin-compatibility) with the STM32 F4-series.

Core:

- ARM Cortex-M7F core at a maximum clock rate of 216 [MHz](https://www.wikiwand.com/en/MHz).

### STM32 G0

- Core:
    - [ARM Cortex-M0+](https://www.wikiwand.com/en/ARM_Cortex-M0+) core at a maximum clock rate of 64 MHz.
    - Debug interface is [SWD](https://www.wikiwand.com/en/Serial_Wire_Debug) with breakpoints and watchpoints. [JTAG](https://www.wikiwand.com/en/JTAG) debugging isn't supported.
- Memory:
    - [Static RAM](https://www.wikiwand.com/en/Static_RAM) sizes of 8 to 128 [KB](https://www.wikiwand.com/en/Kilobyte) general purpose with hardware parity checking and up to 144 [KB](https://www.wikiwand.com/en/Kilobyte) without hardware parity checking, 5x 32-bit battery-backed registers with tamper-detection erase.
    - Flash sizes of 16 to 512 KB.

### STM32 G4

- Core:
    - [ARM Cortex-M4F](https://www.wikiwand.com/en/ARM_Cortex-M4F) core at a maximum clock rate of 170 MHz with FPU and DSP instructions
- Mathematical accelerators:
    - CORDIC (trigonometric and hyperbolic functions)
    - FMAC (filtering functions)
- Memory:
    - Flash memory with error-correcting code (ECC) and sizes of 128 to 512 KB.
    - [Static RAM](https://www.wikiwand.com/en/Static_RAM) sizes of 32 to 128 KB with hardware parity checking and CCM-SRAM routine booster, 32x 32-bit battery-backed registers with tamper-detection erase.
- Rich advanced analog peripherals (comparator, op-amps, DAC)
- ADC with hardware oversampling (16-bit resolution) up to 4 Msps
- High-resolution timer version 2
- USB Type-C interface with Power Delivery including physical layer (PHY)
- Securable memory area
- AES hardware encryption

### STM32 H7

The STM32 H7-series is a group of high performance STM32 microcontrollers based on the ARM Cortex-M7F core with double-precision floating point unit and optional second Cortex-M4F core with single-precision floating point. Cortex-M7F core can reach working frequency up to 480 MHz, while Cortex-M4F - up to 240 MHz. Each of these cores can work independently or as master/slave core.

The STM32H7 Series is the first series of STM32 microcontrollers in 40 nm process technology and the first series of ARM Cortex-M7-based microcontrollers which is able to run up to 480 MHz, allowing a performance boost versus previous series of Cortex-M microcontrollers, reaching new performance records of 1027 DMIPS and 2400 CoreMark.

### STM32 L0

- Core:
    - [ARM Cortex-M0+](https://www.wikiwand.com/en/ARM_Cortex-M0+) core at a maximum clock rate of 32 [MHz](https://www.wikiwand.com/en/MHz).
    - Debug interface is [SWD](https://www.wikiwand.com/en/Serial_Wire_Debug) with breakpoints and watchpoints. JTAG debugging isn't supported.
- Memory:
    - [Static RAM](https://www.wikiwand.com/en/Static_RAM) sizes of 8 [KB](https://www.wikiwand.com/en/Kilobyte) general purpose with hardware parity checking, 20 bytes battery-backed with tamper-detection erase.
    - Flash sizes of 32 or 64 KB general purpose (with ECC).
    - [EEPROM](https://www.wikiwand.com/en/EEPROM) sizes of 2 KB (with ECC).
    - [ROM](https://www.wikiwand.com/en/Read-only_memory) which contains a boot loader with optional reprogramming of the flash from USART1, USART2, SPI1, SPI2.
    - Each chip has a factory-programmed 96-bit unique device identifier number.
- Peripherals:
    - two [USART](https://www.wikiwand.com/en/USART), one low-power UART, two [I²C](https://www.wikiwand.com/en/I%C2%B2C), two [SPI](https://www.wikiwand.com/en/Serial_Peripheral_Interface_Bus) or one [I²S](https://www.wikiwand.com/en/I%C2%B2S), one full-speed [USB](https://www.wikiwand.com/en/USB) (only L0x2 and L0x3 chips).
    - one 12-bit [ADC](https://www.wikiwand.com/en/Analog-to-digital_converter) with multiplexer, one 12-bit [DAC](https://www.wikiwand.com/en/Digital-to-analog_converter), two analog [comparators](https://www.wikiwand.com/en/Comparator), temperature sensor.
    - timers, low-power timers, [watchdog](https://www.wikiwand.com/en/Watchdog_timer) timers, 5 V-tolerant [GPIOs](https://www.wikiwand.com/en/General_Purpose_Input/Output), real-time clock, [DMA](https://www.wikiwand.com/en/Direct_memory_access) controller, [CRC](https://www.wikiwand.com/en/Cyclic_redundancy_check) engine.
    - capacitive touch sense and 32-bit random number generator (only L0x2 and L0x3 chips), [LCD](https://www.wikiwand.com/en/LCD) controller (only L0x3 chips), 128-bit [AES](https://www.wikiwand.com/en/Advanced_Encryption_Standard) engine (only L06x chips).
- [Oscillators](https://www.wikiwand.com/en/Electronic_oscillator) consists of optional external 1 to 24 MHz crystal or oscillator, optional external 32.768 kHz crystal or ceramic resonator, multiple internal oscillators, and one PLL.
- IC [packages](https://www.wikiwand.com/en/Integrated_circuit_packaging) are [LQFP](https://www.wikiwand.com/en/LQFP)48, LQFP64, [TFBGA](https://www.wikiwand.com/en/Ball_grid_array)64.
- Operating [voltage](https://www.wikiwand.com/en/IC_power_supply_pin) range is 1.8 to 3.6 [volt](https://www.wikiwand.com/en/Volt), including a programmable [brownout](https://www.wikiwand.com/en/Brownout_(electricity)) detector.

### STM32 L1

- Core:
    - [[ARM Cortex-M3](https://www.wikiwand.com/en/ARM_Cortex-M3)](https://www.wikiwand.com/en/ARM_Cortex-M3) core at a maximum clock rate of 32 [[MHz](https://www.wikiwand.com/en/MHz)](https://www.wikiwand.com/en/MHz).
- Memory:
    - [[Static RAM](https://www.wikiwand.com/en/Static_RAM)](https://www.wikiwand.com/en/Static_RAM) consists of 10 / 16 / 32 / 48 / 80 KB general purpose, 80 bytes with tamper-detection erase.
    - Flash consists of 32 / 64 / 128 / 256 / 384 / 512 [KB](https://www.wikiwand.com/en/Kilobyte) general purpose with [ECC](https://www.wikiwand.com/en/ECC_memory), 4 / 8 KB system boot, 32 option bytes, [EEPROM](https://www.wikiwand.com/en/EEPROM) consists of 4 / 8 / 12 / 16 KB data storage with ECC.
    - Each chip has a factory-programmed 96-bit unique device identifier number.
- Peripherals:
    - Common peripherals included in all [IC packages](https://www.wikiwand.com/en/Integrated_circuit_packaging) are USB 2.0 FS, two SPI, two I²C, three USART, eight 16-bit timers, two watchdog timers, temperature sensor, 16 to 24 channels into one ADC, two DACs, 37 to 83 GPIOs, seven DMA, real-time clock (RTC), cyclic redundancy check (CRC) engine. The STM32FL152 line adds a LCD controller.
- Oscillators consists of internal (16 MHz, 38 kHz, variable 64 kHz to 4 MHz), optional external (1 to 26 MHz, 32.768 to 1000 kHz).
- [IC packages](https://www.wikiwand.com/en/Integrated_circuit_packaging): UFQFPN48, [[LQFP](https://www.wikiwand.com/en/LQFP)](https://www.wikiwand.com/en/LQFP)48, LQFP64, [[TFBGA](https://www.wikiwand.com/en/TFBGA)](https://www.wikiwand.com/en/TFBGA)64, LQFP100, [UFBGA](https://www.wikiwand.com/en/UFBGA)100.
- Operating voltage range is 1.65 to 3.6 volt.

### STM32 L4

- ARM 32-bit Cortex-M4 core
- 80 MHz max CPU frequency
- VDD from 1.65 V to 3.6 V
- 256 KB Flash, 64 KB SRAM
- General purpose timers (4), SPI/I2S (2), I2C (2), USART (2), 12-bit ADC with 10 channels (1), GPIO (20) with external interrupt capability, RTC
- Random number generator (TRNG for HW entropy).

### STM32 L4+

Main features:

- ARM 32-bit Cortex-M4 core
- 120 MHz max CPU frequency
- VDD from 1.71 V to 3.6 V
- Ultra low power consumption: down to 41 μA/MHz, 20 nA power consumption in power-down mode.
- Up to 2048 KB Flash, up to 640 KB SRAM
- Advanced peripherals, including TFT-LCD controller, Chrom-ART Accelerator, Camera interface etc.

### STM32 L5

The STM32 L5-series is an evolution of STM32L-series of ultra-low power microcontrollers:

- [[ARM Cortex-M3](https://www.wikiwand.com/en/ARM_Cortex-M3)3](https://www.wikiwand.com/en/ARM_Cortex-M33) 32-bit core
- 110 [MHz](https://www.wikiwand.com/en/MHz) max CPU frequency

### STM32 U5

The STM32 U5-series is an evolution of STM32L-series of ultra-low power microcontrollers:

- [ARM Cortex-M33](https://www.wikiwand.com/en/ARM_Cortex-M33) 32-bit core
- 160 [MHz](https://www.wikiwand.com/en/MHz) max CPU frequency

> https://www.wikiwand.com/en/STM32
