# Customize Flap position name
It is possible to customize the Position value (all flap devices). This mean that instead of Inside/Outside,or any other translation provided in the field, the user can manually change these. With the OptionFlow within the integration the user can select the related device and modify the ´LOCATION_INSIDE´/´LOCATION_OUTSIDE´ fields. This will allow multiple devices to have different naming conventions

**Note** that this is an alternative solution to the [template example](https://github.com/FredrikM97/hass-surepetcare/wiki/Templates#custom-sensor-naming-for-pet-position)
## Example
This example assumes two flaps:

<img width="331" height="191" alt="Namnlöst diagram drawio (2)" src="https://github.com/user-attachments/assets/27cc0363-6adb-4736-90a1-fde52fc3b04f" />

---
In the optionflow the following setting is provided:

<img alt="image" src="https://github.com/user-attachments/assets/890e315f-50c0-4d5b-96e1-04ff64b412ed"  width="30%" />   

This change is then reflected in the sensor UI:

<img alt="image" src="https://github.com/user-attachments/assets/901b4c72-7870-4ebb-b56f-1c888855bd03"  width="30%" />

It is **important** to note that this feature can break if the user manually change the position of the pet. Therefore, there is a ´Manual Properties´ provided in the OptionFlow that is the default setting if `device_id` is missing. Otherwise it will show unknown status.
 
---

# Polling speed

Some users might want to configure the default polling speed from 300 seconds. In the OptionFlow this is possible to configure per device.
Be careful to reduce this number to much so you don't get blocked by the API. Respect the API and don't spam the servers with unnecessary requests if possible.

<img alt="image" src="https://github.com/user-attachments/assets/890e315f-50c0-4d5b-96e1-04ff64b412ed"  width="30%" />   
