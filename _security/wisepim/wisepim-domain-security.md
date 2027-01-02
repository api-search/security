---
api_specs:
- filename: wisepim-gtin-api-openapi.yml
  format: yaml
  label: WISEPIM Open Data API GTIN API
  slug: wisepim-gtin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wisepim/openapi/wisepim-gtin-api-openapi.yml
- filename: wisepim-hs-codes-api-openapi.yml
  format: yaml
  label: WISEPIM Open Data API HS codes API
  slug: wisepim-hs-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wisepim/openapi/wisepim-hs-codes-api-openapi.yml
- filename: wisepim-marketplace-fees-api-openapi.yml
  format: yaml
  label: WISEPIM Open Data API Marketplace fees API
  slug: wisepim-marketplace-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wisepim/openapi/wisepim-marketplace-fees-api-openapi.yml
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
  domain: wisepim.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 21:18:55 2027 GMT
  host: wisepim.com
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WISEPIM Open Data API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WISEPIM Open Data API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: WISEPIM Open Data API
provider_slug: wisepim
slug: wisepim-domain-security
source_filename: wisepim-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wisepim.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 21:18:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wisepim.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wisepim/security/wisepim-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Product Information Management
- Artificial Intelligence
- E-Commerce
- Catalog Enrichment
- Translation
- Wholesale
- Retail
---
