# ESPhome LED Effects Selection
Effects Selection for ESPhome addressable Lights like WS2812 with lambdas


## Effects

| Package (`packages/`) | Effect (`effects/`) | Name in ESPHome |
|---|---|---|
| `bluez.yaml` | `bluez.yaml` | Bluez |
| `candy_cane.yaml` | `candy_cane.yaml` | Candy Cane |
| `christmas.yaml` | `christmas.yaml` | Christmas RedGreen |
| `fire.yaml` | `fire.yaml` | Fire |
| `fire_flicker.yaml` | `fire_flicker` | Fire Flicker Bars |
| `fireplace.yaml` | `fireplace.yaml` | Fireplace |
| `flames.yaml` | `flames.yaml` | Flames Vertical |
| `lightning.yaml` | `lightning.yaml` | Lightning |
| `policeall.yaml` | `policeall.yaml` | Police All |
| `random_color_bars.yaml` | `random_color_bars` | Random color bars |
| `vesuvius.yaml` | `vesuvius.yaml` | Vesuvius |
| `wheel_of_color.yaml` | `wheel_of_color.yaml` | Wheel of Color |
| `wipe_in.yaml` | `wipe_in.yaml` | Wipe In |
| `wipe_out.yaml` | `wipe_out.yaml` | Wipe Out |

## Using the effects from Git

With [packages](https://esphome.io/components/packages/) nothing has to be copied. Give your light an `id` and pass it as `light_id` to every effect you want:

```yaml
packages:
  led_effects:
    url: https://github.com/soundstorm/esphome_led_effects
    ref: main
    files:
      - path: packages/fire.yaml
        vars: {light_id: strip}
      - path: packages/wipe_in.yaml
        vars: {light_id: strip}

light:
  - platform: [some addressable LED]
    id: strip
    ...
```

The effects are added to the ones already listed for that light.

## Including a local copy

```yaml
light:
  - platform: [some addressable LED]
    ...
    effects:
      - !include esphome_led_effects/effects/[fxname].yaml
```

Use the file name from the `effects/` column, two of them have no `.yaml` extension.

## Options

### Flames Vertical

| Var | Default | Meaning |
|---|---|---|
| `flames_name` | `Flames Vertical` | Effect name, must be unique per light |
| `flames_reverse` | `"false"` | `"true"` turns the direction around. Keep the quotes. |

From Git:

```yaml
    files:
      - path: packages/flames.yaml
        vars: {light_id: strip}
      - path: packages/flames.yaml
        vars: {light_id: strip, flames_name: "Flames down", flames_reverse: "true"}
```

From a local copy:

```yaml
    effects:
      - !include
        file: esphome_led_effects/effects/flames.yaml
        vars: {flames_name: "Flames down", flames_reverse: "true"}
```

To change the direction at runtime, set `flames_reverse: "id(flames_reverse).state"` and add a switch:

```yaml
switch:
  - platform: template
    id: flames_reverse
    name: Flames reverse
    optimistic: true
```

## Adding new effects
If you created some nice effect, simply open a pull request. Please also add a file in `packages/` and a row in the table above.
