The mini map feature displays a real-time map within the card, tracking the location of a `device_tracker` entity. This is especially useful for monitoring the current location of your vehicle or other trackable devices.

### Key Features

- **Real-Time Tracking**: Show live location updates using any `device_tracker` entity.
- **Multiple Entities Support**: Track more than one device on the same map. Useful for multi-vehicle households, family members, or mixed fleet tracking.
- **Custom Zoom Level**: Set the default zoom level to focus on the area around the tracked device(s).
- **Theming Support**: Automatically adjust the map’s appearance to match your dashboard theme (light, dark, or auto based on time).

![Config mini map](assets/config-mini-map.gif)

- **MapTiler Integration**: Use your own **MapTiler API key** to unlock high-quality map tiles, including:
  - Rich theming options (e.g., streets, satellite, outdoors).
  - Smooth rendering and performance improvements.
  - Customizable map style support.

- **Standalone Mode**: With a MapTiler key provided, you can now configure the map as a **standalone card** — useful for displaying a larger tracking view or building a separate map-focused dashboard.

### Maptiler Popup
<details>

<summary>How to get API Key</summary>

For detailed maps popup, get a MapTiler API Key by following these steps:

   1. Create free account
      <https://www.maptiler.com/>
   2. Copy new key
      <https://cloud.maptiler.com/account/keys/>
   3. In config editor paste key into Mini Map configuration > Maptiler API
   4. Click Save

</details>

![Config Maptiler map](assets/config-maptiler-map.png)

