# STM32F103 Encoder PID

Closed-loop speed control for a DC gear motor on the STM32F103C8T6, using encoder feedback and PID with feedforward.

## How it works

Every 10 ms the firmware reads the encoder, converts the count to wheel speed in m/s, and updates the PWM output. Feedforward supplies the base PWM and PID corrects the remaining error. Status is printed over UART every 200 ms.

## Wiring

| Pin | Function |
| --- | --- |
| PA8, PA9 | Encoder channels A and B (TIM1) |
| PA2 | LPWM, reverse (TIM2 CH3) |
| PA3 | RPWM, forward (TIM2 CH4) |
| PB6 | Motor driver enable |
| PB10, PB11 | UART TX and RX (USART3, 115200 baud) |

## Settings

Set these at the top of [`Core/Src/main.c`](Core/Src/main.c) to match your hardware:

| Setting | Default |
| --- | --- |
| `MOTOR_MAX_RPM` | 111 |
| `WHEEL_DIAMETER_M` | 0.100 |
| `ENCODER_PPR` | 11 |
| `GEAR_RATIO` | 30 |
| `Kp`, `Ki`, `Kd` | 350, 250, 0 |

The motor starts at 0.1 m/s on power-up. Change the `Motor_SetSpeedMPS()` call in `main()` to set another speed.

## Build and flash

Import the `STM32CubeIDE` folder into STM32CubeIDE, build, and flash with an ST-Link. Open `encoder_pid.ioc` in STM32CubeMX to change the pin configuration.
