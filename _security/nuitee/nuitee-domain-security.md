---
api_specs:
- filename: nuitee-booking-api-openapi.yml
  format: yaml
  label: Nuitée (LiteAPI) Booking API
  slug: nuitee-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuitee/openapi/nuitee-booking-api-openapi.yml
- filename: nuitee-hotel-data-api-openapi.yml
  format: yaml
  label: Nuitée (LiteAPI) Hotel Data API
  slug: nuitee-hotel-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuitee/openapi/nuitee-hotel-data-api-openapi.yml
- filename: nuitee-loyalty-api-openapi.yml
  format: yaml
  label: Nuitée (LiteAPI) Loyalty API
  slug: nuitee-loyalty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuitee/openapi/nuitee-loyalty-api-openapi.yml
- filename: nuitee-rates-api-openapi.yml
  format: yaml
  label: Nuitée (LiteAPI) Rates API
  slug: nuitee-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuitee/openapi/nuitee-rates-api-openapi.yml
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
  domain: liteapi.travel
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 02:09:45 2027 GMT
  host: www.liteapi.travel
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 14:38:44 2027 GMT
  host: docs.liteapi.travel
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 22:28:03 2027 GMT
  host: api.liteapi.travel
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nuitée (LiteAPI) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nuitée (LiteAPI), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Nuitée (LiteAPI)
provider_slug: nuitee
slug: nuitee-domain-security
source_filename: nuitee-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.liteapi.travel\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 02:09:45 2027 GMT\n  hsts: null\n- host: docs.liteapi.travel\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 14:38:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.liteapi.travel\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 22:28:03 2027 GMT\n  hsts: null\ndomains:\n- domain: liteapi.travel\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nuitee/security/nuitee-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Travel
- Hotels
- Booking
- Distribution
- Hospitality
---
