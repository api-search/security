---
api_specs:
- filename: bm-e-industrie-com-alerts-api-openapi.yml
  format: yaml
  label: BM Industrie Alerts API
  slug: bm-e-industrie-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bm-e-industrie-com/openapi/bm-e-industrie-com-alerts-api-openapi.yml
- filename: bm-e-industrie-com-app-api-openapi.yml
  format: yaml
  label: BM Industrie App API
  slug: bm-e-industrie-com-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bm-e-industrie-com/openapi/bm-e-industrie-com-app-api-openapi.yml
- filename: bm-e-industrie-com-app-sign-in-api-openapi.yml
  format: yaml
  label: BM Industrie App sign-in API
  slug: bm-e-industrie-com-app-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bm-e-industrie-com/openapi/bm-e-industrie-com-app-sign-in-api-openapi.yml
- filename: bm-e-industrie-com-devices-api-openapi.yml
  format: yaml
  label: BM Industrie Devices API
  slug: bm-e-industrie-com-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bm-e-industrie-com/openapi/bm-e-industrie-com-devices-api-openapi.yml
- filename: bm-e-industrie-com-positions-api-openapi.yml
  format: yaml
  label: BM Industrie Positions API
  slug: bm-e-industrie-com-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bm-e-industrie-com/openapi/bm-e-industrie-com-positions-api-openapi.yml
- filename: bm-e-industrie-com-tracker-api-openapi.yml
  format: yaml
  label: BM Industrie Tracker API
  slug: bm-e-industrie-com-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bm-e-industrie-com/openapi/bm-e-industrie-com-tracker-api-openapi.yml
- filename: bm-e-industrie-com-zones-api-openapi.yml
  format: yaml
  label: BM Industrie Zones API
  slug: bm-e-industrie-com-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bm-e-industrie-com/openapi/bm-e-industrie-com-zones-api-openapi.yml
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
  domain: bm-e-industrie.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 22:12:01 2027 GMT
  host: bm-e-industrie.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 05:41:38 2027 GMT
  host: pay.bm-e-industrie.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 05:41:38 2027 GMT
  host: maps.bm-e-industrie.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BM Industrie Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BM Industrie, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: BM Industrie
provider_slug: bm-e-industrie-com
slug: bm-e-industrie-com-domain-security
source_filename: bm-e-industrie-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bm-e-industrie.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 22:12:01 2027 GMT\n  hsts: false\n- host: pay.bm-e-industrie.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 05:41:38 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: maps.bm-e-industrie.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 05:41:38 2027 GMT\n  hsts: false\ndomains:\n- domain: bm-e-industrie.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bm-e-industrie-com/security/bm-e-industrie-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Mobile Money
- Geocoding
- Maps
- Identity Verification
- KYC
- Fleet Tracking
- Africa
- Cameroon
---
