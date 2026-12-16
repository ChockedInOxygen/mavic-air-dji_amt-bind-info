# DJI Mavic Air (WM230) dji_amt — Unauthenticated Product SN / Binding Information Read and Write

## Summary
In dji_amt of DJI Mavic Air (WM230) firmware 01.00.0620, the normal-mode authorization table exposes product identity read and write commands to an unauthenticated sender on UDP/9003.

## Affected
- Product: DJI
- Model: Mavic Air (WM230)
- Firmware: 01.00.0620
- Component: dji_amt (`/system/bin/dji_amt`)
- Binary MD5: `e4831aed2323fe6a19d3e59c332c3caf`
- Entry point: UDP 9003 (sw_v2/DUML, cmd_set 0, command ids 0xE1/0x51/0x50)
- CWE: CWE-306, CWE-200

## Details
In normal mode the AMT authorization table exposes commands 225 (read serial number/nonce), 81 (read ProductBindInfo), and 80 (write). The handlers do not verify the caller. Reading returns the ProductSN and a 637-byte production binding JSON (GPS/IMU/sensor/flight-controller/TOF/gimbal serial numbers); a same-value write is accepted with resp_data 0.

## Impact
Pre-authentication disclosure of production identity data; the unauthenticated write path is accepted (same-value write verified; value-changing write was not tested).

## Notes
Only a same-value write was verified; changing identity values was not tested. A first run of the write sequence can time out; a retry succeeds.

## References
- https://github.com/ChockedInOxygen/mavic-air-dji_amt-bind-info
- CVE ID: pending
