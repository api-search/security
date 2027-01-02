---
api_specs:
- filename: restaurant-brands-loyalty-api-openapi.yml
  format: yaml
  label: Restaurant Brands International Loyalty API
  slug: restaurant-brands-loyalty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restaurant-brands/openapi/restaurant-brands-loyalty-api-openapi.yml
- filename: restaurant-brands-menus-api-openapi.yml
  format: yaml
  label: Restaurant Brands International Menus API
  slug: restaurant-brands-menus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restaurant-brands/openapi/restaurant-brands-menus-api-openapi.yml
- filename: restaurant-brands-orders-api-openapi.yml
  format: yaml
  label: Restaurant Brands International Orders API
  slug: restaurant-brands-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restaurant-brands/openapi/restaurant-brands-orders-api-openapi.yml
- filename: restaurant-brands-stores-api-openapi.yml
  format: yaml
  label: Restaurant Brands International Stores API
  slug: restaurant-brands-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restaurant-brands/openapi/restaurant-brands-stores-api-openapi.yml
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
  domain: rbi.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - notion
  - openai
  - slack
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rbictg.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 13:25:28 2027 GMT
  host: www.rbi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: bk-partners.rbictg.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 23:59:59 2027 GMT
  host: sandbox-bk-partners.rbictg.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Restaurant Brands International Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Restaurant Brands International, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Restaurant Brands International
provider_slug: restaurant-brands
slug: restaurant-brands-domain-security
source_filename: restaurant-brands-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rbi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 13:25:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: bk-partners.rbictg.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: null\n- host: sandbox-bk-partners.rbictg.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: rbi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  mx: 2\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: rbictg.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/restaurant-brands/security/restaurant-brands-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fortune 500
- Franchising
- Hospitality
- NYSE QSR
- Quick Service Restaurant
- Restaurant
---
