---
api_specs:
- filename: bjs-wholesale-club-clubs-api-openapi.yml
  format: yaml
  label: BJ's Wholesale Club Clubs API
  slug: bjs-wholesale-club-clubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bjs-wholesale-club/openapi/bjs-wholesale-club-clubs-api-openapi.yml
- filename: bjs-wholesale-club-inventory-api-openapi.yml
  format: yaml
  label: BJ's Wholesale Club Inventory API
  slug: bjs-wholesale-club-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bjs-wholesale-club/openapi/bjs-wholesale-club-inventory-api-openapi.yml
- filename: bjs-wholesale-club-membership-api-openapi.yml
  format: yaml
  label: BJ's Wholesale Club Membership API
  slug: bjs-wholesale-club-membership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bjs-wholesale-club/openapi/bjs-wholesale-club-membership-api-openapi.yml
- filename: bjs-wholesale-club-orders-api-openapi.yml
  format: yaml
  label: BJ's Wholesale Club Orders API
  slug: bjs-wholesale-club-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bjs-wholesale-club/openapi/bjs-wholesale-club-orders-api-openapi.yml
- filename: bjs-wholesale-club-products-api-openapi.yml
  format: yaml
  label: BJ's Wholesale Club Products API
  slug: bjs-wholesale-club-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bjs-wholesale-club/openapi/bjs-wholesale-club-products-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bjs.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: May 26 23:59:59 2027 GMT
  host: www.bjs.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 26 23:59:59 2027 GMT
  host: api.bjs.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BJ's Wholesale Club Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BJ''s Wholesale Club, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: BJ's Wholesale Club
provider_slug: bjs-wholesale-club
slug: bjs-wholesale-club-domain-security
source_filename: bjs-wholesale-club-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bjs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 26 23:59:59 2027 GMT\n  hsts: null\n- host: api.bjs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: bjs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bjs-wholesale-club/security/bjs-wholesale-club-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- E-Commerce
- Membership
- Retail
- Wholesale
---
