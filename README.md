# STM32F446RE printf over SWO (ITM)

![STM32](https://img.shields.io/badge/STM32-03234B?style=flat&logo=stmicroelectronics&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black)
![STM32CubeIDE](https://img.shields.io/badge/STM32CubeIDE-03234B?style=flat)

A minimal STM32CubeIDE project for the **STM32F446RE** that redirects `printf()` to the **SWO/ITM debug channel**. You can print debug messages through the ST-LINK debugger without using a UART or any extra wiring.

The example prints a counter once per second.

## Features

- `printf()` retargeted by overriding `_write()` with `ITM_SendChar()`
- No UART pins or USB-to-serial adapter needed
- Generated with STM32CubeMX (HAL drivers)

## Hardware

| Item | Notes |
|---|---|
| STM32F446RE board (e.g. NUCLEO-F446RE) | The on-board ST-LINK provides SWO |
| USB cable | Power, programming and debug |

> SWO must be connected between the MCU and the debugger. On Nucleo boards it is connected through the on-board ST-LINK.

## How it works

```c
int _write(int file, char *ptr, int len) {
    for (int i = 0; i < len; i++)
        ITM_SendChar(*ptr++);   // send each character over ITM stimulus port 0
    return len;
}
```

The main loop then prints:

```c
printf("Counter: %d \n", count);
count++;
HAL_Delay(1000);
```

## Getting started

1. Install [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html).
2. **File → Import → Existing Projects into Workspace**, and select the `testprintf` folder.
3. Build the project (hammer icon).
4. Open **Debug Configurations → Debugger** and enable **Serial Wire Viewer (SWV)**. Set the core clock to match the project's system clock.
5. Start debugging, then open **Window → Show View → SWV → SWV ITM Data Console**.
6. In the console settings, enable **ITM stimulus port 0** and press **Start Trace**.
7. Resume execution. `Counter: 0`, `Counter: 1`, … appear every second.

## Project structure

```
testprintf/
├── Core/
│   ├── Inc/                 # Headers (HAL config, interrupts)
│   └── Src/
│       ├── main.c           # _write() retarget + counter loop
│       ├── syscalls.c       # Newlib system call stubs
│       └── ...              # CubeMX-generated init code
├── Drivers/                 # CMSIS and STM32F4 HAL (from ST)
├── STM32F446RETX_FLASH.ld   # Linker script (flash)
├── STM32F446RETX_RAM.ld     # Linker script (RAM)
└── testprintf.ioc           # STM32CubeMX configuration
```

## Troubleshooting

| Problem | What to check |
|---|---|
| Nothing appears in the SWV console | Port 0 enabled, **Start Trace** pressed, SWV enabled in the debug configuration |
| Garbled or missing output | The core clock in the SWV settings must match the actual system clock |
| Output only appears in bursts | `printf` output is buffered until a newline; keep the `\n` |

## License

Released under the [MIT License](LICENSE).

> ST's CMSIS and HAL files in `Drivers/` keep their own licenses (see the `LICENSE.txt` files there).
