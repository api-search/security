---
api_specs:
- filename: openf1-drivers-api-openapi.yml
  format: yaml
  label: OpenF1 Drivers API
  slug: openf1-drivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-drivers-api-openapi.yml
- filename: openf1-laps-api-openapi.yml
  format: yaml
  label: OpenF1 Laps API
  slug: openf1-laps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-laps-api-openapi.yml
- filename: openf1-meetings-api-openapi.yml
  format: yaml
  label: OpenF1 Meetings API
  slug: openf1-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-meetings-api-openapi.yml
- filename: openf1-pit-api-openapi.yml
  format: yaml
  label: OpenF1 Pit API
  slug: openf1-pit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-pit-api-openapi.yml
- filename: openf1-position-api-openapi.yml
  format: yaml
  label: OpenF1 Position API
  slug: openf1-position-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-position-api-openapi.yml
- filename: openf1-racecontrol-api-openapi.yml
  format: yaml
  label: OpenF1 RaceControl API
  slug: openf1-racecontrol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-racecontrol-api-openapi.yml
- filename: openf1-sessions-api-openapi.yml
  format: yaml
  label: OpenF1 Sessions API
  slug: openf1-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-sessions-api-openapi.yml
- filename: openf1-stints-api-openapi.yml
  format: yaml
  label: OpenF1 Stints API
  slug: openf1-stints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-stints-api-openapi.yml
- filename: openf1-teamradio-api-openapi.yml
  format: yaml
  label: OpenF1 TeamRadio API
  slug: openf1-teamradio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-teamradio-api-openapi.yml
- filename: openf1-telemetry-api-openapi.yml
  format: yaml
  label: OpenF1 Telemetry API
  slug: openf1-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-telemetry-api-openapi.yml
- filename: openf1-weather-api-openapi.yml
  format: yaml
  label: OpenF1 Weather API
  slug: openf1-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-weather-api-openapi.yml
- filename: openf1-fastapi-api-openapi.yml
  format: yaml
  label: OpenF1 Fast API
  slug: openf1-fastapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-fastapi-api-openapi.yml
- filename: openf1-metrics-api-openapi.yml
  format: yaml
  label: OpenF1 Metrics API
  slug: openf1-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-metrics-api-openapi.yml
- filename: openf1-mqtt-api-openapi.yml
  format: yaml
  label: OpenF1 Mqtt API
  slug: openf1-mqtt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-mqtt-api-openapi.yml
- filename: openf1-race-lap-api-openapi.yml
  format: yaml
  label: OpenF1 Race Lap API
  slug: openf1-race-lap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-race-lap-api-openapi.yml
- filename: openf1-stripe-api-openapi.yml
  format: yaml
  label: OpenF1 Stripe API
  slug: openf1-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-stripe-api-openapi.yml
- filename: openf1-subscription-cancel-api-openapi.yml
  format: yaml
  label: OpenF1 Subscription Cancel API
  slug: openf1-subscription-cancel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-subscription-cancel-api-openapi.yml
- filename: openf1-subscription-success-api-openapi.yml
  format: yaml
  label: OpenF1 Subscription Success API
  slug: openf1-subscription-success-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-subscription-success-api-openapi.yml
- filename: openf1-token-api-openapi.yml
  format: yaml
  label: OpenF1 Token API
  slug: openf1-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-token-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: openf1.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 21 04:07:22 2027 GMT
  host: openf1.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 22:30:15 2027 GMT
  host: api.openf1.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OpenF1 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenF1, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: OpenF1
provider_slug: openf1
slug: openf1-domain-security
source_filename: openf1-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openf1.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 04:07:22 2027 GMT\n  hsts: false\n- host: api.openf1.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 22:30:15 2027 GMT\n  hsts: null\ndomains:\n- domain: openf1.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openf1/security/openf1-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Formula 1
- Motorsports
- Telemetry
- Real-Time
- Sports
---
