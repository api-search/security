---
api_specs:
- filename: blackbird-app-api-openapi.yml
  format: yaml
  label: Blackbird App API
  slug: blackbird-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackbird/openapi/blackbird-app-api-openapi.yml
- filename: blackbird-challenges-api-openapi.yml
  format: yaml
  label: Blackbird Challenges API
  slug: blackbird-challenges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackbird/openapi/blackbird-challenges-api-openapi.yml
- filename: blackbird-check-ins-api-openapi.yml
  format: yaml
  label: Blackbird Check-ins API
  slug: blackbird-check-ins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackbird/openapi/blackbird-check-ins-api-openapi.yml
- filename: blackbird-locations-api-openapi.yml
  format: yaml
  label: Blackbird Locations API
  slug: blackbird-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackbird/openapi/blackbird-locations-api-openapi.yml
- filename: blackbird-memberships-api-openapi.yml
  format: yaml
  label: Blackbird Memberships API
  slug: blackbird-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackbird/openapi/blackbird-memberships-api-openapi.yml
- filename: blackbird-payments-api-openapi.yml
  format: yaml
  label: Blackbird Payments API
  slug: blackbird-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackbird/openapi/blackbird-payments-api-openapi.yml
- filename: blackbird-restaurants-api-openapi.yml
  format: yaml
  label: Blackbird Restaurants API
  slug: blackbird-restaurants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackbird/openapi/blackbird-restaurants-api-openapi.yml
- filename: blackbird-rewards-api-openapi.yml
  format: yaml
  label: Blackbird Rewards API
  slug: blackbird-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackbird/openapi/blackbird-rewards-api-openapi.yml
- filename: blackbird-specials-api-openapi.yml
  format: yaml
  label: Blackbird Specials API
  slug: blackbird-specials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackbird/openapi/blackbird-specials-api-openapi.yml
- filename: blackbird-users-api-openapi.yml
  format: yaml
  label: Blackbird Users API
  slug: blackbird-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackbird/openapi/blackbird-users-api-openapi.yml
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
  domain: blackbird.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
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
  domain: flynet.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 13 08:33:24 2027 GMT
  host: blackbird.xyz
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 08:55:55 2027 GMT
  host: docs.flynet.org
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar 16 23:59:59 2027 GMT
  host: api.blackbird.xyz
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Blackbird Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blackbird, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Blackbird
provider_slug: blackbird
slug: blackbird-domain-security
source_filename: blackbird-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blackbird.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 08:33:24 2027 GMT\n  hsts: false\n- host: docs.flynet.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 08:55:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.blackbird.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: blackbird.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: flynet.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blackbird/security/blackbird-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Restaurant
- Loyalty
- Payments
- Dining
- Membership
- Cryptocurrency
- Blockchain
- Web3
---
