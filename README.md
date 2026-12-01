# FluentPet Connect for Home Assistant

A Home Assistant custom integration for [FluentPet Connect](https://fluent.pet).
It adds the Bases and Buttons of a FluentPet household to Home Assistant, fires
an event entity when a learner or teacher presses a Button, shows the words of
the latest interaction, and shows when each Base last reported, whether it is
plugged in, and the battery level of each Base and Button.

## What it does

- Signs in with your FluentPet account through OAuth2 (`auth.fluent.pet`), from
  the Home Assistant integrations page.
- Fires an event entity each time a Button is pressed, with the Button, the
  learner or teacher who pressed it and the interaction the press belongs to.
- Shows the words of the household's latest interaction in a sensor.
- Shows when each FluentPet Connect Base last reported and whether it runs
  plugged in or on battery.
- Shows the battery level of each Base and of each Button linked to a Base.
- Receives events by push through a FluentPet household webhook, and checks
  the FluentPet event feed and the Bases every 5 minutes. When push is
  unavailable (for example Home Assistant has no usable https URL), it polls
  FluentPet at the refresh interval instead. See
  [How data updates](docs/how-data-updates.md).
- Adds Bases and Buttons that join the household later, and removes devices
  that leave it.

Supported devices: the FluentPet Connect Base and FluentPet Connect Buttons.

## Requirements

- Home Assistant 2026.10.0 or newer.
- To install without copying files: the Home Assistant Marketplace (Home
  Assistant 2026.11 or newer), or [HACS](https://hacs.xyz) on Home Assistant
  2026.10.
- A FluentPet account that is the admin of the household. The FluentPet API
  serves the event feed and webhooks to the household admin only, so setup
  refuses accounts that are not the admin.
- For push updates: either Home Assistant Cloud with an active subscription, or
  an external URL for Home Assistant that starts with `https://` and is
  reachable from the internet. Without either, the integration polls FluentPet
  at the refresh interval.
- Recommended for instant presses, with push updates: a Base that is plugged
  in and runs firmware 1.1.0 or newer (1.1.1 or newer to also get repeat
  presses of the same Button), which reports presses within a few seconds. A
  Base on battery reports presses about 10 to 15 seconds later. When it cannot
  connect, it reports them the next time it connects, which can be minutes or
  hours later.

## Installation

### Home Assistant Marketplace

On Home Assistant 2026.11 or newer:

1. Go to **Settings > Marketplace**. The first time, accept the notice with
   **I understand the risks and agree**.
2. Search for **FluentPet Connect** and open it.
3. Select **Install**, check the version, and select **Install** again. The
   setup of the integration opens when the installation is complete; see
   [Add the integration](#add-the-integration).

### HACS

On Home Assistant 2026.10, with [HACS](https://hacs.xyz) installed:

1. Search for **FluentPet Connect** in HACS, download it, and restart Home
   Assistant.
2. If HACS does not list it, open the menu in the top right, choose
   **Custom repositories**, add
   `https://github.com/CleverPet/fluentpet-homeassistant` with type
   **Integration**, and repeat step 1.

Then [add the integration](#add-the-integration).

### Manual

1. Download `fluentpet.zip` from the latest
   [release](https://github.com/CleverPet/fluentpet-homeassistant/releases).
2. In the `custom_components` folder (create it if missing) of your Home
   Assistant configuration folder, create a `fluentpet` folder and extract
   `fluentpet.zip` into it, so that `manifest.json` is at
   `custom_components/fluentpet/manifest.json`.
3. Restart Home Assistant.

To update, delete the `custom_components/fluentpet` folder, extract the
`fluentpet.zip` of the new release in its place, and restart Home Assistant.
Your configuration is kept.

## Setup

### Application credential

No step is needed. The integration ships the public client id of the FluentPet
OAuth client for Home Assistant and adds it as an application credential named
**FluentPet** when you start adding the integration and no FluentPet
application credential exists yet, and on each start of Home Assistant once
the integration is set up. An existing credential is kept. The client is a
public client that signs in with PKCE and has no secret.

### Add the integration

1. Go to **Settings > Devices & services > Add integration** and choose
   **FluentPet Connect**.
2. Select **Submit** on the first form. Leave **Advanced options** as they
   are.
3. If you have more than one application credential for FluentPet Connect,
   choose one.
4. Sign in with the FluentPet account of the household admin on
   `auth.fluent.pet` and allow access.
5. The integration sets up the household of the signed-in account, which must
   be its admin.

Setup stops with a message when the account belongs to no household, when its
household is already configured, or when the account is not the admin of its
household. When the sign-in expires or is revoked, Home Assistant asks you to
sign in again. Use an account with access to the same household.

### Options

Open **Settings > Devices & services > FluentPet Connect > Configure**.
Changing an option reloads the integration.

| Option | Default | Range | Description |
| --- | --- | --- | --- |
| Refresh interval | 60 s | 30 to 3600 s | Fallback when push is unavailable (no usable https URL from Home Assistant Cloud or an external https URL, a webhook FluentPet refused, disabled or fails to deliver to, or a failed webhook check): seconds between refreshes of the Bases, Buttons, learners and the event feed. While the webhook delivers, events are pushed and the event feed and the Bases are checked every 5 minutes. |
| Prefer Home Assistant Cloud | On | | With an active Home Assistant Cloud subscription, receive events through a Home Assistant Cloud webhook (cloudhook) instead of your external URL. |
| API base URL (advanced) | The FluentPet API | An https URL | Under **Advanced options**. For developers only; keep the default. |

A refresh interval below 30 s, set in an earlier version, is raised to 30 s
when the integration loads. Developers can point the integration at another API
host from the advanced options. Changing it registers a new webhook endpoint at
the new host; the endpoint at the previous host is not deleted.

## Entities and events

One config entry per household, with a household device, a device per Base
and a device per Button. Entity ids depend on the names in your household.

| Entity | Platform | Device | Example entity id |
| --- | --- | --- | --- |
| Press | `event`, device class `button`, event type `press` | Each Button | `event.outside_press` |
| Last interaction | `sensor` | Household | `sensor.smith_home_last_interaction` |
| Last seen | `sensor`, device class `timestamp` | Each Base | `sensor.kitchen_base_last_seen` |
| Power | `binary_sensor`, device class `plug` | Each Base | `binary_sensor.kitchen_base_power` |
| Battery | `sensor`, device class `battery`, diagnostic | Each Base, each Button linked to a Base | `sensor.kitchen_base_battery` |

See [Entities and devices](docs/entities.md) for states and attributes, and
[Automations](docs/automations.md) for examples.

## Troubleshooting

To enable debug logging, use **Enable debug logging** on the integration page,
or add `custom_components.fluentpet: debug` under `logger: logs:` in
`configuration.yaml` and restart. To download diagnostics, open
**Settings > Devices & services > FluentPet Connect**, then the menu of the
entry, **Download diagnostics**. Tokens, secrets, URLs, names, serial numbers
and email addresses are among the redacted values. For setup errors, late
presses, repair issues and unavailable sensors, see
[Troubleshooting](docs/troubleshooting.md).

## Removal

1. Go to **Settings > Devices & services > FluentPet Connect**, open the menu
   of each household entry and choose **Delete**.
2. Remove the files, depending on how you installed the integration:
   - Marketplace: in **Settings > Marketplace**, open **FluentPet Connect**,
     open the menu in the top right and choose **Uninstall**, then restart
     Home Assistant when a repair asks you to. The Marketplace uninstalls
     only once every entry is deleted in step 1.
   - HACS: open **FluentPet Connect** in HACS, choose **Remove**, and
     restart Home Assistant.
   - Manual installation: delete the `custom_components/fluentpet` folder
     and restart Home Assistant.
3. Optional: under **Settings > Devices & services > Application
   credentials**, remove the credential named **FluentPet**, and any other
   credential you added for FluentPet Connect.

What deleting an entry removes, and what to do when FluentPet cannot be
reached, is in [Removal](docs/troubleshooting.md#removal).

## Documentation

The full reference is in [docs](docs/README.md).

## License

Apache License 2.0. See [LICENSE](LICENSE).

FluentPet is a trademark of CleverPet, Inc.
The license does not grant rights to the FluentPet name or logos.
