# 🔐 SecureEntry

## OTP & GSM-Based Two-Step Time-Limited Vault Access System

![Language](https://img.shields.io/badge/Language-Embedded%20C-blue)
![Microcontroller](https://img.shields.io/badge/Microcontroller-LPC2148-orange)
![Architecture](https://img.shields.io/badge/Architecture-ARM7-red)
![Communication](https://img.shields.io/badge/Communication-GSM-green)
![Authentication](https://img.shields.io/badge/Authentication-OTP-purple)
![Platform](https://img.shields.io/badge/Platform-Embedded%20Systems-blueviolet)
![Project](https://img.shields.io/badge/Project-Major%20Project-success)

---

## 📌 Table of Contents

- Project Overview
- Problem Statement
- Proposed Solution
- Project Objectives
- Key Features
- Technical Specifications
- Hardware Requirements
- Software Requirements
- System Architecture
- Working Principle
- Authentication Flowchart
- OTP Sequence Diagram
- Administrator Module
- User Management
- Remote SMS Management
- Door Control Mechanism
- Communication Protocols
- EEPROM Data Management
- Error Handling
- Project Structure
- Module Description
- Installation and Configuration
- Testing Scenarios
- Applications
- Advantages
- Limitations
- Future Enhancements
- Learning Outcomes
- Conclusion

---

## 📖 Project Overview

SecureEntry is an embedded systems-based vault access control prototype developed using the LPC2148 ARM7 microcontroller and Embedded C.

The system implements two-step authentication by combining user ID and password verification with GSM-based One-Time Password (OTP) authentication.

After successful authentication, the system grants access to the vault for a predefined duration and automatically closes the door.

The project integrates GSM communication, real-time clock operations, EEPROM-based persistent storage, keypad interfacing, LCD display, motor control and administrator-level user management.

The system also supports remote user blocking and unblocking through registered mobile numbers using SMS communication.

---

## ❗ Problem Statement

Traditional vault access systems primarily depend on physical keys or static passwords.

These methods have several limitations:

- Physical keys can be lost or duplicated.
- Static passwords can be compromised.
- Unauthorized access attempts may not be controlled.
- Access permissions cannot always be managed remotely.
- Doors may remain open longer than necessary.
- Traditional systems may lack automated authentication mechanisms.

SecureEntry addresses these challenges through a combination of embedded hardware, two-step authentication and time-limited access control.

---

## 💡 Proposed Solution

The proposed system combines:

- User ID identification.
- Password-based primary authentication.
- GSM-based secondary OTP authentication.
- RTC-based OTP expiration.
- Automatic door opening and closing.
- EEPROM-based user data management.
- Failed-attempt monitoring.
- Administrator-level access management.
- Remote SMS-based user blocking and unblocking.

Access is granted only after successful completion of both authentication stages.

---

## 🎯 Project Objectives

- Develop an embedded vault access control prototype.
- Implement two-step user authentication.
- Generate and verify six-digit OTPs.
- Deliver OTPs through GSM-based SMS communication.
- Restrict access using predefined time limits.
- Automatically control vault door operations.
- Store user information in non-volatile EEPROM memory.
- Implement failed-attempt lockout mechanisms.
- Enable administrator-level user management.
- Support remote access management through SMS.
- Integrate multiple embedded communication protocols.
- Provide user-friendly LCD and keypad interfaces.

---

## ✨ Key Features

### User Authentication

- Four-digit user ID.
- Four-digit password.
- Six-digit OTP verification.
- Two-step authentication.
- Password entry timeout.
- OTP expiration countdown.
- OTP invalidation after successful verification.
- User account status verification.

### Security and Access Control

- Maximum of three failed password attempts.
- Temporary user account lockout.
- Administrator password protection.
- Administrator failed-attempt lockout.
- Remote user blocking.
- Remote user unblocking.
- Registered SMS sender verification.
- Automatic door closing.
- Time-limited vault access.

### Administrator Features

- Add new users.
- Modify existing users.
- Delete registered users.
- View registered users.
- Block user accounts.
- Unblock user accounts.
- Change administrator password.
- Manage registered mobile numbers.
- Maintain user records in EEPROM.

### Hardware Features

- LPC2148 ARM7 microcontroller.
- GSM modem interfacing.
- 4×4 matrix keypad.
- Character LCD display.
- RTC-based timing.
- SPI EEPROM interfacing.
- GPIO-based motor control.
- External interrupt-based management mode.
- Custom LCD characters for door status.

### System Reliability Features

- GSM initialization and network checks.
- GSM connection retry during startup.
- SIM and network diagnostics.
- Signal strength diagnostics.
- EEPROM diagnostics.
- Mobile number validation.
- LCD-based error notifications.
- Mechanical switch debouncing.
- Persistent user information storage.

---

## ⚙️ Technical Specifications

| Parameter | Specification |
|---|---|
| Microcontroller | LPC2148 |
| Processor Architecture | ARM7TDMI-S |
| Programming Language | Embedded C |
| Crystal Frequency | 12 MHz |
| CPU Clock | 60 MHz |
| Peripheral Clock | 15 MHz |
| Authentication Method | Password + GSM OTP |
| User ID Length | 4 Digits |
| Password Length | 4 Digits |
| OTP Length | 6 Digits |
| OTP Validity | 60 Seconds |
| Password Entry Timeout | 30 Seconds |
| Door Open Duration | 10 Seconds |
| Motor Opening Duration | 2 Seconds |
| Motor Closing Duration | 2 Seconds |
| Maximum Registered Users | 4 |
| Maximum Password Attempts | 3 |
| User Lockout Duration | 120 Seconds |
| Maximum Admin Attempts | 3 |
| Admin Lockout Duration | 60 Seconds |
| EEPROM | 25LC512 |
| GSM Baud Rate | 9600 bps |
| Keypad | 4×4 Matrix Keypad |
| Display | Character LCD |
| Mobile Number Length | 10 Digits |
| Communication Protocols | UART, SPI |
| Management Mode | External Interrupt |
| Target Selection | Hardware / Simulator |

---

## 🔧 Hardware Requirements

| Component | Purpose |
|---|---|
| LPC2148 ARM7 Microcontroller | Main processing and control |
| GSM Module | OTP delivery and SMS communication |
| 4×4 Matrix Keypad | User ID, password and OTP input |
| Character LCD | Display prompts and system status |
| 25LC512 EEPROM | Persistent user data storage |
| LPC2148 RTC | Timekeeping and OTP expiration |
| Door Motor | Vault opening and closing |
| Suitable Motor Driver | Motor direction and power control |
| Push Button / Switch | Administrator mode activation |
| SIM Card | GSM network communication |
| Power Supply | Hardware power requirements |
| Connecting Wires | Hardware interconnection |

Exact GSM modem, motor driver and power supply models depend on the physical hardware setup.

---

## 💻 Software Requirements

| Software | Purpose |
|---|---|
| Embedded C | Firmware development |
| Keil µVision | Embedded firmware development and compilation |
| Proteus | Optional simulation environment |
| Flash Magic | Programming LPC2148 hardware |
| Git | Version control |
| GitHub | Source code hosting and documentation |

---

## 🏗️ system Architecture 

```mermaid
flowchart TD
    U[User] --> K[4x4 Matrix Keypad]
    A[Administrator] --> SW[Management Switch]

    K --> MCU[LPC2148 ARM7 Microcontroller]
    SW -->|External Interrupt| MCU

    MCU <-->|UART0| GSM[GSM Module]
    GSM <-->|SMS| MOBILE[Registered Mobile Phone]

    MCU <-->|SPI0| EEPROM[25LC512 EEPROM]

    RTC[Real-Time Clock] --> MCU

    MCU --> LCD[Character LCD Display]
    MCU --> DRIVER[Motor Driver]
    DRIVER --> DOOR[Vault Door]

    POWER[Power Supply] --> MCU
    POWER --> GSM
    POWER --> DRIVER

    style MCU fill:#1565c0,color:#ffffff
    style GSM fill:#2e7d32,color:#ffffff
    style EEPROM fill:#6a1b9a,color:#ffffff
    style DOOR fill:#e65100,color:#ffffff
```

---

## 🔄 System Working Principle

### Stage 1: System Initialization

When the system starts:

1. Initialize the LCD.
2. Initialize the matrix keypad.
3. Initialize the real-time clock.
4. Initialize the external interrupt and management switch.
5. Initialize UART0.
6. Initialize the OTP module.
7. Initialize SPI0 and EEPROM.
8. Initialize stored user records.
9. Initialize the door motor.
10. Initialize custom LCD characters.
11. Initialize the GSM module.
12. Check GSM network availability.

If the GSM network is not ready, the system retries the connection.

### Stage 2: Primary Authentication

1. The user enters a registered user ID.
2. The system searches the EEPROM user records.
3. The system checks the account status.
4. The user enters the password.
5. The entered password is compared with the stored password.
6. Invalid password attempts are monitored.

### Stage 3: Secondary Authentication

1. The system generates a six-digit OTP.
2. The OTP is sent to the registered mobile number through GSM.
3. The user enters the received OTP using the keypad.
4. The system verifies the OTP.
5. The RTC is used to monitor OTP validity.
6. Expired or invalid OTPs do not grant access.

### Stage 4: Vault Access

1. Successful authentication grants access.
2. The door motor rotates in the opening direction.
3. The door remains open for ten seconds.
4. The motor rotates in the closing direction.
5. The door returns to its closed state.
6. The system returns to normal operation.

---

## 📊 Authentication Flowchart

```mermaid
flowchart TD
    A([Start]) --> B[Initialize System]
    B --> C{GSM Network Ready?}

    C -->|No| D[Retry GSM Connection]
    D --> C

    C -->|Yes| E[Enter User ID]
    E --> F{Registered User?}

    F -->|No| G[Access Denied]
    F -->|Yes| H{Account Active?}

    H -->|No| I[Display Blocked Status]
    H -->|Yes| J[Enter Password]

    J --> K{Password Correct?}

    K -->|No| L[Update Failed Attempt Count]
    L --> M{Attempt Limit Reached?}

    M -->|No| J
    M -->|Yes| N[Temporary User Lockout]

    K -->|Yes| O[Generate Six-Digit OTP]
    O --> P[Send OTP Through GSM]
    P --> Q{SMS Sent Successfully?}

    Q -->|No| G
    Q -->|Yes| R[Enter OTP]

    R --> S{OTP Valid and Not Expired?}

    S -->|No| G
    S -->|Yes| T[Invalidate OTP]

    T --> U[Grant Access]
    U --> V[Open Vault Door]
    V --> W[Hold Door Open for 10 Seconds]
    W --> X[Close Vault Door]

    X --> Y([Return to Login])
    G --> Y
    I --> Y
    N --> Y

    style A fill:#1565c0,color:#ffffff
    style U fill:#2e7d32,color:#ffffff
    style G fill:#c62828,color:#ffffff
    style N fill:#c62828,color:#ffffff
    style X fill:#e65100,color:#ffffff
```

---

## 📱 OTP Authentication Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Keypad
    participant MCU as LPC2148
    participant EEPROM
    participant RTC
    participant GSM
    participant Mobile
    participant Door

    User->>Keypad: Enter User ID and Password
    Keypad->>MCU: Send Input
    MCU->>EEPROM: Retrieve User Record
    EEPROM-->>MCU: User Credentials and Status

    alt Primary Authentication Successful
        MCU->>RTC: Read Current Time
        RTC-->>MCU: Time Information
        MCU->>MCU: Generate OTP
        MCU->>GSM: Send OTP Message
        GSM->>Mobile: Deliver SMS
        Mobile-->>User: Display Received OTP

        User->>Keypad: Enter OTP
        Keypad->>MCU: Submit OTP
        MCU->>RTC: Check OTP Expiration

        alt OTP Valid
            MCU->>MCU: Invalidate OTP
            MCU->>Door: Open Door
            Note over MCU,Door: Hold Open for 10 Seconds
            MCU->>Door: Close Door
        else OTP Invalid or Expired
            MCU-->>User: Access Denied
        end

    else Primary Authentication Failed
        MCU->>EEPROM: Update Failed Attempt Count
        MCU-->>User: Authentication Failed
    end
```

---

## 👨‍💼 Administrator Module

The administrator module provides centralized management of registered users.

Management mode is initiated through an external interrupt generated by a dedicated switch.

The administrator must authenticate before accessing management functions.

### Administrator Operations

| Operation | Description |
|---|---|
| Add User | Register a new user |
| Modify User | Update existing user information |
| Delete User | Remove a registered user |
| View Users | Display registered user details |
| Block User | Restrict user access |
| Unblock User | Restore user access |
| Change Admin Password | Update administrator credentials |

### Administrator Flowchart

```mermaid
flowchart TD
    A[Press Management Switch] --> B[External Interrupt]
    B --> C[Administrator Login]
    C --> D{Password Correct?}

    D -->|No| E[Update Failed Attempt Count]
    E --> F{Maximum Attempts Reached?}

    F -->|No| C
    F -->|Yes| G[Admin Lockout for 60 Seconds]

    D -->|Yes| H[Administrator Menu]

    H --> I[Add User]
    H --> J[Modify User]
    H --> K[Delete User]
    H --> L[View Users]
    H --> M[Block or Unblock User]
    H --> N[Change Admin Password]

    I --> O[Update EEPROM]
    J --> O
    K --> O
    M --> O
    N --> O

    O --> H
    L --> H
    H --> P[Exit Management Mode]
    G --> P
    P --> Q[Return to Normal Operation]

    style H fill:#1565c0,color:#ffffff
    style O fill:#6a1b9a,color:#ffffff
    style G fill:#c62828,color:#ffffff
```

---

## 👥 User Management

The system supports up to four registered users.

Each user record contains information such as:

- User ID.
- Password.
- Registered mobile number.
- Account status.
- Failed password attempt count.
- Temporary block timing information.

### User Account States

```mermaid
stateDiagram-v2
    [*] --> Inactive

    Inactive --> Active: User Registration
    Active --> Blocked: Failed Attempts or Manual Block
    Blocked --> Active: Authorized Unblock or Temporary Lockout Expiry
    Active --> Inactive: Delete User
    Blocked --> Inactive: Delete User
```

### User Status Table

| Status | Description |
|---|---|
| Active | Registered user eligible for authentication |
| Inactive | Empty or deleted user record |
| Blocked | User access restricted |

---

## 📨 Remote SMS-Based Access Management

SecureEntry supports remote user blocking and unblocking through GSM SMS communication.

The system checks the incoming SMS command and verifies whether the sender matches the registered mobile number associated with the target user.

### Supported Operations

| Operation | Description |
|---|---|
| BLOCK | Restrict the associated user's access |
| UNBLOCK | Restore the associated user's access |

### Remote SMS Flowchart

```mermaid
flowchart TD
    A[Receive Incoming SMS] --> B[Read SMS Using GSM Module]
    B --> C{Recognized Command?}

    C -->|No| D[Ignore Unsupported Command]
    C -->|Yes| E[Identify Target User]

    E --> F{Registered Sender?}

    F -->|No| G[Reject Command]
    F -->|Yes| H{Command Type}

    H -->|BLOCK| I[Set User Status to Blocked]
    H -->|UNBLOCK| J[Restore Active User Status]

    I --> K[Cancel Active OTP if Applicable]
    K --> L[Update EEPROM]
    J --> L

    L --> M[Send SMS Confirmation]
    M --> N[Display Status on LCD]

    style I fill:#c62828,color:#ffffff
    style J fill:#2e7d32,color:#ffffff
```

---

## 🚪 Door Control Mechanism

The door control module uses GPIO outputs to control motor direction.

The motor is activated only after successful user authentication.

### Door Operation Stages

| Stage | Operation | Duration |
|---|---|---|
| Stage 1 | Motor forward - Door opening | 2 Seconds |
| Stage 2 | Motor stopped - Door open | 10 Seconds |
| Stage 3 | Motor reverse - Door closing | 2 Seconds |
| Stage 4 | Motor stopped - Door closed status | 2 Seconds |

### Door Operation Timeline

```mermaid
gantt
    title Door Access Operation Timeline
    dateFormat ss
    axisFormat %S sec

    section Door Operation
    Door Opening       :a1, 00, 2s
    Door Open          :a2, after a1, 10s
    Door Closing       :a3, after a2, 2s
    Closed Status      :a4, after a3, 2s
```

### Door State Diagram

```mermaid
stateDiagram-v2
    [*] --> Closed

    Closed --> Opening: Authentication Successful
    Opening --> Opened: Motor Forward for 2 Seconds
    Opened --> Closing: 10 Second Hold Completed
    Closing --> Closed: Motor Reverse for 2 Seconds
```

The current implementation uses timed motor operation. Physical door-position feedback is not demonstrated in the supplied source archive.

---

## ⏱️ Timing and Security Configuration

```mermaid
pie showData
    title Configured Timing Values in Seconds
    "User Lockout" : 120
    "Admin Lockout" : 60
    "OTP Validity" : 60
    "Password Timeout" : 30
    "Door Open Duration" : 10
```

The chart compares configured timing values. These are independent settings, not percentages of total execution time.

| Configuration | Duration |
|---|---:|
| Password Entry | 30 Seconds |
| OTP Validity | 60 Seconds |
| Door Opening | 2 Seconds |
| Door Open Hold | 10 Seconds |
| Door Closing | 2 Seconds |
| User Lockout | 120 Seconds |
| Administrator Lockout | 60 Seconds |

---

## 🔌 Communication Protocols

### UART Communication

UART0 is used for serial communication between the LPC2148 microcontroller and the GSM module.

- Baud rate: 9600 bps.
- GSM AT command communication.
- SMS transmission.
- SMS reception.
- GSM modem diagnostics.
- Network registration checks.

```mermaid
flowchart LR
    A[LPC2148 UART0] <-->|Serial Communication| B[GSM Modem]
    B <-->|GSM Network| C[Registered Mobile Phone]
```

### SPI Communication

SPI0 is used to communicate with the 25LC512 EEPROM.

- Persistent data storage.
- User record reading and writing.
- Administrator credential storage.
- User status management.
- Failed attempt information storage.

```mermaid
flowchart LR
    A[LPC2148 SPI Master] <-->|MOSI MISO SCLK CS| B[25LC512 EEPROM]
    B --> C[Persistent User Records]
```

### GPIO Interfacing

GPIO is used for:

- Matrix keypad interfacing.
- LCD interfacing.
- Motor direction control.
- Switch interfacing.

### External Interrupt

The EINT1 external interrupt is used to request administrator management mode.

Mechanical switch debouncing is included in the main application flow.

---

## 💾 EEPROM Data Management

The 25LC512 EEPROM provides non-volatile storage for user information.

Stored information can be retained after power loss.

```mermaid
flowchart TD
    A[25LC512 EEPROM] --> B[User Records]
    A --> C[Administrator Information]
    A --> D[Initialization Information]
    A --> E[Mobile Number Records]

    B --> F[User ID]
    B --> G[Password]
    B --> H[Account Status]
    B --> I[Failed Attempts]
    B --> J[Block Timing]

    C --> K[Admin Password]
    E --> L[Registered Mobile Numbers]
```

### EEPROM Features

- Persistent user records.
- Initialization markers.
- User registration and modification.
- User record deletion.
- User record compaction.
- Administrator password storage.
- Mobile number storage.
- User account status storage.
- Failed-attempt tracking.
- EEPROM diagnostic checks.

---

## ⌨️ Keypad Interface

The 4×4 matrix keypad provides numeric input and menu navigation.

| Key | Function |
|---|---|
| 0–9 | Numeric Input |
| B | Backspace |
| C | Clear Input |
| D | Confirm / Enter |
| * | Previous Menu |
| # | Next Menu |

The keypad is used for:

- User ID entry.
- Password entry.
- OTP entry.
- Mobile number entry.
- Administrator authentication.
- Menu navigation.

---

## 🖥️ LCD Interface

The LCD provides interactive prompts and system status information.

Example display messages include:

- SECURE DOOR
- ENTRY SECURITY
- GSM CONNECTED
- SMS READY
- GSM INIT FAILED
- NETWORK NOT READY
- OTP SENT
- CHECK MOBILE
- OTP TIME
- USER BLOCKED
- USER UNBLOCKED
- ACCESS DENIED
- SMS FAILED

Custom LCD characters are used to represent different door operation states.

---

## 📡 GSM Diagnostics and Error Handling

The GSM module includes diagnostic checks for modem and network-related problems.

| Diagnostic Condition | Description |
|---|---|
| Module Failure | GSM module communication failure |
| SIM Not Inserted | SIM card unavailable |
| SIM Not Ready | SIM card initialization incomplete |
| No Network | GSM network unavailable |
| Network Searching | Searching for available network |
| Network Denied | Network registration rejected |
| Weak Signal | Insufficient signal strength |
| Unknown Signal | Signal information unavailable |
| SMS Failure | Message transmission unsuccessful |

The system provides LCD notifications for detected errors and retries GSM connectivity during startup when necessary.

---

## 📁 Project Structure

```text
SecureEntry/
│
├── main.c
├── main_dly.c
│
├── Keypad.c
├── kpm.h
├── kpm_defines.h
│
├── lcd.c
├── lcd.h
├── lcd_defines.h
│
├── gsm.c
├── gsm.h
│
├── otp.c
├── otp.h
│
├── user.c
├── user.h
│
├── rtc.c
├── rtc.h
│
├── door.c
├── door.h
├── door_cgram.c
├── door_cgram.h
│
├── spi.c
├── spi.h
├── spi_defines.h
│
├── spi_eeprom.c
├── spi_eeprom.h
├── spi_eeprom_defines.h
│
├── uart.c
├── uart.h
├── uart_defines.h
│
├── eint.c
├── eint.h
│
├── switch.c
├── switch.h
│
├── defines.h
├── delay.h
├── types.h
├── secureentry_config.h
│
└── README.md
```

---

## 📚 Source Code Module Description

| Module | Responsibility |
|---|---|
| main.c | System initialization and main application loop |
| main_dly.c | Software delay routines |
| Keypad.c | Matrix keypad scanning and input |
| kpm.h | Keypad function declarations |
| kpm_defines.h | Keypad configuration and key definitions |
| lcd.c | LCD initialization and display operations |
| lcd.h | LCD function declarations |
| lcd_defines.h | LCD commands and configuration |
| gsm.c | GSM communication, SMS and diagnostics |
| gsm.h | GSM function declarations and diagnostic codes |
| otp.c | OTP generation, verification and expiration |
| otp.h | OTP function declarations |
| user.c | User authentication and administration |
| user.h | User management function declarations |
| rtc.c | Real-time clock operations |
| rtc.h | RTC function declarations |
| door.c | Motor-based door control |
| door.h | Door control function declarations |
| door_cgram.c | Custom LCD door characters |
| door_cgram.h | Custom character declarations |
| spi.c | SPI initialization and communication |
| spi.h | SPI function declarations |
| spi_defines.h | SPI configuration |
| spi_eeprom.c | EEPROM read, write and diagnostic operations |
| spi_eeprom.h | EEPROM function declarations |
| spi_eeprom_defines.h | EEPROM configuration |
| uart.c | UART initialization and serial communication |
| uart.h | UART function declarations |
| uart_defines.h | UART configuration |
| eint.c | External interrupt handling |
| eint.h | Interrupt declarations |
| switch.c | Management switch initialization |
| switch.h | Switch function declarations |
| defines.h | Common system definitions |
| delay.h | Delay function declarations |
| types.h | Custom data type definitions |
| secureentry_config.h | Hardware target and clock configuration |

---

## 📈 Project Statistics

| Metric | Value |
|---|---:|
| Original Source and Header Files | 37 |
| C Source Files | 14 |
| Header Files | 23 |
| Initial Commit Insertions | 4,952 |
| Maximum Registered Users | 4 |
| Authentication Stages | 2 |
| OTP Digits | 6 |
| Serial Communication Protocols | 2 |

### Source Code Distribution

```mermaid
pie showData
    title Original Project File Distribution
    "C Source Files" : 14
    "Header Files" : 23
```

### Functional Module Architecture

```mermaid
flowchart TD
    A[SecureEntry Firmware]

    A --> B[Authentication]
    A --> C[Communication]
    A --> D[Hardware Interface]
    A --> E[Data Management]
    A --> F[System Control]

    B --> B1[User Login]
    B --> B2[OTP Verification]
    B --> B3[Admin Login]

    C --> C1[GSM]
    C --> C2[UART]
    C --> C3[SPI]

    D --> D1[Keypad]
    D --> D2[LCD]
    D --> D3[Door Motor]

    E --> E1[EEPROM]
    E --> E2[User Records]
    E --> E3[Account Status]

    F --> F1[RTC]
    F --> F2[External Interrupt]
    F --> F3[Delay Routines]
    F --> F4[Target Configuration]
```

---

## 🚀 Installation and Configuration

### Step 1: Clone the Repository

```bash
git clone https://github.com/rohithreddy9652/SecureEntry-OTP-GSM-Based-Two-Step-Time-Limeted-Vault-Access-System.git
```

### Step 2: Open the Project Directory

```bash
cd SecureEntry-OTP-GSM-Based-Two-Step-Time-Limeted-Vault-Access-System
```

### Step 3: Configure Keil

1. Open Keil µVision.
2. Create a new LPC2148 project.
3. Select the appropriate ARM7 target device.
4. Add the supplied C source files.
5. Configure the required header files.
6. Configure the appropriate startup files and toolchain settings.
7. Set the required clock configuration.

### Step 4: Select the Target

Open the following file:

```text
secureentry_config.h
```

For physical LPC2148 hardware:

```c
#define TARGET_HARDWARE 1
```

For simulator configuration:

```c
#define TARGET_HARDWARE 0
```

### Step 5: Configure Clock Settings

```c
#define FOSC_HZ 12000000UL
#define CCLK_HZ 60000000UL
#define PCLK_HZ 15000000UL
#define GSM_UART_BAUD 9600UL
```

### Step 6: Configure User Information

- Replace demonstration credentials.
- Configure registered mobile numbers.
- Verify user records.
- Configure the GSM module and SIM card.
- Verify EEPROM connectivity.
- Confirm the correct hardware pin configuration.

Never publish actual passwords or personal mobile numbers in a public repository.

### Step 7: Build the Firmware

1. Configure the required project dependencies.
2. Compile the source files using Keil.
3. Resolve any compilation or configuration issues.
4. Generate the required firmware output.

### Step 8: Deploy the Firmware

For physical hardware:

1. Connect the LPC2148 hardware kit.
2. Open Flash Magic.
3. Select the appropriate microcontroller and communication port.
4. Select the generated firmware file.
5. Program the microcontroller.
6. Verify hardware operation.

For simulation:

1. Create the required Proteus circuit.
2. Configure the LPC2148 and peripherals.
3. Load the compiled firmware.
4. Verify the supported simulation behavior.

### Build Status

The repository contains the Embedded C source and header files.

Keil project configuration, startup files, Proteus schematics and compiled firmware are not included in the supplied archive.

The above instructions are a setup guide and not a verified build procedure.

---

## 🧪 Testing Scenarios

The following test cases are recommended for validating the system.

| Test ID | Test Scenario | Expected Result |
|---|---|---|
| TC01 | Valid User ID | Password prompt displayed |
| TC02 | Invalid User ID | Access denied |
| TC03 | Correct Password | OTP generation initiated |
| TC04 | Incorrect Password | Failed attempt recorded |
| TC05 | Three Incorrect Passwords | Temporary user lockout |
| TC06 | Password Entry Timeout | Authentication interrupted |
| TC07 | Valid OTP | Access granted |
| TC08 | Invalid OTP | Access denied |
| TC09 | Expired OTP | Access denied |
| TC10 | Reuse Verified OTP | OTP rejected |
| TC11 | GSM Network Unavailable at Startup | Connection retry |
| TC12 | SMS Transmission Failure | Error displayed |
| TC13 | EEPROM Failure | Diagnostic error displayed |
| TC14 | Successful Authentication | Door opening initiated |
| TC15 | Door Open Timeout | Automatic closing initiated |
| TC16 | Valid Administrator Password | Management menu displayed |
| TC17 | Repeated Invalid Admin Password | Administrator lockout |
| TC18 | Add New User | User record stored |
| TC19 | Modify User | User information updated |
| TC20 | Delete User | User record removed |
| TC21 | Blocked User Login | Access denied |
| TC22 | Authorized SMS Block | User account blocked |
| TC23 | Authorized SMS Unblock | User account restored |
| TC24 | Unregistered SMS Sender | Command rejected |
| TC25 | Power Restart | Stored EEPROM records retained |

These are proposed validation scenarios. Actual test results should be recorded after hardware or simulator testing.

---

## 🏢 Potential Applications

With appropriate hardware validation and security improvements, the project concept can be adapted for:

- Bank vault access systems.
- Electronic security lockers.
- Restricted access rooms.
- Industrial access control.
- Laboratory security systems.
- Confidential document storage.
- Smart door locking systems.
- Embedded authentication systems.
- Educational security prototypes.

---

## ✅ Advantages

- Combines two authentication stages.
- Supports time-limited access.
- Provides automatic door control.
- Supports multiple registered users.
- Stores user records in non-volatile memory.
- Provides remote SMS-based access management.
- Includes failed-attempt lockout mechanisms.
- Provides administrator-level user management.
- Includes hardware diagnostic functions.
- Uses a modular Embedded C architecture.
- Integrates multiple microcontroller peripherals.
- Does not require an internet-based cloud backend.

---

## ⚠️ Limitations

SecureEntry is an educational embedded systems prototype.

The current implementation has the following limitations:

- OTP generation is deterministic and based on RTC information rather than a cryptographically secure random generator.
- Passwords are stored without cryptographic protection.
- Demonstration credentials must be replaced before deployment.
- GSM authentication depends on mobile network availability.
- SMS-based sender verification is not equivalent to cryptographic message authentication.
- The current configuration supports a maximum of four users.
- Door control is based on predefined motor operating durations.
- Physical door-position verification is not demonstrated.
- Biometric authentication is not implemented.
- Cloud-based monitoring and audit logging are not implemented.
- Production-level security and hardware reliability have not been independently verified.

The prototype should not be used as the sole security mechanism for a real high-security vault without substantial improvements and validation.

---

## 🔮 Future Enhancements

- Cryptographically secure OTP generation.
- Protected password and credential storage.
- Secure remote command authentication.
- Fingerprint-based authentication.
- RFID or NFC authentication.
- Mobile application integration.
- IoT-based remote monitoring.
- Cloud-based access history.
- Real-time security notifications.
- Tamper detection sensors.
- Door-position feedback sensors.
- Emergency access mechanisms.
- Battery backup.
- Expanded user capacity.
- Hardware watchdog integration.
- Secure firmware updates.
- Comprehensive hardware and security testing.

---

## 🎓 Learning Outcomes

This project demonstrates practical knowledge of:

- Embedded C programming.
- ARM7 microcontroller architecture.
- Register-level programming.
- GPIO configuration.
- UART serial communication.
- SPI communication.
- GSM AT commands.
- SMS-based communication.
- EEPROM memory interfacing.
- RTC programming.
- External interrupts.
- Matrix keypad interfacing.
- LCD interfacing.
- Custom LCD character generation.
- Motor direction control.
- Authentication logic.
- User management.
- Error handling.
- Modular firmware development.
- Embedded system integration.
- Git and GitHub version control.

---

## 📷 Project Demonstration

Project photographs, circuit diagrams, simulation screenshots and demonstration videos can be added here when available.

Suggested demonstration content:

- Physical hardware setup.
- User ID and password entry.
- OTP received on registered mobile.
- OTP verification.
- Automatic door opening and closing.
- Administrator management menu.
- Remote SMS-based blocking and unblocking.

---

## 📝 Conclusion

SecureEntry demonstrates the development of an integrated embedded vault access control prototype using the LPC2148 ARM7 microcontroller.

By combining password authentication, GSM-based OTP verification, EEPROM storage, RTC-based timing, administrator management and automatic door control, the project illustrates how multiple embedded technologies can work together in an access control application.

The modular architecture provides a foundation for further development, hardware validation and security improvements.

---

## 👨‍💻 Project Information

| Field | Details |
|---|---|
| Project Name | SecureEntry |
| Project Title | OTP & GSM-Based Two-Step Time-Limited Vault Access System |
| Project Domain | Embedded Systems |
| Project Type | Major Project |
| Programming Language | Embedded C |
| Microcontroller | LPC2148 ARM7 |
| Repository | GitHub |

---

## 🔗 GitHub Repository

[SecureEntry - OTP & GSM-Based Two-Step Time-Limited Vault Access System](https://github.com/rohithreddy9652/SecureEntry-OTP-GSM-Based-Two-Step-Time-Limeted-Vault-Access-System)

---

## ⭐ Support

If you find this project useful for learning Embedded C, ARM7 microcontrollers or embedded access control systems, consider starring the repository.

---

**SecureEntry — Embedded Authentication, Intelligent Access Control and Timed Door Automation.**
