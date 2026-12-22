# Timer encoder mode (set-up)

CubeMX set-up for reading a quadrature encoder with a hardware timer: TIM2 counts up or down from the two
encoder channels with no CPU work.

| | |
|---|---|
| MCU | STM32F429ZI (CubeMX board STM32F429I-DISC1), 72 MHz |
| Timer | TIM2 in encoder mode, counting on both inputs (TI1 and TI2), TIM2 interrupt enabled |
| Pins | PA0 encoder channel A (TIM2_CH1), PA1 encoder channel B (TIM2_CH2) |
| Tools | STM32CubeIDE, CubeMX 6.14, STM32Cube FW_F4 1.28.2 |

## Status

This commit holds the generated configuration only: `MX_TIM2_Init()` sets up encoder mode, but `main.c` does not
start the timer yet. To read the encoder, add `HAL_TIM_Encoder_Start(&htim2, TIM_CHANNEL_ALL);` in
`USER CODE BEGIN 2` and read the position with `__HAL_TIM_GET_COUNTER(&htim2)` in the main loop.

## Run it

1. In STM32CubeIDE: File › Import › Existing Projects into Workspace, and select this folder.
2. Connect the encoder's A and B outputs to PA0 and PA1, and its supply and GND to the board.
