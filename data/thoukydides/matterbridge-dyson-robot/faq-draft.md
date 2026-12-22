# Frequently Asked Questions (FAQ)

<!-- TOC-START -->
- **[Unsupported Dyson Devices and Features](#unsupported-dyson-devices-and-features)**
  - [Why does the plugin fail to start with an `Unexpected structure of Dyson cloud API response` error?](#why-does-the-plugin-fail-to-start-with-an-unexpected-structure-of-dyson-cloud-api-response-error)
  - [What information should I collect to enable support for a new Dyson model or missing features?](#what-information-should-i-collect-to-enable-support-for-a-new-dyson-model-or-missing-features)
  - [Where is the `libdyson` configuration file located?](#where-is-the-libdyson-configuration-file-located)
  - [Why are Dyson error codes and the sleep timer not visible in my Matter controller?](#why-are-dyson-error-codes-and-the-sleep-timer-not-visible-in-my-matter-controller)
  - [Why isn't my Dyson Solarcycle Morph desk light supported?](#why-isnt-my-dyson-solarcycle-morph-desk-light-supported)
  - **[Dyson Spot+Scrub Ai and R1/R2/R3 Nurovi Support](#dyson-spotscrub-ai-and-r1r2r3-nurovi-support)**
    - [Why does the Dyson Spot+Scrub Ai or R1/R2/R3 Nurovi status take time to update?](#why-does-the-dyson-spotscrub-ai-or-r1r2r3-nurovi-status-take-time-to-update)
    - [Why does `opendyson listen` fail to show status messages for robot vacuums?](#why-does-opendyson-listen-fail-to-show-status-messages-for-robot-vacuums)
    - [Why does selecting `Mop` or `Vacuum and Mop` fail for whole-home cleans or ignore per-zone settings?](#why-does-selecting-mop-or-vacuum-and-mop-fail-for-whole-home-cleans-or-ignore-per-zone-settings)
    - [Why is the `Vacuum then mop` clean mode not supported for Dyson robot mops?](#why-is-the-vacuum-then-mop-clean-mode-not-supported-for-dyson-robot-mops)
- **[Matterbridge](#matterbridge)**
  - [Why does `matterbridge-dyson-robot` report an older version in logs after an update?](#why-does-matterbridge-dyson-robot-report-an-older-version-in-logs-after-an-update)
- **[Appliance Discovery and Filtering](#appliance-discovery-and-filtering)**
  - [Why does the plugin still log details for appliances I have blacklisted?](#why-does-the-plugin-still-log-details-for-appliances-i-have-blacklisted)
  - [Why does Apple Home show `Updating` for my Dyson robot vacuum?](#why-does-apple-home-show-updating-for-my-dyson-robot-vacuum)
- **[Apple Home and HomeKit Mapping](#apple-home-and-homekit-mapping)**
  - [Why does the `Composed Air Purifier` option cause issues in Apple Home?](#why-does-the-composed-air-purifier-option-cause-issues-in-apple-home)
  - [Why are there no individual switches for rooms or granular cleaning settings?](#why-are-there-no-individual-switches-for-rooms-or-granular-cleaning-settings)
  - [Why does selecting rooms in Apple Home immediately start cleaning?](#why-does-selecting-rooms-in-apple-home-immediately-start-cleaning)
- **[Diagnostic Logging](#diagnostic-logging)**
  - [How can I capture comprehensive diagnostic logs for troubleshooting?](#how-can-i-capture-comprehensive-diagnostic-logs-for-troubleshooting)
<!-- TOC-END -->

## Unsupported Dyson Devices and Features

#### Why does the plugin fail to start with an `Unexpected structure of Dyson cloud API response` error?

<!-- INCLUDES: issue-17-fe91 issue-50-11d5 issue-52-3d3f -->
The `Unexpected structure of Dyson cloud API response` error occurs because the plugin performs strict schema validation on all data received from the MyDyson cloud API (such as the `/v3/manifest`) and MQTT payloads. This is a deliberate design choice to ensure that any changes to the API or new hardware capabilities are identified and correctly implemented rather than silently ignored.

This error frequently occurs with newer models, regional variants, or firmware updates are released. Support for these models is often developed without direct access to physical devices.

Because the plugin validates the structure of the entire device manifest during startup, an unrecognised value for even a single device will prevent the plugin from loading and exposing any appliances to Matter. To resolve this:
1. Ensure you are running the latest version of the plugin.
2. Enable detailed diagnostic logging in your configuration, ensuring `wildcardTopic` and `debug` are set to `true`, and adding `Log API Bodies`, `Log MQTT Payloads as JSON`, and `Log Debug as Info` to the `debugFeatures` array.
3. Record an entire operational cycle: for a robot vacuum confirm the plugin establishes an MQTT connection, start a full clean, allow the robot to return to its dock autonomously, and allow all dock maintenance routines (such as self-cleaning or drying) to finish completely.
4. Provide the logs in a GitHub issue so the missing capabilities and MQTT structures can be correctly mapped.

#### What information should I collect to enable support for a new Dyson model or missing features?

<!-- INCLUDES: issue-13-4541 issue-16-b67c -->
The information required depends on the device type and the specific feature being requested:

1. **General MQTT Data (Purifiers and basic Robot state)**: Use the `opendyson` tool to capture a log whilst exercising the device's functionality. Install it via `go install github.com/libdyson-wg/opendyson`, then use `opendyson login`, `opendyson devices`, and `opendyson listen SERIALNUMBER` to collect data. Dyson robots use an MQTT status topic that is unsupported by `opendyson`; plugin debug logs are also required to capture this.

2. **Advanced Robot Features (Maps and Zone Cleaning)**: Dyson robots perform many operations via HTTPS rather than MQTT. Use a tool like Proxyman to capture traffic from the MyDyson app for the host `appapi.cp.dyson.com`. Perform tasks like zone cleaning and viewing maps, then share the `.proxymanlogv2` file.

3. **Plugin Debug Logs**: If a device is already recognised but missing telemetry, enable `debug` and `wildcardTopic` in your configuration, and add `Log API Bodies`, `Log MQTT Payloads as JSON`, and `Log Debug as Info` to the `debugFeatures` array. Record an entire operational cycle from start to finish, including autonomous return to dock and any maintenance routines (e.g. mop washing or drying). Providing an accompanying timeline of observed robot activity alongside the output helps map behaviour accurately. Inspect logs prior to sharing to ensure all private identifiers remain protected.

#### Where is the `libdyson` configuration file located?

When performing manual token retrieval or troubleshooting authentication using tools like `opendyson`, you may need to access the `libdyson` configuration file. This file, named `config.yml`, contains the credentials required for the plugin to communicate with Dyson's cloud services.

The location of this file is determined by the capture tools following standard platform-specific conventions for application data:
- **Linux**: `~/.config/libdyson/config.yml` 
- **macOS**: `~/Library/Application Support/libdyson/config.yml` 

Note that these paths are relative to the user's home directory.

#### Why are Dyson error codes and the sleep timer not visible in my Matter controller?

<!-- INCLUDES: issue-1-4ad6 issue-2-e183 -->
Dyson appliances report internal status, specific fault codes (such as `51C2`, `ercd`, or `iuh3`), and sleep timer data (`sltm`) via MQTT. While the plugin identifies and parses these values for diagnostics and logging, they are not surfaced as interactive controls or alerts in Matter controllers (such as the Apple Home app).

This is primarily due to limitations in the Matter specification, which does not currently provide standardised clusters or attributes for reporting detailed hardware diagnostics or sleep timers for the Air Purifier device category. For detailed maintenance alerts or troubleshooting specific hardware errors, you should refer to the MyDyson app or the device's physical display.

#### Why isn't my Dyson Solarcycle Morph desk light supported?

<!-- INCLUDES: issue-19-1b2e -->
The Dyson Solarcycle Morph desk light (model `CD06`) and similar lighting products are Bluetooth-only devices, indicated by the `connectionCategory: 'lecOnly'` field in the MyDyson API manifest. For an appliance to be bridged to Matter via this plugin, it must be reachable via Wi-Fi (`wifiOnly` or `lecAndWifi`).

While the MyDyson API includes MQTT configuration for these models, testing has confirmed that no control traffic or state updates are actually transmitted via Dyson's cloud gateway for BLE-only devices. Without a local network interface or a functional cloud MQTT proxy, there is no technical pathway for the plugin to control the device. The plugin identifies these devices and gracefully ignores them to ensure they do not interfere with the operation of supported Wi-Fi-enabled appliances.

#### 🚧 Why do unrecognised `GET /v3/manifest` capabilities block startup instead of logging a warning? 🚧

<!-- INCLUDES: issue-56-ed09 -->
The plugin intentionally performs strict runtime validation on responses from the MyDyson API (such as `GET /v3/manifest`) and stops startup if it encounters an unrecognised enum value (for example, `is not a valid enum value` for `DysonManifestCapability`) following a Dyson firmware update or when connecting a newly released appliance.

Although extra object properties are logged as warnings, the maintainer has chosen to keep unrecognised enum and field values as fatal validation errors for two reasons:

- **Type safety and static analysis**: Runtime validation uses `ts-interface-checker` to enforce uniform strictness on expected fields. Requiring enum values to match the defined types allows TypeScript and ESLint to verify that every value passing runtime checks is explicitly handled by the plugin.
- **Surfacing protocol changes**: Because the maintainer only has direct access to a small set of Dyson appliances, strict validation errors ensure that new capabilities introduced by product launches or firmware updates are noticed and reported. If mismatches only emitted warnings, undocumented API changes would be reported much less frequently.

If you encounter a `GET /v3/manifest` validation error for an unrecognised capability:

1. Check whether a newer version of the plugin has already been released to support the capability, and update if available.
2. If you are already running the latest version, open an issue on the project's GitHub repository with the validation error from the log and your appliance model and firmware version so the new capability can be added.

### Dyson Spot+Scrub Ai and R1/R2/R3 Nurovi Support

#### Why does the Dyson Spot+Scrub Ai or R1/R2/R3 Nurovi status take time to update?

Unlike most other Dyson appliances, the RB05 and RB07 robot vacuums do not automatically publish changes to their status as MQTT messages. While they publish regular position data during active cleaning, a full status update (including battery levels and cleaning progress) is only provided when the robot is specifically polled using an MQTT `REQUEST-CURRENT-STATE` command. The plugin publishes this command every 30 seconds (which is believed to match the behaviour of the official MyDyson app) to poll for the current status, so changes may take that much longer to propagate to Matter.

#### Why does `opendyson listen` fail to show status messages for robot vacuums?

The `opendyson` tool by default subscribes to MQTT topics used by air treatment devices such as `<model>/<serial>/status/current` and `<model>/<serial>/status/fault`. However, robot vacuums instead publish their status to the more general `<model>/<serial>/status` topic, with RB05 and later models additionally using `<model>/<serial>/status/jdm`. This mismatch in expected MQTT topics means `opendyson` will not receive any status messages, making it appear as if the device is not publishing.

#### Why does selecting `Mop` or `Vacuum and Mop` fail for whole-home cleans or ignore per-zone settings?

<!-- INCLUDES: issue-51-b34b -->
There are two distinct behaviours regarding mopping and RVC Clean Mode depending on the type of cleaning being performed:

1. **Global Clean**: Selecting `Mop` or `Vacuum and Mop` for a global clean on models such as the Spot+Scrub Ai or R2/R3 Nurovi currently results in a `Global clean mopping is not implemented` error. Unlike previous generation devices, the MyDyson app does not appear to use global cleans with mopping-capable robots, instead initiating a zone clean of all mapped zones. It is unknown whether the robots support a global clean, so this cannot be implemented until the MQTT commands are captured and reverse-engineered.

2. **Zone Clean**: For room-selected cleans, the plugin deliberately preserves the per-zone options saved in the MyDyson app rather than applying the global Matter RVC Clean Mode. This design decision reflects three constraints:

- **Matter specification limitations**: Matter has no mechanism for configuring per-zone options beyond selecting zones. Dyson appliances store granular per-room settings (clean type, suction level, water hydration level, `1x` or `2x` vacuum/mop repetitions, and UV light activation) that have no Matter equivalent, and Matter defines no standard RVC Clean Mode tags for water levels or repetitions.
- **Surface protection**: Overriding saved map settings with a global Matter RVC Clean Mode risks running inappropriate routines on sensitive surfaces, such as wet mopping carpeted areas configured as vacuum-only, or overwriting per-room suction levels.
- **Complexity of modes**: Exposing mop settings as RVC Clean Mode values would require proprietary tags unsupported by Apple Home and cause a combinatorial explosion of options. Apple Home only supports standard Mode Tags and flattens the list rather than showing defined Clean Modes.

Configure each room's clean type, suction power, water level, and repetitions in the MyDyson app; Matter-initiated zone cleans will use those saved preferences.

#### Why is the `Vacuum then mop` clean mode not supported for Dyson robot mops?

<!-- INCLUDES: issue-51-9780 -->
Although the MyDyson app offers both simultaneous **Vacuum and Wash** and sequential **Vacuum then Wash** modes for mop-equipped models (such as the Dyson R2 Nurovi), the plugin does not utilise the Matter `Vacuum then Mop` RVC Clean Mode Tag:

- **Status indication only**: The `Mop` RVC Clean Mode Tag is not used to initiate a clean using the mop, but only to indicate the robot's current activity.
- **Identical device telemetry**: Dyson robot `CURRENT-STATE` MQTT messages only report `NONE`, `MOPPING`, `VACUUMING`, and `VACUUMING_AND_MOPPING`—using `VACUUMING_AND_MOPPING` for both simultaneous and sequential operations—and `/status/jdm` messages do not appear to distinguish between them either. Because the plugin cannot detect sequential mode from status updates, it could never report `Vacuum then mop` as the active state.
- **Apple Home interpretation**: The Apple Home app only treats `Vacuum` and `Mop` Mode Tags (and the `Vacuum` plus `Mop` combination) as primary RVC Clean Modes displayed prominently under the Play button used to initiate a clean. The `Vacuum then Mop` Mode Tag is treated like intensity settings (such as `Quick`, `Min`, and `Max`) as a secondary mode in the menu accessed via the icon in the bottom-left corner of the tile. The Home app flattens the list of all Mode Tags, allowing only one to be selected at a time, which conflicts with vacuum power mode selection.

To use sequential vacuuming and mopping, select **Vacuum then Wash** per room in the MyDyson app; during operation, the plugin reports the active state as Vacuum and Mop.

#### 🚧 Why does the plugin ignore the Matter Clean Mode for zone cleans, or fail to start a mopping clean? 🚧

<!-- INCLUDES: issue-53-a1f8 -->
When cleaning selected rooms (zone cleans), the plugin deliberately ignores the Matter Clean Mode setting and instead uses the per-zone cleaning options already configured in the MyDyson app.

This design choice exists for two main reasons:

- **No Matter equivalent for per-zone settings:** Matter provides no mechanism to configure cleaning options on a per-room basis, and the MyDyson app includes settings such as water level, vacuum and mop repetitions, and UV enablement that have no Matter counterpart.
- **Preventing unintended overrides:** Overriding per-room configurations with a global Matter Clean Mode could cause undesirable behaviour, such as inadvertently enabling mopping on carpeted rooms or overwriting custom suction power levels.

For **global cleans**, mopping is not currently supported and selecting a mopping Clean Mode will return a `Global clean mopping is not implemented` error. Furthermore, on models such as the Dyson R2 Nurovi (`RB07`), the MyDyson app has no global clean mode at all—every clean is room-based using per-room preferences. As a result, the mopping Clean Modes (`Mop` and `Vacuum and Mop`) are only used to reflect the robot's current cleaning activity rather than to control how a clean starts.

#### 🚧 Why are "Vacuum then mop", water levels, and pass repetitions not exposed in Matter or Apple Home? 🚧

<!-- INCLUDES: issue-53-dc4c -->
Several mopping options available in the MyDyson app for robots such as the Dyson R2 Nurovi (`RB07`) are deliberately omitted from the Matter RVC Clean Mode cluster:

- **"Vacuum then mop":** The robot's `CURRENT-STATE` telemetry only reports `NONE`, `MOPPING`, `VACUUMING`, and `VACUUMING_AND_MOPPING`, using `VACUUMING_AND_MOPPING` for both simultaneous and sequential vacuum-then-mop cleans (and `/status/jdm` does not appear to distinguish them either). Because the plugin only uses mopping Clean Modes to report current activity and does not modify per-zone cleaning configurations, it would never report "Vacuum then mop". Additionally, Apple Home treats the Matter `VacuumThenMop` Mode Tag as a modifier in the bottom-left power-level menu rather than placing it under the Play button alongside `Mop` and `Vacuum+Mop`.
- **Water levels and repetitions (1x/2x):** Matter does not define standard tags for hydration levels or cleaning pass counts. Exposing them as separate RVC Clean Mode entries would require proprietary tags unsupported by Apple Home and would cause a combinatorial explosion of modes.

## Matterbridge

#### Why does `matterbridge-dyson-robot` report an older version in logs after an update?

<!-- INCLUDES: issue-16-09f2 -->
Matterbridge might report that a plugin is up to date, but the plugin's own log entry during startup may show an older version number. This discrepancy occurs if Matterbridge is restarted before a plugin update has fully completed its installation or if the system is referencing a cached version of the plugin.

To ensure you are running the latest version:

1. Allow sufficient time for the update to fully install before restarting Matterbridge.
2. Check the version number reported in the log with a `[Dyson Robot]` prefix during startup; this is the definitive version of the plugin instance currently running.
3. If the issue persists, uninstall and then reinstall the `matterbridge-dyson-robot` plugin to clear any cached files or lingering older files.

## Appliance Discovery and Filtering

#### Why does the plugin still log details for appliances I have blacklisted?

<!-- INCLUDES: issue-13-160a -->
It is expected behaviour to see all appliances linked to your MyDyson account mentioned in the startup logs. The plugin must first query the Dyson cloud API to retrieve a full manifest of all devices to determine their models and communication requirements.

The `entityBlackList` and `entityWhiteList` filters are applied after this initial discovery phase, just before the plugin registers devices as Matter endpoints. Consequently, even devices excluded from being bridged will appear during the initialisation and account-authorisation logs.

#### Why does Apple Home show `Updating` for my Dyson robot vacuum?

<!-- INCLUDES: issue-32-d8b6 -->
The `Updating...` status in Apple Home typically occurs when the Matter subscription between the Apple Home hub and Matterbridge is cancelled or fails to sustain an idle connection. This is an underlying protocol and connection management behaviour handled entirely by `matter.js` and the Matter controller, rather than the Dyson plugin.

Robot vacuums (RVCs) are frequently idle for long periods and generate very few status updates compared to other appliances (such as air purifiers, which continuously stream environmental data). In certain network environments or controller firmware versions, this lack of activity can lead the Home hub to cancel the subscription, which is not subsequently recovered.

To address this behaviour:
1. Check your log files for `Subscription cancelled by peer` or `Subscription canceled by peer, re-announce` messages. This confirms the issue is at the Matter layer rather than the plugin communication with the Dyson vacuum.
2. Ensure that Matterbridge, Node.js, and your Apple Home hubs (Apple TV or HomePod) are updated to their latest software versions.
3. If the issue persists, seek support via the [Matterbridge Discord](https://discord.gg/QX58CDe6hd) server, or open an issue on the [Matterbridge](https://github.com/Luligu/matterbridge/issues/new/choose) or [matter.js](https://github.com/matter-js/matter.js/issues) GitHub repositories, as the resolution lies within the Matter implementation layer.

## Apple Home and HomeKit Mapping

#### Why does the `Composed Air Purifier` option cause issues in Apple Home?

<!-- INCLUDES: issue-35-8df4 -->
The Apple Home app only supports simple Matter devices correctly. When multiple devices are composed into a single bridged device, or subset device types are included, the Home app exhibits multiple issues:
* The device icon can be for any of the composed or subset device types, instead of selecting the most relevant (the first recognised device type on the parent endpoint), e.g. an **Air Purifier** device may be randomly shown as a **Fan Device** or **Air Quality Sensor** instead.
* Controls may be duplicated in the user interface if they can correspond to multiple overlapping device types, e.g. two fan speed sliders are shown if a device describes itself as both an **Air Purifier** and a **Fan** device.
* Functionality is often reduced, e.g. an **Air Purifier** incorporating an **Air Quality** device results in the *Auto* mode, fan oscillation controls, and all sensor measurements, being hidden.

If Apple Home is your primary Matter ecosystem, it is recommended to avoid the `Composed Air Purifier` configuration. By default, the plugin exposes the appliance as individual accessory endpoints (such as separate fan, air quality, temperature, and humidity sensors), which ensures all controls and sensor readings are displayed reliably in the Home app.

#### Why are there no individual switches for rooms or granular cleaning settings?

<!-- INCLUDES: issue-46-9197 issue-50-788a -->
The plugin does not provide dedicated virtual switch accessories for individual rooms, nor does it expose granular settings such as mop hydration levels, water flow, or cleaning repetitions. This is due to architectural constraints in the Matter specification and controller implementations:

* **Service Area Cluster**: Matter natively supports area selection through the Robotic Vacuum Cleaner (RVC) `Service Area` cluster. Creating artificial switches would conflict with this data model and add unnecessary complexity.
* **Matter specification limitations**: The current Matter RVC specification does not provide standard attributes for appliance-specific mechanics like water pump rates, mop hydration levels, or repetition counts. It also lacks a mechanism to pass zone-specific operational settings (such as differing suction or hydration levels per room) within a single cleaning command.
* **Combinatorial explosion of Clean Modes**: Grouping every combination of suction mode, water level, and repeat pass into discrete Matter Clean Modes would create an excessively large list. Furthermore, Apple Home does not display custom mode labels, making such a list effectively unusable.

To automate or voice-control specific rooms in Apple Home, use **Scenes**:

1. Create a new Scene in the Apple Home app.
2. Add the Dyson robot to the Scene.
3. Configure the robot's state to be **Cleaning** and select the specific rooms under **Service Areas**.
4. Trigger this Scene via Siri (e.g. 'Siri, clean the kitchen') or through automations.

The robot will apply the per-room cleaning rules (suction intensity, water flow, etc.) already configured within the MyDyson app for those areas.

#### Why does selecting rooms in Apple Home immediately start cleaning?

<!-- INCLUDES: issue-51-dee4 -->
Selecting rooms or zones and confirming the selection in Apple Home starts cleaning immediately by design, rather than waiting for an explicit start or play command.

This behaviour is intentional for several reasons:

- **Matter specification compliance**: Section 1.17.7.1 (`SelectAreas` Command) of the Matter Application Cluster Specification specifies that a device may begin operating immediately or wait for a command, defining this behaviour as manufacturer-specific.
- **Protection of per-room settings**: Dyson robots store individual cleaning preferences per room or zone configured within the MyDyson app (such as preventing mopping on carpeted areas). When initiating a room clean, the plugin prioritises these saved per-zone configurations rather than allowing a single global Matter clean mode to override them, which could risk damage to flooring.

Because any global mode selected in Apple Home during room selection is deliberately ignored in favour of pre-configured zone settings, the clean begins as soon as the area selection is confirmed.

## Diagnostic Logging

#### How can I capture comprehensive diagnostic logs for troubleshooting?

The plugin provides several debug flags to record detailed Dyson cloud REST API transactions and MQTT message payloads. This information is essential for diagnosing unexpected behaviour, API errors, or gathering telemetry for unsupported devices.

To enable comprehensive diagnostic logging, add the following to the plugin configuration:

```json
{
  "debug": true,
  "wildcardTopic": true,
  "debugFeatures": [
    "Log API Bodies",
    "Log MQTT Payloads as JSON",
    "Log Debug as Info"
  ]
}
```

Key configuration options:
- `debug`: Enables debug logging within the plugin.
- `wildcardTopic`: Monitors all appliance MQTT topics, including commands issued by the MyDyson app, to ensure no telemetry is missed.
- `Log API Bodies`: Captures HTTP request and response payloads for cloud REST API interactions, including map data and room definitions.
- `Log MQTT Payloads as JSON`: Formats and outputs raw MQTT event payloads in-full, instead of truncating long messages.
- `Log Debug as Info`: Elevates debug log statements to informational level. This ensures messages are recorded even if the Matterbridge environment or container host filters out standard debug-level logging.

When collecting logs for an issue report:
1. Record a complete cycle from start to finish. This should include initiating the clean, the full run, and any subsequent docking or maintenance operations (such as dust bin emptying, mop washing, and mop drying).
2. The plugin automatically masks sensitive values like appliance serial numbers and cloud authentication tokens. However, Matterbridge core logs (including Matter pairing passcodes) are outside the plugin control and must be redacted manually before sharing logs publicly.

<!-- EXCLUDED: issue-1-59e4 issue-13-4541 issue-16-b5e2 issue-17-01c1 issue-26-2ae8 issue-31-833f issue-33-3d80 issue-46-423c issue-50-3ad7 issue-50-5d0d issue-51-bdc6 -->
