### Test specs for DeviceService.addDevice()
| Given | When | Then |
|----|---|---|
| Room 1 does not exist in system | A new device is added to room 1 | This should result in validation error with proper message  |
| Room 1 exists and no device exists in system | A new device is added to room 1 | Addition of device should be successful  |
| Room 1 exists and no device exists in system | A null device is added to room 1 | This should result in validation error with proper message |
| Room 1 exists and a device with name "bulb" exists in system for room 1 | A new device with name "fan" is inserted in room 1 | Addition of device should be successful |
| Room 1 exists and a device with name "bulb" exists in system for room 1 | A new device with name "bulb" is inserted in room 1 | This should result in validation error with proper message |
| Room 1 and 2 exist and a device with name "bulb" exists in system for room 1 | A new device with name "bulb" is inserted in room 2 | Addition of device should be successful |

### Test specs for DeviceService.getDevice()
| Given | When | Then |
| --- | --- | --- |
| Room 1 exists in System | Device with name "bulb" is returned | Device should be returned successfully |
| Room 1 exists in System | Device with name "bulb" doesn't exists | Device should not be returned |
| Room 1 doesn't exist in System | Device with name "bulb" is returned | Device should not be returned |
| Room 1 exists in System | Device with name "bulb" from Room 2 is returned | Device should not be returned |