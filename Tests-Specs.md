### Test specs for DeviceService.addDevice()
| Given | When | Then |
|----|---|---|
| Room 1 does not exist in system | A new device is added to room 1 | This should result in validation error with proper message  |
| Room 1 exists and no device exists in system | A new device is added to room 1 | Addition of device should be successful  |
| Room 1 exists and no device exists in system | A null device is added to room 1 | This should result in validation error with proper message |
| Room 1 exists and a device with name "bulb" exists in system for room 1 | A new device with name "fan" is inserted in room 1 | Addition of device should be successful |
| Room 1 exists and a device with name "bulb" exists in system for room 1 | A new device with name "bulb" is inserted in room 1 | This should result in validation error with proper message |
| Room 1 and 2 exist and a device with name "bulb" exists in system for room 1 | A new device with name "bulb" is inserted in room 2 | Addition of device should be successful |

### Test specs for DeviceService.updateDevice()
| Given | When | Then |
|---|---|---|
| Room 1 exists and a device with name "bulb" with Id 1 exists |  |  |


### Test specs for RoomService.addRoom()
| Given | When | Then |
|----|---|---|
| Room 'hall' doesn't exists | Room 'hall' is added  | Addition of room should be successful |
| Room 'hall' exists | Room 'hall' is added | Addition of room should be unsuccessful |
| Any room exists | **null** Room is added | Addition of no room should be unsuccessful |
| Any room exists | Room with **empty("")** room name is added | Addition of room should be unsuccessful |

### Test Specs for RoomService.getRoom()
| Given | When | Then |
| --- | --- | --- |
| Room 'hall' with id 1 is present | Room 'hall' with id 1 is retrieved | Room 'hall' with id 1 should be returned |
| Room 'hall' with id 1 is present| Room 'bedroom' with id 2 is retrieved | No room should be returned |


### Test Specs for RoomService.updateRoom()
| Given | When | Then |
| --- | --- | --- |
| When Room with id 1 and name *hall* is present and no room with name *kitchen* is present | Room name is changed to *kitchen* | Updation is successful |
| When Room with id 1 and name *hall* is present and room with id 2 and name *kitchen* is present | Room with id 1 is renamed to *kitchen* | Updation has failed |
| When Room with id 1 and name *hall* is present and room with id 2 and name *kitchen* is present | Room with id 1 is renamed to *kitchen* | Updation has failed |


### Test Specs for RoomService.deleteRoom()
| Given | When | Then |
| --- | --- | --- |
| When Room with id 1 and name *hall* is present | Room with id 1 is deleted | Deletion is Successful |
| When Room with id 3 and name *hall* is absent | Room with id 3 is deleted | Deletion is unsuccessful |