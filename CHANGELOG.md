# Changelog

## 1.4.3

- Remove the duplicate brand logo so Home Assistant uses the existing icon.

## 1.4.2

- Include the proven local fan read-back confirmation and retry behavior: keep a request pending until confirmed and stop after three unconfirmed writes.
- Make the fan switch unavailable and reject commands when controller telemetry is unavailable.
- Preserve the safe settings initialization from 1.4.1 and existing integrated temperature predictions.
- Add regression coverage for confirmed, unconfirmed and failed fan writes, including preservation of unrelated device settings.

## 1.4.1

- Require complete settings reads before sending device changes; reconnect on failed initialization.
- Preserve pending changes across initialization failures and failed fan writes.
- Reset settings buffers on each connection and reject incomplete settings frames.
- Move routine BLE frames and successful operations to debug logging.

## 1.4.0

- Move grill and meat-probe trend calculation into the integration.
- Create heating-rate and target-ETA sensors automatically.
- Add English, German and Hungarian names for the prediction entities.
- Add one-click HACS and alarm-blueprint buttons to the README.
- Remove the prediction package from the normal installation flow.

## 1.3.0-community.1

- Preserve requested probe alarm temperatures until the controller confirms
  them, retrying a mismatched write up to three times.
- Requeue pending grill and probe values after a BLE write error.
- Mark disconnected and unplugged temperature sensors unavailable instead of
  publishing zeroes.
- Add the predictive Kamado dashboard and helper package.
- Add a reusable repeating iOS critical-alarm blueprint.
- Add protocol regression tests and English installation documentation.
