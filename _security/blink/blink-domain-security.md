---
api_specs:
- filename: blink-locations-api-openapi.yml
  format: yaml
  label: Blink Charging Locations API
  slug: blink-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blink/openapi/blink-locations-api-openapi.yml
- filename: blink-search-api-openapi.yml
  format: yaml
  label: Blink Charging Search API
  slug: blink-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blink/openapi/blink-search-api-openapi.yml
- filename: blink-status-api-openapi.yml
  format: yaml
  label: Blink Charging Status API
  slug: blink-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blink/openapi/blink-status-api-openapi.yml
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
  domain: blinkcharging.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - stripe
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: blinknetwork.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: +all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 16 17:45:11 2027 GMT
  host: blinkcharging.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: prod.blinknetwork.com
  https: false
  https_record:
    present: false
- cert_expires: Feb 13 12:51:03 2027 GMT
  host: api.blinknetwork.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Blink Charging Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blink Charging, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Blink Charging
provider_slug: blink
slug: blink-domain-security
source_filename: blink-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blinkcharging.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 17:45:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: prod.blinknetwork.com\n  https_record:\n    present: false\n  https: false\n- host: api.blinknetwork.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 12:51:03 2027 GMT\n  hsts: null\ndomains:\n- domain: blinkcharging.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: blinknetwork.com\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa: []\n  spf: true\n  spf_all: +all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blink/security/blink-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- EV Charging
- Electric Vehicles
- Charging Stations
- OCPI
- OCPP
- Fleet Management
- Roaming
- DC Fast Charging
---
