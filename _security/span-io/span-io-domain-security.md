---
api_specs:
- filename: span-ebus-asyncapi.yml
  format: yaml
  label: SPAN eBus MQTT API
  slug: span-ebus-mqtt-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/span-io/asyncapi/span-ebus-asyncapi.yml
- filename: span-io-auth-api-openapi.yml
  format: yaml
  label: SPAN Auth API
  slug: span-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/span-io/openapi/span-io-auth-api-openapi.yml
- filename: span-io-circuits-api-openapi.yml
  format: yaml
  label: SPAN Circuits API
  slug: span-io-circuits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/span-io/openapi/span-io-circuits-api-openapi.yml
- filename: span-io-islanding-state-api-openapi.yml
  format: yaml
  label: SPAN Islanding State API
  slug: span-io-islanding-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/span-io/openapi/span-io-islanding-state-api-openapi.yml
- filename: span-io-panel-api-openapi.yml
  format: yaml
  label: SPAN Panel API
  slug: span-io-panel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/span-io/openapi/span-io-panel-api-openapi.yml
- filename: span-io-spaces-api-openapi.yml
  format: yaml
  label: SPAN Spaces API
  slug: span-io-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/span-io/openapi/span-io-spaces-api-openapi.yml
- filename: span-io-status-api-openapi.yml
  format: yaml
  label: SPAN Status API
  slug: span-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/span-io/openapi/span-io-status-api-openapi.yml
- filename: span-io-storage-api-openapi.yml
  format: yaml
  label: SPAN Storage API
  slug: span-io-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/span-io/openapi/span-io-storage-api-openapi.yml
- filename: span-io-wifi-api-openapi.yml
  format: yaml
  label: SPAN Wifi API
  slug: span-io-wifi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/span-io/openapi/span-io-wifi-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: span.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
hosts:
- cert_expires: Feb 17 21:48:44 2027 GMT
  host: www.span.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SPAN Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SPAN, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SPAN
provider_slug: span-io
slug: span-io-domain-security
source_filename: span-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.span.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 21:48:44 2027 GMT\n  hsts: false\ndomains:\n- domain: span.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/span-io/security/span-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Energy
- Home Energy
- Electrification
- Smart Panel
- Electrical Panel
- Home Automation
- Solar
- Energy Storage
- EV Charging
- Grid
- Islanding
- Backup Power
- Demand Response
- IoT
- MQTT
- Homie
- Electrification Bus
- On-Premises
- Real-Time
---
