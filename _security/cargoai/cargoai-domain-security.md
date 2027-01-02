---
api_specs:
- filename: cargoai-ai-api-openapi.yml
  format: yaml
  label: CargoAi AI API
  slug: cargoai-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargoai/openapi/cargoai-ai-api-openapi.yml
- filename: cargoai-book-api-openapi.yml
  format: yaml
  label: CargoAi Book API
  slug: cargoai-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargoai/openapi/cargoai-book-api-openapi.yml
- filename: cargoai-bookings-api-openapi.yml
  format: yaml
  label: CargoAi Bookings API
  slug: cargoai-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargoai/openapi/cargoai-bookings-api-openapi.yml
- filename: cargoai-co2calculation-api-openapi.yml
  format: yaml
  label: CargoAi Co2calculation API
  slug: cargoai-co2calculation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargoai/openapi/cargoai-co2calculation-api-openapi.yml
- filename: cargoai-eawb-api-openapi.yml
  format: yaml
  label: CargoAi Eawb API
  slug: cargoai-eawb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargoai/openapi/cargoai-eawb-api-openapi.yml
- filename: cargoai-search-api-openapi.yml
  format: yaml
  label: CargoAi Search API
  slug: cargoai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargoai/openapi/cargoai-search-api-openapi.yml
- filename: cargoai-track-api-openapi.yml
  format: yaml
  label: CargoAi Track API
  slug: cargoai-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargoai/openapi/cargoai-track-api-openapi.yml
- filename: cargoai-users-api-openapi.yml
  format: yaml
  label: CargoAi Users API
  slug: cargoai-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargoai/openapi/cargoai-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: cargoai.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - facebook
  - google
  - microsoft
  - postman
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jul  2 08:49:25 2027 GMT
  host: www.cargoai.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 12 23:59:59 2027 GMT
  host: app.cargoai.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: cargoai.readme.io
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CargoAi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CargoAi, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: CargoAi
provider_slug: cargoai
slug: cargoai-domain-security
source_filename: cargoai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cargoai.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  2 08:49:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.cargoai.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: cargoai.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cargoai.co\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - postman\n  - stripe\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cargoai/security/cargoai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Logistics
- Supply Chain
- Singapore
- Air Cargo
- Freight Forwarding
- Track and Trace
- Booking
- Marketplace
- Standards
---
