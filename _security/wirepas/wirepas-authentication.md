---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Wirepas Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wirepas declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Wirepas
provider_slug: wirepas
scheme_count: 2
schemes:
- env_vars:
  - WM_SERVICES_MQTT_HOSTNAME
  - WM_SERVICES_MQTT_PORT
  - WM_SERVICES_MQTT_USERNAME
  - WM_SERVICES_MQTT_PASSWORD
  - WM_SERVICES_MQTT_FORCE_UNSECURE
  evidence: 'WM_SERVICES_MQTT_USERNAME has to be set according to your configuration. Note: in the case of a Wirepas provided backend instance, the credentials will be given by the Wirepas'
  in: MQTT CONNECT username/password
  name: mqtt-username-password
  note: Modelled as basic-style username/password because MQTT has no OpenAPI scheme; credentials for Wirepas-hosted backends are issued by Wirepas.
  scheme: basic
  transport: MQTT over TLS
  type: http
- evidence: as an unsecure connection is used, username and password parameters are not needed to connect to the local MQTT broker
  name: none-local-unsecure
  type: none
slug: wirepas-authentication
source_filename: wirepas-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://developer.wirepas.com/support/solutions/articles/77000487992-how-to-communicate-with-a-wirepas-network-using-wirepas-gateway-api\ndocs: https://developer.wirepas.com/support/solutions/articles/77000487992-how-to-communicate-with-a-wirepas-network-using-wirepas-gateway-api\nsummary: The Gateway to Backend API is exchanged over an MQTT broker the deployment operates. Clients authenticate to the broker with a username and password, over TLS on port 8883 (\"usually 8883 for secure access, or 1883 for unsecure\"); an unsecure mode without credentials exists for a local broker.\nschemes:\n- name: mqtt-username-password\n  type: http\n  scheme: basic\n  transport: MQTT over TLS\n  in: MQTT CONNECT username/password\n  env_vars: [WM_SERVICES_MQTT_HOSTNAME, WM_SERVICES_MQTT_PORT, WM_SERVICES_MQTT_USERNAME, WM_SERVICES_MQTT_PASSWORD, WM_SERVICES_MQTT_FORCE_UNSECURE]\n  evidence: \"WM_SERVICES_MQTT_USERNAME has to be set according\
  \ to your configuration. Note: in the case of a Wirepas provided backend instance, the credentials will be given by the Wirepas\"\n  note: Modelled as basic-style username/password because MQTT has no OpenAPI scheme; credentials for Wirepas-hosted backends are issued by Wirepas.\n- name: none-local-unsecure\n  type: none\n  evidence: \"as an unsecure connection is used, username and password parameters are not needed to connect to the local MQTT broker\"\nnms_rest_api_note: The Software and APIs Overview describes \"Wirepas NMS Backend APIs\" as REST-based, but their reference and auth details are not public (NMS documentation sits behind a Developer Portal login).\noauth2: false\n"
source_yaml_url: https://artifacts.apis.io/wirepas/authentication/wirepas-authentication.yml
summary_line: 2 schemes
tags:
- Company
- IoT
- Mesh Networking
- Wireless Connectivity
- Smart Metering
- Asset Tracking
- DECT NR+
---
