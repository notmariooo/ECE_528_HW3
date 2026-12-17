# ECE 528/L - Homework 3

## Section I: Review Questions


### Question 1

#### The MSP432 uses the eUSCI_A modules for UART communication. Describe the function of the following registers: UCAxBRW, UCAxMCTLW, UCAxCTLW0, UCAxRXBUF, UCAxTXBUF

UCAxBRW is the baud rate control register. It divides the clock source to set the baud rate.

UCAxMCTLW is the modulation control register. It fine tunes the baud rate when the clock does not divide evenly, and it can turn on oversampling. In this class it is set to 0.

UCAxCTLW0 is the main control register. It sets the parity, bit order, data length, stop bits, mode, and clock source. It also has the UCSWRST bit, which holds the module in reset while you set it up.

UCAxRXBUF is the receive buffer. It holds the last byte that was received. Reading it clears the receive flag.

UCAxTXBUF is the transmit buffer. Writing a byte to it starts sending that byte.


### Question 2

#### What is the purpose of the UCAxSTATW status register in the UART module? Which bits indicate the following?

UCAxSTATW shows the status of the UART. It tells you if the UART is busy and if there were any errors.

The UCBUSY bit (bit 0) shows if the UART is currently transmitting or receiving.

The UCFE bit (bit 6) shows a framing error, the UCPE bit (bit 4) shows a parity error, and the UCOE bit (bit 5) shows an overrun error. The UCRXERR bit (bit 2) is set if any of these errors happen.

There is no bit in UCAxSTATW that shows unread data in the RX buffer. That is the UCRXIFG bit (bit 0) in the UCAxIFG register. It is set when a byte is waiting in RXBUF.


### Question 3

#### Assume that the eUSCI_A3 module is using SMCLK as its clock source, which has a frequency of 12 MHz. Calculate the value that is needed to be written to the UCAxBRW register to configure the eUSCI_A3 module for 115200 baud.

N = 12,000,000 / 115,200 = 104.17. This gets rounded to 104, so UCA3BRW = 104, which is 0x68.

The actual baud rate is 12,000,000 / 104 = 115,385, which is only about 0.16% off, so it still works.


### Question 4

#### (a) Write a function named UART2_Init that configures the eUSCI_A2 module.

Both pins are on Port 3, bits 2 and 3, so the bitmask is 0x0C. The baud rate value is 12 MHz / 115200 = 104 = 0x68.

```c
void UART2_Init(void)
{
    // Set P3.2 and P3.3 to primary module function
    P3->SEL0 |= 0x0C;
    P3->SEL1 &= ~0x0C;

    // Hold eUSCI_A2 in reset
    EUSCI_A2->CTLW0 |= 0x0001;

    // Clear the modulation register
    EUSCI_A2->MCTLW = 0x0000;

    // Disable parity
    EUSCI_A2->CTLW0 &= ~0x8000;

    // MSB first
    EUSCI_A2->CTLW0 |= 0x2000;

    // 8-bit data
    EUSCI_A2->CTLW0 &= ~0x1000;

    // One stop bit
    EUSCI_A2->CTLW0 &= ~0x0800;

    // UART mode
    EUSCI_A2->CTLW0 &= ~0x0600;

    // Asynchronous mode
    EUSCI_A2->CTLW0 &= ~0x0100;

    // Select SMCLK
    EUSCI_A2->CTLW0 |= 0x00C0;

    // 115200 baud
    EUSCI_A2->BRW = 0x0068;

    // Disable interrupts
    EUSCI_A2->IE &= ~0x000F;

    // Release eUSCI_A2 from reset
    EUSCI_A2->CTLW0 &= ~0x0001;
}
```

#### (b) Draw the waveform for the UART TX data line if the main program is transmitting two bytes: 0xF1 followed by 0x55.


The TX line stays high when nothing is being sent. Each byte starts with a start bit, which is low. Then the 8 data bits are sent MSB first. Then there is a stop bit, which is high.

0xF1 is 1111 0001, so the bits sent are 1, 1, 1, 1, 0, 0, 0, 1.

0x55 is 0101 0101, so the bits sent are 0, 1, 0, 1, 0, 1, 0, 1.

The line stays high during the 50 ms delay between the two bytes. Each bit lasts 1 / 115200 = 8.68 us.


### Question 5

#### What is the function of the eUSCI_B module? How does SPI communication differ from UART communication?

The eUSCI_B module is used for SPI and I2C communication.

Synchronization: UART is asynchronous, so the two devices do not share a clock and have to agree on a baud rate. SPI is synchronous, so the devices share a clock.

Clocking: UART has no clock line. In SPI, the master makes the clock (SCLK) and sends it to the slave.

Signaling: UART uses 2 wires, TX and RX. SPI uses 4 wires: SCLK, MOSI, MISO, and CS.

Data framing: UART wraps each byte with a start bit and a stop bit, and can add a parity bit. SPI has no start or stop bits. It just sends the bits while CS is low.


