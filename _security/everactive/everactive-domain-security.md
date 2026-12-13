---
api_specs:
- filename: everactive-config-api-openapi.yml
  format: yaml
  label: Everactive Config API
  slug: everactive-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-config-api-openapi.yml
- filename: everactive-evergateways-api-openapi.yml
  format: yaml
  label: Everactive Evergateways API
  slug: everactive-evergateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-evergateways-api-openapi.yml
- filename: everactive-eversensors-api-openapi.yml
  format: yaml
  label: Everactive Eversensors API
  slug: everactive-eversensors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-eversensors-api-openapi.yml
- filename: everactive-fulltime-waveform-api-openapi.yml
  format: yaml
  label: Everactive Fulltime Waveform API
  slug: everactive-fulltime-waveform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-fulltime-waveform-api-openapi.yml
- filename: everactive-gateways-api-openapi.yml
  format: yaml
  label: Everactive Gateways API
  slug: everactive-gateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-gateways-api-openapi.yml
- filename: everactive-health-api-openapi.yml
  format: yaml
  label: Everactive Health API
  slug: everactive-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-health-api-openapi.yml
- filename: everactive-management-api-openapi.yml
  format: yaml
  label: Everactive Management API
  slug: everactive-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-management-api-openapi.yml
- filename: everactive-mqtt-api-openapi.yml
  format: yaml
  label: Everactive Mqtt API
  slug: everactive-mqtt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-mqtt-api-openapi.yml
- filename: everactive-network-api-openapi.yml
  format: yaml
  label: Everactive Network API
  slug: everactive-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-network-api-openapi.yml
- filename: everactive-sensors-api-openapi.yml
  format: yaml
  label: Everactive Sensors API
  slug: everactive-sensors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-sensors-api-openapi.yml
- filename: everactive-webhooks-api-openapi.yml
  format: yaml
  label: Everactive Webhooks API
  slug: everactive-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: everactive.com
  spf: true
hosts:
- cert_expires: Mar 12 14:40:10 2027 GMT
  host: everactive.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Everactive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Everactive, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Everactive
provider_slug: everactive
slug: everactive-domain-security
source_filename: everactive-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: everactive.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 14:40:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: everactive.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/everactive/security/everactive-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- IoT
- Sensors
- Energy Harvesting
- Ambient Computing
---
