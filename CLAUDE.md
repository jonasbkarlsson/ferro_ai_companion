# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Home Assistant custom integration (`ferro_ai_companion`) for HACS. It observes and overrides the operating mode of Ferro AI / Ferroamp EnergyHub by manipulating the `ferroamp_operation_settings` integration and reading `ferroamp` MQTT sensors. Requires Home Assistant 2024.12+; CI runs on Python 3.13 with HA 2025.9.4.

Only `custom_components/ferro_ai_companion/` is tracked source (other directories under `custom_components/` are gitignored local dependencies). `tests/` is the active test suite; `tests_old/` is legacy and is not collected.

## Commands

```bash
# Install dev/test dependencies (or run bash scripts/setup in devcontainer)
pip install -r requirements_dev.txt -r requirements_test.txt

# Run all tests
python3 -m pytest tests

# Run one test file / one test
python3 -m pytest tests/test_coordinator_target.py
python3 -m pytest tests/test_coordinator_target.py -k test_coordinator_target

# Coverage
python3 -m pytest --cov-report term-missing --cov=custom_components.ferro_ai_companion tests

# Format (CI runs black)
black .

# Test against all supported Home Assistant versions (installs packages)
bash scripts/pytest_all_ha_versions_python313

# Run a local Home Assistant instance with this integration
scripts/develop
```

CI test command: `pytest -qq --timeout=45 --durations=10 -n auto --asyncio-mode=auto --cov-report=term --cov custom_components.ferro_ai_companion tests`.

## Architecture

- **Entry lifecycle** ([__init__.py](custom_components/ferro_ai_companion/__init__.py)): one `FerroAICompanionCoordinator` per config entry, stored at `hass.data[DOMAIN][entry.entry_id]`. Setup validates solar inputs (raises `ConfigEntryNotReady` if unavailable), forwards platforms, and registers an options/update listener that reloads under a global lock. Config entries are version 2; v1 migration adds the capacity-tariff option.
- **Coordinator** ([coordinator.py](custom_components/ferro_ai_companion/coordinator.py)): not a `DataUpdateCoordinator`; it is event/schedule driven.
  - `update_initial` (10 s after setup) restores learned peak targets from HA `Store` (`ferro_ai_companion.coordinator`) and runs a quarterly update.
  - `update_quarterly` (at a randomized offset around minutes 4/19/34/49) fetches operation settings, learns peak targets, applies avoid-selling logic, updates overrides, refreshes mode sensors, and persists changed targets.
  - `update_every_five_minutes` updates `current_peak_shaving_target` from the primary/secondary targets depending on tariff and `is_nighttime()` (fixed 22:00–06:00 local time), then handles solar EV charging.
  - `handle_events`/`generate_event` process UI entity changes; `add_sensor` wires platform sensor objects back into the coordinator.
- **Operation settings bridge** ([helpers/operation_settings.py](custom_components/ferro_ai_companion/helpers/operation_settings.py)): central to control. It discovers sibling entities by `original_name` on the device of the configured settings entity ("Get data", "Update", "Discharge threshold", "Charge threshold", "Upper reference"). It presses buttons and reads number states to learn Ferro AI's thresholds, and determines the mode solely from discharge/charge thresholds:
  - discharge > 4 and charge 0–3 → `peak_charge`
  - discharge > 4 and charge > 4 → `buy`
  - discharge > 4 and charge < 0 → `peak_sell`
  - both < 0 → `sell`
  - otherwise → `self`
  Overrides write thresholds with `OVERRIDE_OFFSET` (+1 W) so values written by this integration can be distinguished from Ferro AI's; while an override is active, changed threshold values are treated as Ferro AI's new originals and re-overridden. `stop_override` restores the original thresholds. `BUY_POWER_OFFSET` is -200 W. Threshold writes are paced to at most once per 10 s.
- **Peak target learning**: `update_peak_shaving_targets` derives primary/secondary targets from the original discharge threshold using tolerance heuristics (a 40% band, plus a square-root upper limit for day/night tariffs). Values persist in the HA store.
- **Entities** ([sensor.py](custom_components/ferro_ai_companion/sensor.py), [select.py](custom_components/ferro_ai_companion/select.py), [switch.py](custom_components/ferro_ai_companion/switch.py), [number.py](custom_components/ferro_ai_companion/number.py), [entity.py](custom_components/ferro_ai_companion/entity.py)): entity IDs are explicitly `domain.ferro_ai_companion_<key>` using keys in [const.py](custom_components/ferro_ai_companion/const.py). Entities restore state; select/switch/number actions push internal events into the coordinator rather than calling Ferroamp directly.
- **Config flow** ([config_flow.py](custom_components/ferro_ai_companion/config_flow.py), [helpers/config_flow.py](custom_components/ferro_ai_companion/helpers/config_flow.py)): UI setup and options; entity discovery is based on the source platform (`ferroamp_operation_settings`, `ferroamp`, `forecast_solar`, `volkswagen_we_connect_id`). `get_parameter` in [helpers/general.py](custom_components/ferro_ai_companion/helpers/general.py) gives options precedence over config-entry data.

## Important details

- Solar EV charging (`helpers/solar_ev_charging.py`, `CONF_SOLAR_EV_CHARGING_ENABLED`) is unfinished: both config/options flows force the flag to `False` with a TODO, and charging start logic contains TODOs. Treat it as experimental/disabled.
- Entity lookup relies on `original_name` values from `ferroamp_operation_settings`; avoid hardcoding generated entity IDs there.
- External effects happen through Home Assistant service calls (`button.press`, `number.set_value`) and 4–5 s sleeps in `fetch_all_data`; tests normally mock or skip these rather than calling real services.
- Tests use `pytest-homeassistant-custom-component` with `asyncio_mode = "auto"`. [tests/conftest.py](tests/conftest.py) autouse-patches initial update, threshold pacing, initialization checks, and solar data fetching, and provides `bypass_validate_input`, `bypass_validate_step_user`, `skip_service_calls`, `set_cet_timezone`, and operation-settings mock factories. Check these patches before assuming a scheduled path runs in a test.
