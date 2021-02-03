The bodyharness features a CAN connection which is intended to be used with the vehicle's body or chassis CAN bus. Additionally, the hardware does offer a connection to panda's LIN transceiver (K-Line and L-Line, respectively) on port 3 (the 4-pin Molex). With these connections, the possibilities are numerous.

### bodyd:
bodyd: Runs 24/7 and keeps track of the supported car's body state. Regularly outputs a status packet that is available over msgq and the comma API.

### Presently supported cars and their features
- CIVIC_BOSCH: Door lock status, door ajar status, front door window status