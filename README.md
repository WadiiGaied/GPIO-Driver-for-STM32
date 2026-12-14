<div align="center">

# 🔌 STM32F407 GPIO Driver

**A bare-metal, register-level GPIO driver for the STM32F4 Discovery board, written in C.**

![MCU](https://img.shields.io/badge/MCU-STM32F407VGT6-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![Core](https://img.shields.io/badge/Core-Cortex--M4F-blue?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)
![Board](https://img.shields.io/badge/Board-STM32F4%20Discovery-orange?style=for-the-badge)

</div>

---

## 📑 Table of Contents

- [About](#-about)
- [Features](#-features)
- [Hardware](#-hardware)
- [How It Works](#-how-it-works)
- [API Reference](#-api-reference)
- [Examples](#-examples)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Limitations & Roadmap](#-limitations--roadmap)
- [Author](#-author)

---

## 🎯 About

This project is a **GPIO driver for the STM32F407VGT6** microcontroller, developed on the **STM32F4 Discovery** board. It does not use the ST HAL or the Standard Peripheral Library for GPIO: the peripheral registers are accessed **directly through their memory addresses**, which makes the code a good way to understand how the hardware works.

The demo application in `main.c` blinks the board LEDs using the driver.

---

## ✨ Features

- ✅ Enable the clock of a GPIO port (RCC `AHB1ENR`)
- ✅ Reset a GPIO port to its default state (RCC `AHB1RSTR`)
- ✅ Configure a pin as **input**, **output**, **alternate function** or **analog**
- ✅ Choose the output type: **push-pull** or **open-drain**
- ✅ Read a single pin or a whole port
- ✅ Write a single pin or a whole port
- ✅ Support for GPIO ports **A to G**

---

## 🔧 Hardware

| Item | Details |
|---|---|
| Board | **STM32F4 Discovery** |
| Microcontroller | **STM32F407VGT6** (ARM Cortex-M4F) |
| Programmer / debugger | On-board **ST-LINK/V2** |

### Useful pins on the board

| Function | Pin |
|---|---|
| User button (B1) | **PA0** |
| Green LED (LD4) | **PD12** |
| Orange LED (LD3) | **PD13** |
| Red LED (LD5) | **PD14** |
| Blue LED (LD6) | **PD15** |

---

## 🧠 How It Works

### Port base addresses

| Constant | Port | Base address |
|---|---|---|
| `GPIO_A` | GPIOA | `0x40020000` |
| `GPIO_B` | GPIOB | `0x40020400` |
| `GPIO_C` | GPIOC | `0x40020800` |
| `GPIO_D` | GPIOD | `0x40020C00` |
| `GPIO_E` | GPIOE | `0x40021000` |
| `GPIO_F` | GPIOF | `0x40021400` |
| `GPIO_G` | GPIOG | `0x40021800` |

### Registers

A port is accessed through an `unsigned int *` pointer, so the register offsets are expressed in **32-bit words** (byte offset ÷ 4).

| Constant | Register | Word offset | Byte offset | Used for |
|---|---|:---:|:---:|---|
| `MODER` | GPIOx_MODER | `0x00` | `0x00` | Pin mode |
| `OTYPER` | GPIOx_OTYPER | `0x01` | `0x04` | Output type |
| `OSPEEDR` | GPIOx_OSPEEDR | `0x02` | `0x08` | Output speed *(defined, not used yet)* |
| `IDR` | GPIOx_IDR | `0x04` | `0x10` | Read input data |
| `ODR` | GPIOx_ODR | `0x05` | `0x14` | Write output data |

The port clock and reset are controlled through the RCC registers:

| Register | Address | Role |
|---|---|---|
| `RCC_AHB1ENR` | `0x40023830` | Enable the clock of GPIO ports |
| `RCC_AHB1RSTR` | `0x40023810` | Reset GPIO ports |

### Two ways to name a pin

| Used by | Type | Constants |
|---|---|---|
| `GPIO_Init` | Pin **number** (0–15) | `Pin0` … `Pin15` |
| `GPIO_ReadInputDataBit`, `GPIO_WriteBit` | Pin **bit mask** | `GPIO_Pin_0` … `GPIO_Pin_15` |

---

## 📖 API Reference

### Constants

| Group | Values |
|---|---|
| Ports | `GPIO_A`, `GPIO_B`, `GPIO_C`, `GPIO_D`, `GPIO_E`, `GPIO_F`, `GPIO_G` |
| Mode | `INPUT`, `OUTPUT`, `AF`, `AN` |
| Output type | `PP` (push-pull), `OD` (open-drain) |
| Pin number | `Pin0` … `Pin15` |
| Pin mask | `GPIO_Pin_0` … `GPIO_Pin_15` |

### Functions

| Function | Description |
|---|---|
| `void GPIO_ClockEnable(unsigned int *gpio_x)` | Enables the clock of the selected port |
| `void GPIO_DeInit(unsigned int *gpio_x)` | Resets the selected port registers to their default values |
| `void GPIO_Init(unsigned int *gpio_x, char Mode, char typeOutput, short int pin)` | Configures the mode and output type of one pin |
| `unsigned char GPIO_ReadInputDataBit(unsigned int *gpio_x, unsigned short int GPIO_Pin)` | Returns the state (`0` or `1`) of one input pin |
| `unsigned short int GPIO_ReadInputData(unsigned int *gpio_x)` | Returns the 16-bit input value of the whole port |
| `void GPIO_WriteBit(unsigned int *gpio_x, unsigned short int GPIO_Pin, char BitVal)` | Sets (`BitVal != 0`) or clears (`BitVal == 0`) one output pin |
| `void GPIO_Write(unsigned int *gpio_x, unsigned short int PortVal)` | Writes a 16-bit value to the whole port |

---

## 💡 Examples

### Blink the green and orange LEDs (PD12 and PD13)

This is the demo in `main.c`:

```c
#include "gpio.h"

void Delay(volatile unsigned int nCount)
{
  for (; nCount != 0; nCount--);
}

int main(void)
{
  /* Enable the clock of port D and reset it */
  GPIO_ClockEnable(GPIO_D);
  GPIO_DeInit(GPIO_D);

  /* PD12..PD15 (LEDs) as push-pull outputs */
  GPIO_Init(GPIO_D, OUTPUT, PP, Pin12);
  GPIO_Init(GPIO_D, OUTPUT, PP, Pin13);
  GPIO_Init(GPIO_D, OUTPUT, PP, Pin14);
  GPIO_Init(GPIO_D, OUTPUT, PP, Pin15);

  while (1)
  {
    GPIO_WriteBit(GPIO_D, GPIO_Pin_12, 1);
    GPIO_WriteBit(GPIO_D, GPIO_Pin_13, 1);
    Delay(0x3FFFFF);

    GPIO_WriteBit(GPIO_D, GPIO_Pin_12, 0);
    GPIO_WriteBit(GPIO_D, GPIO_Pin_13, 0);
    Delay(0x3FFFFF);
  }
}
```

### Light an LED while the user button is pressed

```c
GPIO_ClockEnable(GPIO_A);
GPIO_ClockEnable(GPIO_D);

GPIO_Init(GPIO_A, INPUT,  PP, 0);    /* PA0  : user button B1 */
GPIO_Init(GPIO_D, OUTPUT, PP, 12);   /* PD12 : green LED      */

while (1)
{
  GPIO_WriteBit(GPIO_D, GPIO_Pin_12, GPIO_ReadInputDataBit(GPIO_A, GPIO_Pin_0));
}
```

> The button B1 is wired to PA0 and reads `1` when pressed.

---

## 📁 Project Structure

```
GPIO Driver/
├── gpio.h                  # Driver API, port addresses, constants
├── gpio.c                  # Driver implementation
├── main.c                  # Demo application (LED blink)
├── stm32f4xx_conf.h        # Library configuration (from ST example)
├── stm32f4xx_it.c / .h     # Exception and interrupt handlers (from ST example)
├── system_stm32f4xx.c      # CMSIS system file (from ST example)
└── README.md
```

> The startup file, linker script and CMSIS headers (`stm32f4xx.h`) come with the ST firmware package and must be added to your IDE project.

---

## 🚀 Getting Started

### Prerequisites

- An **STM32F4 Discovery** board and a USB cable
- An ARM toolchain / IDE of your choice, with the **ST STM32F4 firmware package** (CMSIS + startup files)
- Reference manual **RM0090** (STM32F405/407/415/417)

### Build and flash

1. Clone the repository:
   ```bash
   git clone https://github.com/WadiiGaied/<repository-name>.git
   ```
2. Create a project for the **STM32F407VG** in your IDE and add all the source files.
3. Add the startup file, linker script and CMSIS headers from the ST firmware package.
4. Connect the board through the **ST-LINK USB** port.
5. Build and flash. The green and orange LEDs start blinking.

---

## 🔮 Limitations & Roadmap

**Current limitations**

- Only ports **A to G** are supported (GPIOH and GPIOI are not handled).
- Output speed (`OSPEEDR`), pull-up/pull-down (`PUPDR`) and alternate function selection (`AFR`) are not configurable yet.
- Pins are written through `ODR` (read-modify-write), not through the atomic `BSRR` register.
- No parameter checking.

**Roadmap**

- [ ] Output speed configuration (`OSPEEDR`)
- [ ] Pull-up / pull-down configuration (`PUPDR`)
- [ ] Alternate function selection (`AFRL` / `AFRH`)
- [ ] Atomic set/reset with `BSRR`
- [ ] `GPIO_TogglePin` function
- [ ] Support for GPIOH and GPIOI
- [ ] External interrupts (EXTI)

---

## 👤 Author

**Wadii Gaied** — Embedded systems & robotics

[![GitHub](https://img.shields.io/badge/GitHub-WadiiGaied-181717?style=flat&logo=github)](https://github.com/WadiiGaied)

---

<div align="center">

⭐ If this project helps you, feel free to give it a star!

</div>