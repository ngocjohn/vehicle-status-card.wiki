Range info bars are used to display progress bars for entities that represent a measurable range, such as fuel levels, battery charge, or remaining range. These bars provide a visual representation of how much of a resource is left, making it easy to monitor critical vehicle metrics at a glance.

### Key Features of Range Info Bars

- **Energy Level**: Track the remaining battery or fuel levels of the vehicle. This can represent a percentage or exact value, such as kilometers or liters remaining.

- **Range Level**: Visualize how far the vehicle can travel with the remaining energy or fuel. This is particularly useful for electric vehicles or long-range configurations.

- **Charging Status Entity**: Optionally display a dedicated charging entity to reflect whether the vehicle is currently charging. This allows for dynamic display behavior based on real-time charging state.

- **Charge Target Line**: Visually show a line representing the vehicle's target charge level (e.g., 80%). This helps users understand how close the current charge is to the desired target, and plan accordingly.

- **Progress Color**: Customize the color of the progress bar to better reflect energy status (e.g., green for full, yellow for moderate, red for low).

Range info bars help users keep track of their vehicle’s vital statistics in an intuitive and readable format, ensuring they always know when they need to recharge or refuel — and how close they are to their target.

![Range info bars](assets/config-range-info.gif)

### Multiple Bars Support
You can configure multiple range info bars to monitor different metrics side by side—such as main battery level, auxiliary battery, fuel tank, or estimated range.
- **Layout Options**: Choose between **row** or **column** layout to display the progress bars horizontally or vertically, depending on your design preferences or screen space.

![Range info bars layout](assets/config-multibars-layout.gif)

<details>
<summary>Yaml Example</summary>

```yaml
range_info:
  - energy_level:
      entity: sensor.max_state_of_charge
      icon: mdi:battery
      tap_action:
        action: more-info
      value_position: inside
    range_level:
      entity: sensor.car_distancezereset
      value_position: inside
    charging_entity: binary_sensor.vehicle_status_charging
    progress_color: "#2196f3"
    bar_height: 16
    bar_radius: 8
  - energy_level:
      entity: sensor.car_state_of_charge
      icon: mdi:battery
      tap_action:
        action: more-info
    range_level:
      entity: sensor.car_rangeelectrickm
    charging_entity: binary_sensor.vehicle_status_charging
    progress_color: "#4caf50"
    bar_height: 16
    bar_radius: 8
layout_config:
  range_info_config:
    layout: row
```
</details>