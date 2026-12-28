# DDoS and Traffic Analytics for Splunk

**Download:** [ddos_traffic_analytics_for_splunk-1.0.0.tgz](https://github.com/zmour/ddos_traffic_analytics_for_splunk/releases/latest)

![Overview, with demo data](.github/overview.png)

Finds DDoS attacks in your firewall and flow data: targets far above their usual traffic, distributed sources, reflection. Works with any source of the CIM data model Network Traffic. 3 alerts.

- Version: 1.0.0
- Author: Ali Zemour (ali.zemour@gmail.com)
- Needs: Splunk Common Information Model, with firewall or flow data in the data model Network Traffic
- The 3D chart needs Splunk Cloud Platform 10.1.2507 or Splunk Enterprise 10.2, or later

## Install

Install the app on your search heads. No setup.

## What it writes

Nothing: the app only reads. The alerts are disabled.

## Limits

- The app warns, it blocks nothing
- A legitimate peak of traffic can look like an attack

## Third-party content

three.js (MIT), see LICENSES/three.txt

## License

Apache-2.0. Bundled libraries keep their own license.

## Screenshots

The values are samples.

![Overview](.github/screenshots/1_overview.png)

![Reflection](.github/screenshots/2_reflection.png)

![Sources](.github/screenshots/3_sources.png)

![Traffic](.github/screenshots/4_traffic.png)

![Guide](.github/screenshots/5_guide.png)
