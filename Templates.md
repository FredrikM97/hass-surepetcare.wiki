
# Custom sensor naming for pet position
An alternative solution for the position sensor. This allow you to manually define alternative name for inside/outside of pet flap and easier support what is considered inside/outside when user manually change the position.

This can be added in the state in helper -> template -> sensor. If you map device to the pet this will also show up as a real entity to the device.
```
{# Config - Affected device #} 
{% set entity = states.sensor.maui_position%}
{# Config - Area configuration #} 
{% set area_map = {
  '472721': {'inside': area_name('living_room'), 'outside': area_name('garden')},
  '123456': {'inside': area_name('garden'), 'outside': area_name('backyard')}
} %}
{# Config - Manual position if device_id is missing #} 
{% set manual_map = {
  'inside': area_name('living_room'),
  'outside': area_name('garden')
} %}

{# Fetch data from sensors #} 
{% if entity is not none %}
  {% set device_id = entity.attributes.device %}
  {% set where = entity.state %}
  {{ area_map[device_id][where] if device_id in area_map else manual_map[where] if where in manual_map else 'unknown' }}
{% else %}
  unknown
{% endif %}
```
There is a few things that need to be changed.

Affected device which defines the name of the sensor to fetch data from.
Area configuration which is mapped from device_id to inside/outside.
Manual Position which define if device_id is missing then we default to these.

# Pet feeding total
The feeding is the current amount that have pet have eaten. However it is possible to template the total amount with a utility helper.

The configuration can look like:

<img width="488" height="868" alt="image" src="https://github.com/user-attachments/assets/bb3fc395-a610-4542-b960-5cf6e17ba269" />

Ignore tariffs. Then save and this will show up on the pet device and provide daily feeding reports and reset the total amount at midnight.

# Catch live events
In release v2.2.4 timeline events is added. This allow to track pet events. To get an idea of the events this automation can be used.

```
alias: Track SurePetCare Events
description: Log all events from surepcha_events
triggers:
  - trigger: event
    event_type: surepcha_timeline_event
actions:
  - action: logbook.log
    data:
      name: SurePetCare Event
      message: |
        {{ trigger.event.data }}
mode: queued

``` 
