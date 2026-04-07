# Install main branch
HACS ZIP releases cannot use branches, so manual installation is required; the manifest contains version and requirements.

## Installation

Change `BRANCH="main"` to your desired branch (`main`, `staging`, etc.), then run:

```bash
BRANCH="main"
curl -L -f -o /tmp/surepcha.zip "https://github.com/FredrikM97/hass-surepetcare/archive/refs/heads/$BRANCH.zip"
mkdir -p /tmp/surepcha-extract
unzip -q /tmp/surepcha.zip -d /tmp/surepcha-extract
mkdir -p config/custom_components
SOURCE=$(find /tmp/surepcha-extract -name surepcha -type d)
rm -rf config/custom_components/surepcha
cp -r "$SOURCE" config/custom_components/surepcha
rm -rf /tmp/surepcha.zip /tmp/surepcha-extract
```

## Next Steps

1. Restart Home Assistant
2. **Settings → Devices & Services → Create Automation**
3. Search for "Sure Petcare" and add the integration

## Verify

```bash
cat config/custom_components/surepcha/manifest.json
```