### Question 6

#### (a) Explain the role of the following SPI signals: SCLK, CS, MISO, MOSI

SCLK is the clock signal made by the master. Each clock pulse sends one bit.

CS is chip select. The master pulls it low to pick which slave it is talking to.

MISO is master in, slave out. It carries data from the slave to the master.

MOSI is master out, slave in. It carries data from the master to the slave.

#### (b) What happens if multiple SPI peripheral devices have their CS line asserted simultaneously on the MSP432?

All of the selected devices will try to talk on the MISO line at the same time. This causes a conflict, so the data the MSP432 reads will be wrong. All of the devices will also receive the data on MOSI, so they might act on commands that were not meant for them. Only one CS line should be low at a time.


### Question 7

#### (a) Briefly describe the function of the UCBxCTLW0 (Control Word 0) register from the eUSCI_B module.

UCBxCTLW0 is the main control register for eUSCI_B. It sets the mode (SPI or I2C), clock polarity and phase, bit order, data length, master or slave, and clock source. It also has the UCSWRST bit to hold the module in reset while it is being set up.

#### (b) Which bits need to be cleared or set in the UCBxCTLW0 register to configure the SPI mode used by the eUSCI_B module? Provide a description of each bit.

UCCKPH (bit 15) is the clock phase. It picks which clock edge the data is captured on. On the MSP432, setting it to 1 means data is captured on the first edge.

UCCKPL (bit 14) is the clock polarity. 0 means the clock is low when idle, and 1 means it is high when idle.

UCMSB (bit 13) picks the bit order. 1 means MSB first.

UC7BIT (bit 12) picks the data length. 0 means 8 bits.

UCMST (bit 11) picks master or slave. 1 means master.

UCMODEx (bits 10 to 9) picks 3-pin SPI, 4-pin SPI, or I2C. 00 means 3-pin SPI.

UCSYNC (bit 8) has to be set to 1 for SPI.

UCSWRST (bit 0) holds the module in reset when it is 1.

For SPI mode 0, UCCKPL is 0 and UCCKPH is 1.

#### (c) Which field in the UCBxCTLW0 register selects the clock source used by the eUSCI_B module? Provide the values used and the corresponding clock sources.

The UCSSELx field (bits 7 to 6) picks the clock source. 00 is reserved, 01 is ACLK, 10 is SMCLK, and 11 is also SMCLK.


### Question 8

#### (a) Write a function named EUSCI_B0_SPI_Init that configures the eUSCI_B0 module for SPI communication.

P1.5, P1.6, and P1.7 are bits 5 to 7 of Port 1, so the bitmask is 0xE0. P9.0 is bit 0 of Port 9, so the bitmask is 0x01. For a 1 MHz clock, the divider is 12 MHz / 1 MHz = 12 = 0x0C.

```c
void EUSCI_B0_SPI_Init(void)
{
    // Set P1.5, P1.6, and P1.7 to primary module function
    P1->SEL0 |= 0xE0;
    P1->SEL1 &= ~0xE0;

    // Set P9.0 as a GPIO output for chip select and start it high
    P9->SEL0 &= ~0x01;
    P9->SEL1 &= ~0x01;
    P9->DIR |= 0x01;
    P9->OUT |= 0x01;

    // Hold eUSCI_B0 in reset
    EUSCI_B0->CTLW0 |= 0x0001;

    // SPI mode 0: UCCKPH = 1, UCCKPL = 0
    EUSCI_B0->CTLW0 |= 0x8000;
    EUSCI_B0->CTLW0 &= ~0x4000;

    // MSB first
    EUSCI_B0->CTLW0 |= 0x2000;

    // 8-bit data
    EUSCI_B0->CTLW0 &= ~0x1000;

    // Master mode
    EUSCI_B0->CTLW0 |= 0x0800;

    // 3-pin SPI
    EUSCI_B0->CTLW0 &= ~0x0600;

    // Synchronous mode
    EUSCI_B0->CTLW0 |= 0x0100;

    // Select SMCLK
    EUSCI_B0->CTLW0 |= 0x00C0;

    // 1 MHz SPI clock
    EUSCI_B0->BRW = 0x000C;

    // Release eUSCI_B0 from reset
    EUSCI_B0->CTLW0 &= ~0x0001;

    // Disable interrupts
    EUSCI_B0->IE &= ~0x0003;
}
```

#### (b) If a main program transmits one byte with a value of 0x57, draw the waveforms for Chip Select, SCLK, and MOSI.

CS starts high, goes low before the first clock pulse, stays low for the whole byte, and goes back high at the end.

SCLK is low when idle because it is SPI mode 0. It makes 8 pulses, one for each bit.

0x57 is 0101 0111, so MOSI sends 0, 1, 0, 1, 0, 1, 1, 1 with the MSB first. The data changes on the falling edge of SCLK and is read on the rising edge.
