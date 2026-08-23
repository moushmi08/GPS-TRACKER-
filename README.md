# GPS Tracker - Office Cab Tracking System

A GPS/GSM based safety system for tracking office cabs, built as part of
the **Microprocessor and Microcontroller Lab (EC01)** course.

## Team

- Swathy Krishna Sajeev (B210055EC)
- T K Sreevatsa Murthy (B210656EC)
- Thondepu Moushmi (B210745EC)

## About the Project

The idea was to make late-night office cab travel a bit safer — a single key switch that, when pressed, sends an SMS with the cab's live GPS coordinates to the company and a personal contact.

A GPS module keeps reading location data in the background, and a microcontroller (we used an AT89C51, interfaced through a MAX232 level shifter) reads that data, formats it into a readable message, and hands it off to a GSM module to actually send the SMS over the phone network. An LCD and keypad handle the on-device status and input.

The report PDF in this repo covers the block diagram, why we picked each component, and the full source code that parses the GPS data and sends the alert.

## Tools Used

- Arduino IDE / Keil (for the AT89C51)
- AT commands for GSM/GPS communication
