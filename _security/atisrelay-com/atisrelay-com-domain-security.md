---
api_specs:
- filename: atisrelay-com-account-api-openapi.yml
  format: yaml
  label: ATIS Relay Account API
  slug: atisrelay-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-account-api-openapi.yml
- filename: atisrelay-com-aircraft-activity-api-openapi.yml
  format: yaml
  label: ATIS Relay Aircraft activity API
  slug: atisrelay-com-aircraft-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-aircraft-activity-api-openapi.yml
- filename: atisrelay-com-aircraft-registry-api-openapi.yml
  format: yaml
  label: ATIS Relay Aircraft registry API
  slug: atisrelay-com-aircraft-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-aircraft-registry-api-openapi.yml
- filename: atisrelay-com-airports-api-openapi.yml
  format: yaml
  label: ATIS Relay Airports API
  slug: atisrelay-com-airports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-airports-api-openapi.yml
- filename: atisrelay-com-app-api-openapi.yml
  format: yaml
  label: ATIS Relay App API
  slug: atisrelay-com-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-app-api-openapi.yml
- filename: atisrelay-com-atis-and-awos-api-openapi.yml
  format: yaml
  label: ATIS Relay ATIS and AWOS API
  slug: atisrelay-com-atis-and-awos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-atis-and-awos-api-openapi.yml
- filename: atisrelay-com-audio-api-openapi.yml
  format: yaml
  label: ATIS Relay Audio API
  slug: atisrelay-com-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-audio-api-openapi.yml
- filename: atisrelay-com-d-atis-api-openapi.yml
  format: yaml
  label: ATIS Relay D ATIS API
  slug: atisrelay-com-d-atis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-d-atis-api-openapi.yml
- filename: atisrelay-com-live-traffic-api-openapi.yml
  format: yaml
  label: ATIS Relay Live traffic API
  slug: atisrelay-com-live-traffic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-live-traffic-api-openapi.yml
- filename: atisrelay-com-routes-api-openapi.yml
  format: yaml
  label: ATIS Relay Routes API
  slug: atisrelay-com-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-routes-api-openapi.yml
- filename: atisrelay-com-schedules-api-openapi.yml
  format: yaml
  label: ATIS Relay Schedules API
  slug: atisrelay-com-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-schedules-api-openapi.yml
- filename: atisrelay-com-waypoints-api-openapi.yml
  format: yaml
  label: ATIS Relay Waypoints API
  slug: atisrelay-com-waypoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-waypoints-api-openapi.yml
- filename: atisrelay-com-weather-api-openapi.yml
  format: yaml
  label: ATIS Relay Weather API
  slug: atisrelay-com-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-weather-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: atisrelay.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Jan 27 17:16:17 2027 GMT
  host: atisrelay.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ATIS Relay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ATIS Relay, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ATIS Relay
provider_slug: atisrelay-com
slug: atisrelay-com-domain-security
source_filename: atisrelay-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: atisrelay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 17:16:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: atisrelay.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/atisrelay-com/security/atisrelay-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Aviation
- Weather
- Data
- ATIS
---
