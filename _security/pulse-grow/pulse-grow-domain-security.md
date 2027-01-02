---
api_specs:
- filename: pulse-grow-alldevices-api-openapi.yml
  format: yaml
  label: Pulse Grow AllDevices API
  slug: pulse-grow-alldevices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulse-grow/openapi/pulse-grow-alldevices-api-openapi.yml
- filename: pulse-grow-devices-api-openapi.yml
  format: yaml
  label: Pulse Grow Devices API
  slug: pulse-grow-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulse-grow/openapi/pulse-grow-devices-api-openapi.yml
- filename: pulse-grow-hub-api-openapi.yml
  format: yaml
  label: Pulse Grow Hub API
  slug: pulse-grow-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulse-grow/openapi/pulse-grow-hub-api-openapi.yml
- filename: pulse-grow-invitation-api-openapi.yml
  format: yaml
  label: Pulse Grow Invitation API
  slug: pulse-grow-invitation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulse-grow/openapi/pulse-grow-invitation-api-openapi.yml
- filename: pulse-grow-prolightreading-api-openapi.yml
  format: yaml
  label: Pulse Grow ProLightReading API
  slug: pulse-grow-prolightreading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulse-grow/openapi/pulse-grow-prolightreading-api-openapi.yml
- filename: pulse-grow-sensors-api-openapi.yml
  format: yaml
  label: Pulse Grow Sensors API
  slug: pulse-grow-sensors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulse-grow/openapi/pulse-grow-sensors-api-openapi.yml
- filename: pulse-grow-timelineevent-api-openapi.yml
  format: yaml
  label: Pulse Grow TimeLineEvent API
  slug: pulse-grow-timelineevent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulse-grow/openapi/pulse-grow-timelineevent-api-openapi.yml
- filename: pulse-grow-triggeredthreshold-api-openapi.yml
  format: yaml
  label: Pulse Grow TriggeredThreshold API
  slug: pulse-grow-triggeredthreshold-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulse-grow/openapi/pulse-grow-triggeredthreshold-api-openapi.yml
- filename: pulse-grow-user-api-openapi.yml
  format: yaml
  label: Pulse Grow User API
  slug: pulse-grow-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulse-grow/openapi/pulse-grow-user-api-openapi.yml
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
  domain: pulsegrow.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
hosts:
- cert_expires: Feb 23 21:59:31 2027 GMT
  host: pulsegrow.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  8 23:59:59 2027 GMT
  host: api.pulsegrow.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Pulse Grow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pulse Grow, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Pulse Grow
provider_slug: pulse-grow
slug: pulse-grow-domain-security
source_filename: pulse-grow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pulsegrow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 21:59:31 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\n- host: api.pulsegrow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: pulsegrow.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pulse-grow/security/pulse-grow-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Devices
- Sensors
- Hub
- Monitoring
- Growing
---
