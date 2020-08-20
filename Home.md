# Stomp Wiki

## Beaglebone AI Super Cape IO
* UART: RS-485
  * Hull: Leg Control
  * Turret: Leddar
* UART: TTL
  * Hull: Sbus
  * Turret: Sbus
* UART: TTL
  * Hull: RFD900x
  * Turret: Xbee (This requires an additional DIO for CTS?)
* UART: TTL
  * Hull: n/a
  * Turret: Slew Roboteq
* SPI: IMU (or I2C?)
* SPI: ADC (or I2C?)
  * Hull: Tank Pressure, Rail Pressure
  * Turret: Tank Pressure, Throw Pressure, Retract Pressure
* SPI?: CAN
  * Hull: Battery Manager
  * Turret: Battery Manager
* D1: SSR
  * Hull: Enable Valve
  * Turret: Enable Valve
* D1: SSR
  * Hull: n/a
  * Turret: Throw Pressure
* D1: SSR
  * Hull: n/a
  * Turret: Throw Vent (6 amps, huge inductor)
* D1: SSR
  * Hull: n/a
  * Turret: Retract Pressure
* D1: SSR
  * Hull: n/a
  * Turret: Retract Vent (6 amps, huge inductor)
* D1: SSR
  * Hull: n/a
  * Turret: Propane Ignitor (3 amps)
* D1: SSR
  * Hull: n/a
  * Turret: Propane Valve
* D1: SSR
  * Hull: n/a
  * Turret: Aux 1
* D1: SSR
  * Hull: n/a
  * Turret: Aux 2

