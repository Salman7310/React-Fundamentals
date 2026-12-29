# Maps

A map feature typically combines a map-rendering library, platform configuration, permissions (only when showing user location), and geographic data. Rendering a map does not by itself require access to the user's location.

Consider provider availability, API-key restrictions, attribution, offline expectations, clustering, and marker accessibility. Keep expensive marker data stable and test on physical devices as well as simulators. Follow the chosen provider's current billing and credential guidance; restrict keys to intended apps and APIs.

**Exercise:** Render a map with a few static markers first, then add a separate, optional user-location flow.