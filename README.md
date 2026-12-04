# Iceco for Home Assistant

<p align="center">
  <img src="assets/iceco.png" alt="ICECO" width="120" />
</p>

Home Assistant integration for Iceco portable dual-zone Bluetooth refrigerators.

> Forked from [jeremyroe/HA-Iceco-Integration](https://github.com/jeremyroe/HA-Iceco-Integration)
> (MIT). This version reworks the BLE connection layer and adds support for the
> newer **`/S00/0L`** firmware (single unified status frame, different command
> map) found on the **VL PRO Dual Zone** and similar units. See [CREDITS.md](CREDITS.md).

<!-- ha-marketplace:exclude-start -->
# Installation

[![Open your Home Assistant instance and open a repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=theOrakle&repository=iceco&category=integration)

The button above opens this repository in your Home Assistant. On Home Assistant 2026.10 or older it opens HACS instead, if you have it installed.

## Marketplace (Home Assistant 2026.11 and newer)

Home Assistant 2026.11 replaced HACS with the built-in Marketplace. This integration is not in the Marketplace catalog, so you add it from its GitHub link first.

1. Go to **Settings** → **Marketplace**. The first time, accept the community-content warning (**I understand the risks and agree** → **Continue**).
2. Select **Add from link** in the upper-right corner.
3. Enter `theOrakle/iceco` under **GitHub link** and select **Add**. If you haven't connected GitHub yet, Home Assistant asks you to connect it first.
4. Open **Iceco** and select **Install**.
5. Check the version and select **Install** again.
6. Select **Restart Home Assistant**, then continue with [Configuration](#configuration).

Already installed through HACS? You don't need to do anything. Home Assistant moved it to the Marketplace when you updated to 2026.11, and it keeps receiving updates.

<details>
<summary>HACS (Home Assistant 2026.10 and older)</summary>

1. Open **HACS**.
2. Click the three-dot menu (⋮) in the top right corner and select **Custom repositories**.
3. Enter `https://github.com/theOrakle/iceco` under _Add custom repository URL_, select **Integration** as the _Type_, and click **Add**.
4. Close the _Custom repositories_ window.
5. Search for **Iceco**, open it, and click **Download**.
6. Restart Home Assistant, then continue with [Configuration](#configuration).

</details>

## Manual installation

1. Download or clone this repository.
2. Copy the **custom_components/iceco** folder into the **custom_components** folder of your Home Assistant configuration directory.
   - An easy way to do this is using the [Samba add-on](https://www.home-assistant.io/getting-started/configuration/#editing-configuration-via-sambawindows-networking), but feel free to do so however you want.
3. Restart Home Assistant, then continue with [Configuration](#configuration).

A manual install doesn't tell you when a new version is out, and you repeat these steps for every update. Installing through the Marketplace gives you an update entity, so new versions show up under **Settings** → **Updates**.
<!-- ha-marketplace:exclude-end -->

# Configuration

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=iceco)

There is a config flow for this integration. After installing the custom component:

1. Power the refrigerator on so it advertises over Bluetooth
2. Go to **Settings** → **Devices & services**
3. Home Assistant should auto-discover the fridge — click **Configure**, or click **+ Add integration** and search for **Iceco**
4. Confirm the discovered device (or enter its Bluetooth address manually)

Only one Bluetooth central can connect to the fridge at a time, so turn the **BLE Connection** switch off before using the Iceco phone app.

---

## Entities

| Section | Entity | Notes |
|---|---|---|
| Controls | **Left Zone**, **Right Zone** | `climate` — setpoint, on/off, and a derived `hvac_action` (Cooling / Idle / Off) |
| Controls | **Power** | display + compressor on/off |
| Configuration | **Mode** | ECO / MAX |
| Configuration | **Battery Protection** | Low / Medium / High low-voltage cut-off |
| Configuration | **Display Unit** | °C / °F shown on the fridge's own screen |
| Configuration | **BLE Connection** | turn off to release the fridge for the phone app |
| Sensors | **Low Battery** | supply voltage at/below the compressor cut-out for the active level |
| Sensors | **Power Loss Alarm** | fridge unreachable for the configured timeout |
| Sensors | **Left / Right Zone Temperature Alarm** | zone drifted from setpoint past the threshold for the configured duration |
| Diagnostic | **Battery Voltage** | with the protection level and cut-out / cut-in voltages as attributes |

## Compatibility

| Firmware | Status |
|---|---|
| `/S00/0L` unified frame — ICECO **VL PRO Dual Zone** (confirmed) | ✅ full support |
| APL35 `PRIMARY` / `SECONDARY` frames | 🟡 parsed via the original code path; command routing is not yet firmware-conditional |

## Protocol

Status frame on characteristic `FFF4`, roughly every 15–30 s:

```
/S00/0L/<zones>,<power>,<unit>,<L_cur>,<R_cur>,<L_set>,<R_set>,<battProt>,<voltage>,<mode>,<f10>,<f11>
```

Commands, written no-response to `FFF1` as `/S<id>/1/<value>\n`:

| id | function | values |
|----|----------|--------|
| `S01` | power | `001` on · `000` standby |
| `S03` | left setpoint | signed °C — `/S03/1/+04`, `/S03/1/-18` |
| `S04` | battery protection | `001` Low · `002` Medium · `003` High |
| `S05` | right setpoint | signed °C |
| `S06` | mode | `001` ECO · `002` MAX |
| `S07` | display unit | `001` °C · `002` °F |

Full field map and reverse-engineering notes: [PROTOCOL.md](PROTOCOL.md).

## Notes & limitations

- The panel lock has no known command or status field on `/S00/0L` and the Iceco
  app doesn't expose it — there is no lock entity.
- `f10` / `f11` in the status frame are unidentified (constant `0` / `000` so far).
- `iceco.send_command` is a debug service that writes an arbitrary string to
  `FFF1` — for further reverse-engineering only.

# Updating

New versions show up under **Settings** → **Updates**. Install the update and restart Home Assistant.

# Removing the integration

1. Go to **Settings** → **Devices & services**, open **Iceco**, click the three-dot menu (⋮) next to the entry and choose **Delete**. The Iceco fridge entry, its devices and its entities are removed.
2. Remove the integration's files:
   - **Marketplace:** Home Assistant asks _Also uninstall Iceco?_ right after the delete. Select **Uninstall**. If you chose **Keep**, go to **Settings** → **Marketplace**, open **Iceco**, click the three-dot menu (⋮) and choose **Uninstall**.
   - **HACS (Home Assistant 2026.10 and older):** open **HACS**, find **Iceco**, click the three-dot menu (⋮) and choose **Remove**.
   - **Manual install:** delete the **custom_components/iceco** folder.
3. Restart Home Assistant.
