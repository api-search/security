---
api_specs:
- filename: virtual-peaker-commands-api-openapi.yml
  format: yaml
  label: Virtual Peaker Commands API
  slug: virtual-peaker-commands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtual-peaker/openapi/virtual-peaker-commands-api-openapi.yml
- filename: virtual-peaker-devices-api-openapi.yml
  format: yaml
  label: Virtual Peaker Devices API
  slug: virtual-peaker-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtual-peaker/openapi/virtual-peaker-devices-api-openapi.yml
- filename: virtual-peaker-energy-interval-endpoint-api-openapi.yml
  format: yaml
  label: Virtual Peaker Energy Interval Endpoint API
  slug: virtual-peaker-energy-interval-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtual-peaker/openapi/virtual-peaker-energy-interval-endpoint-api-openapi.yml
- filename: virtual-peaker-group-management-api-openapi.yml
  format: yaml
  label: Virtual Peaker Group Management API
  slug: virtual-peaker-group-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtual-peaker/openapi/virtual-peaker-group-management-api-openapi.yml
- filename: virtual-peaker-oauth-device-discovery-preferred-api-openapi.yml
  format: yaml
  label: Virtual Peaker OAuth Device Discovery (Preferred) API
  slug: virtual-peaker-oauth-device-discovery-preferred-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtual-peaker/openapi/virtual-peaker-oauth-device-discovery-preferred-api-openapi.yml
- filename: virtual-peaker-pairing-code-device-discovery-end-user-app-api-openapi.yml
  format: yaml
  label: Virtual Peaker Pairing Code Device Discovery - End User App API
  slug: virtual-peaker-pairing-code-device-discovery-end-user-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtual-peaker/openapi/virtual-peaker-pairing-code-device-discovery-end-user-app-api-openapi.yml
- filename: virtual-peaker-pairing-code-device-discovery-utility-commissioned-installation-api-openapi.yml
  format: yaml
  label: Virtual Peaker Pairing Code Device Discovery - Utility Commissioned Installation API
  slug: virtual-peaker-pairing-code-device-discovery-utility-commissioned-installation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtual-peaker/openapi/virtual-peaker-pairing-code-device-discovery-utility-commissioned-installation-api-openapi.yml
- filename: virtual-peaker-publishing-api-openapi.yml
  format: yaml
  label: Virtual Peaker Publishing API
  slug: virtual-peaker-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtual-peaker/openapi/virtual-peaker-publishing-api-openapi.yml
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
  domain: virtual-peaker.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - miro
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: virtualpeaker.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 07:58:12 2027 GMT
  host: virtual-peaker.com
  hsts: true
  hsts_max_age: 10886400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: assets.virtualpeaker.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 23:59:59 2027 GMT
  host: partner.virtualpeaker.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Virtual Peaker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Virtual Peaker, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Virtual Peaker
provider_slug: virtual-peaker
slug: virtual-peaker-domain-security
source_filename: virtual-peaker-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: virtual-peaker.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 07:58:12 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\n- host: assets.virtualpeaker.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: null\n- host: partner.virtualpeaker.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: virtual-peaker.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: virtualpeaker.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/virtual-peaker/security/virtual-peaker-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- United States
- Utilities
- Electricity
- Grid
- Demand Response
- DER
- DERMS
- Virtual Power Plant
- EV Charging
- Smart Thermostats
- Energy Storage
---
