# STM32F334 CAN Non-Volatile RAM Demo

## Overview

This project demonstrates the use of **RTC backup registers** as non-volatile memory (NVRAM) on the STM32F334C8Tx microcontroller. The application stores CAN bus message data in RTC backup registers that persist through power cycles, then transmits this data over the CAN bus at a regular interval.

## Key Features

- **Persistent Data Storage**: Uses RTC backup registers to store 4 bytes of data that survive power loss and system resets
- **CAN Bus Communication**: Transmits data packets over CAN bus at 10 Hz (every 100ms)
- **Configuration Modes**: 
  - Write mode: Stores `0xDEADBEEF` pattern to NVRAM
  - Read mode: Retrieves and transmits stored data from NVRAM
- **Visual Feedback**: GPIO PA2 toggles to indicate activity

## Hardware Configuration

### Microcontroller
- **MCU**: STM32F334C8Tx
- **Core**: ARM Cortex-M4
- **Flash**: 64 KB
- **RAM**: 12 KB
- **CCM RAM**: 4 KB
- **Clock**: HSE-driven PLL (32 MHz system clock)

### Pin Configuration

| Pin | Function | Description |
|-----|----------|-------------|
| PA11 | CAN_RX | CAN receive |
| PA12 | CAN_TX | CAN transmit |
| PA2 | GPIO Output | Activity indicator (toggles every 100ms) |

### CAN Bus Settings
- **Bit Rate**: 500 kbit/s
- **Prescaler**: 4
- **Time Segment 1**: 3TQ
- **Time Segment 2**: 4TQ
- **Sync Jump Width**: 1TQ
- **Standard ID**: 0x0A1
- **Data Length**: 8 bytes
- **Mode**: Normal

## Software Architecture

### Project Structure
```
uwb-stm-can-nvram/
├── Core/
│   ├── Inc/              # Header files
│   │   ├── main.h
│   │   ├── can.h
│   │   ├── rtc.h
│   │   └── gpio.h
│   └── Src/              # Source files
│       ├── main.c        # Main application logic
│       ├── can.c         # CAN peripheral configuration
│       ├── rtc.c         # RTC configuration
│       └── gpio.c        # GPIO configuration
├── Drivers/              # STM32 HAL drivers
│   ├── STM32F3xx_HAL_Driver/
│   └── CMSIS/
├── STM32CubeIDE/         # Build and debug configuration
└── simplenvram.ioc       # STM32CubeMX configuration file
```

### Main Application Flow

1. **Initialization**
   - System clock configuration (32 MHz)
   - GPIO, CAN, and RTC peripherals initialization
   
2. **NVRAM Operation** (compile-time configurable)
   - **Write Mode** (`CHANGERTCDATA` defined): Writes `0xDEADBEEF` to backup register #4
   - **Read Mode** (default): Reads previously stored data from backup register #4
   
3. **Main Loop**
   - Toggle activity LED on PA2
   - Transmit 8-byte CAN message containing NVRAM data
   - Check transmission status
   - 100ms delay between iterations (10 Hz transmission rate)

### RTC Backup Registers

The STM32F334 RTC provides backup registers that are powered by VBAT when main power is lost, preserving data through:
- Power cycles
- System resets
- Standby mode

**Register Used**: Backup Register #4 (`CANMESSAGEREGID`)  
**Data Size**: 4 bytes (32-bit)

## Building and Flashing

### Prerequisites
- STM32CubeIDE or compatible toolchain
- ST-LINK programmer/debugger
- STM32 HAL libraries (included in Drivers/)

### Build Commands

Using STM32CubeIDE:
1. Open the project in STM32CubeIDE
2. Build configuration: `Debug` or `Release`
3. Click **Build** (Ctrl+B)

Using command line:
```bash
cd STM32CubeIDE/Debug
make clean
make all
```

### Flashing
1. Connect ST-LINK to the target board
2. Click **Run** (F11) or **Debug** (F5) in STM32CubeIDE
3. Or use the provided launch configuration: `simplecan Debug.launch`

## Configuration

### Switching Between Write and Read Modes

Edit [Core/Src/main.c](Core/Src/main.c):

**Write Mode** (store new data):
```c
#define CHANGERTCDATA
```

**Read Mode** (retrieve stored data):
```c
//#define CHANGERTCDATA  // Comment out or remove
```

