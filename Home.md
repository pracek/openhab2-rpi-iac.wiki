# OpenHab2 infrastucture as code for Raspberry Pi

## Tech
- Raspbian
- run OpenHab2 dockerised
- use Ansible for provisioning
- [[https://mosquitto.org/]] for MQTT and [[https://github.com/jpmens/mqttwarn]] for MQTT monitoring
- [[https://grafana.com/]] or [[Splunk Free|http://docs.splunk.com/Documentation/Splunk/7.1.3/Admin/MoreaboutSplunkFree]]
- Sonoff switches with [[Tasmota firmware|https://github.com/arendst/Sonoff-Tasmota/wiki]]
- [[Supla?|https://www.supla.org/]] with [[OpenHab binding|https://github.com/magx2/openhab2-addons/blob/supla/addons/binding/org.openhab.binding.supla/README.md]]


#### Materials
- good starting point [[https://github.com/schnidrig/openhab-ansible]]
- [[http://www.hietala.org/automating-raspberry-pi-setup-with-ansible.html]]
- [[https://www.openhab.org/docs/installation/docker.html#installation-through-docker]]
- tablet dashboard on Amazon Fire 7
  - [[https://community.openhab.org/t/dashboard-ui-suitable-for-tablets/2329]]
  - [[https://github.com/Shopify/dashing]]
  - [[https://github.com/Smashing/smashing]]
  - Implementation on dashing.io [[https://blog.smartthings.com/stories/home-automation-dashboard/]]