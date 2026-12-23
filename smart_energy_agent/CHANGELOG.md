# Changelog

## Unreleased

- Heating curve: lowered until the most demanding quarter of the rooms has its valves open 80 % of the time (best for a heat pump); the advice shows each room's open share
- Heating curve advice: the table's shading also shows on every second row

## 1.0.6

- Heating curve advice: a room counts as too cold by the heat it missed with its valve open, airing ignored, past days judged anew; the curve is raised only when enough of a circuit's rooms are short; a room too cold on its own gets its own notice; short mostly on cold days asks for the slope
- Heating curve advice: judged anew also while SEA's own setback holds the circuit, so an advice of the old rule no longer stands after the update

## 1.0.5

- Energy flow: a wallbox drawing clearly more than its own cars shows a guest car with the rest

## 1.0.4

- Phone: fields and buttons are more compact; a button in a table row is as high as its fields

## 1.0.3

- Documentation lists the manual and the license information: every Python package SEA ships, with its license text

## 1.0.2

- Heating curve raise: a general message; under „Details“ a table of which room fell short on which day, with set and lowest temperature and the day's lowest outdoor temperature
- Wallbox phase switching: with low surplus SEA charges on one phase from 1.4 kW and switches back to three when the sun allows; set up as an entity or action

## 1.0.1

- No backup is written while no plant is set up, and a recovery skips backups of an empty plant
- Dialogs dim and blur the page behind them; a click beside no longer closes them, each has its own button to close

## 1.0.0

First public release.

- Day plan from PV forecast, tariff and consumption; the devices follow the plan
- PV surplus for battery, wallbox, immersion heater, heat pump and loads by priority
- Tariffs: fixed price, peak/off-peak or dynamic; charging and consumption moved to cheap hours
- Several batteries, each bank controlled on its own
- Wallbox: surplus charging, minimum state of charge, charging sessions with departure time
- Appliances start in the cheapest window before their deadline
- Heating: heating curve guided by the rooms, setpoint raise, setback for absence and holiday
- Hot water: circulation by draw times, never lowered below 40 °C
- Feed-in limit, negative exchange prices, §14a dimming
- History, savings and analyses
- Device in the Habitron integration; actions via HA services
- Stopping or updating the app hands back battery, surplus loads, surplus heating raises and the PV limit; appliances and charging cars run on
- After a restart a charging car charges on while its state of charge is not yet readable
