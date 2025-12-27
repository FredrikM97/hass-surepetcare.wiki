# Install Dev branch
HACS ZIP releases cannot use branches, so manual installation is required; the manifest contains version and requirements.

To install the dev branch of `FredrikM97/hass-surepetcare` in Home Assistant.
Download the zip.
```bash 
curl -L -o surepetcare-dev.zip https://github.com/FredrikM97/hass-surepetcare/archive/refs/heads/dev.zip
```

Extract the custom component folder 
```bash 
unzip surepetcare-dev.zip "hass-surepetcare-dev/custom_components/*" -d /tmp/surepetcare
```

Copy it to the config folder (overwrite if needed)
```bash
cp -r /tmp/surepetcare/hass-surepetcare-dev/custom_components/* /config/custom_components/
``` 
Restart Home Assistant. Verify installation 
```bash 
cat /config/custom_components/surepetcare/manifest.json
```