### Changing CAN Message Data

Modify the backup register ID or initial data pattern in [Core/Src/main.c](Core/Src/main.c):
```c
#define CANMESSAGEREGID (4)  // Backup register number (0-31 available)

#ifdef CHANGERTCDATA
uint8_t canData[8] = {0xDE, 0xAD, 0xBE, 0xEF, 0x00, 0x00, 0x00, 0x00};
#endif
```

### Modifying CAN Parameters

Edit [Core/Src/can.c](Core/Src/can.c) in the `MX_CAN_Init()` function:
```c
hcan.Init.Prescaler = 4;       // Adjust for different bit rates
txHeader.StdId = 0x0A1;        // Change CAN identifier
txHeader.DLC = 8;              // Data length (1-8 bytes)
```

## Usage Example

### Test Scenario 1: Writing and Reading Data
1. Enable `CHANGERTCDATA` and flash the firmware
2. The device writes `0xDEADBEEF` to backup register #4
3. Power cycle the device
4. Comment out `CHANGERTCDATA` and reflash
5. The device reads and transmits the preserved `0xDEADBEEF` pattern

### Test Scenario 2: Persistent Storage Verification
1. Run in write mode, then remove power completely
2. Maintain VBAT supply to RTC domain
3. Restore main power
4. Switch to read mode - data should still be present

### Monitoring CAN Messages
Use a CAN bus analyzer or another CAN node to observe transmitted messages:
- **Message ID**: 0x0A1
- **Data Rate**: 10 messages per second
- **Payload**: 8 bytes from NVRAM

## Technical Details

### Clock Configuration
- **HSE**: 8 MHz crystal oscillator
- **PLL**: x4 multiplier → 32 MHz system clock
- **AHB Clock**: 32 MHz
- **APB1 Clock**: 16 MHz (÷2)
- **APB2 Clock**: 32 MHz (÷1)
- **RTC Clock**: LSI (Low Speed Internal, ~40 kHz)

### Power Domains
- **VDD**: Main power supply
- **VBAT**: Backup power for RTC and backup registers
  - When VDD is present, VBAT is not used
  - When VDD is lost, VBAT maintains RTC domain

### Memory Map
| Region | Start Address | Size |
|--------|--------------|------|
| Flash | 0x08000000 | 64 KB |
| RAM | 0x20000000 | 12 KB |
| CCM RAM | 0x10000000 | 4 KB |

## Dependencies

- **STM32F3xx HAL Driver**: v1.5.x or later
- **CMSIS**: ARM Cortex-M core support libraries
- **Compiler**: ARM GCC (arm-none-eabi-gcc) or IAR EWARM

## Troubleshooting

### Issue: Data not persisting after power cycle
**Solution**: 
- Ensure VBAT pin is connected to a backup power source (battery or capacitor)
- Verify RTC domain is properly powered
- Check that backup domain access is enabled

### Issue: CAN messages not transmitting
**Solution**:
- Verify CAN bus has proper termination (120Ω resistors at both ends)
- Check physical connections to CAN_TX and CAN_RX pins
- Confirm CAN bus voltage levels (2.5V recessive, 1.5V/3.5V dominant)
- Ensure another CAN node is present on the bus

### Issue: Build errors
**Solution**:
- Verify STM32CubeIDE is properly installed
- Check that all HAL driver files are present in Drivers/
- Clean and rebuild the project

## Future Enhancements

- [ ] Add CAN message reception handling
- [ ] Implement wear-leveling across multiple backup registers
- [ ] Add CRC checking for data integrity verification
- [ ] Support variable-length message storage
- [ ] Implement RTC timestamp storage alongside data
- [ ] Add UART debug output for monitoring

## License

Copyright (c) 2026 STMicroelectronics. All rights reserved.

This software is licensed under terms that can be found in the LICENSE file in the root directory of this software component. If no LICENSE file comes with this software, it is provided AS-IS.

## Author

Project generated with STM32CubeMX and STM32CubeIDE.

## References

- [STM32F334xx Reference Manual](https://www.st.com/resource/en/reference_manual/dm00093941.pdf)
- [STM32F334 Datasheet](https://www.st.com/resource/en/datasheet/stm32f334c4.pdf)
- [AN4031: Using the STM32F2, STM32F4, and STM32F7 backup domain](https://www.st.com/resource/en/application_note/dm00036065.pdf)
