---
api_specs:
- filename: perpfinder-com-costs-api-openapi.yml
  format: yaml
  label: PerpFinder Costs API
  slug: perpfinder-com-costs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perpfinder-com/openapi/perpfinder-com-costs-api-openapi.yml
- filename: perpfinder-com-fees-api-openapi.yml
  format: yaml
  label: PerpFinder Fees API
  slug: perpfinder-com-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perpfinder-com/openapi/perpfinder-com-fees-api-openapi.yml
- filename: perpfinder-com-funding-api-openapi.yml
  format: yaml
  label: PerpFinder Funding API
  slug: perpfinder-com-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perpfinder-com/openapi/perpfinder-com-funding-api-openapi.yml
- filename: perpfinder-com-liquidations-api-openapi.yml
  format: yaml
  label: PerpFinder Liquidations API
  slug: perpfinder-com-liquidations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perpfinder-com/openapi/perpfinder-com-liquidations-api-openapi.yml
- filename: perpfinder-com-meta-api-openapi.yml
  format: yaml
  label: PerpFinder Meta API
  slug: perpfinder-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perpfinder-com/openapi/perpfinder-com-meta-api-openapi.yml
- filename: perpfinder-com-mica-api-openapi.yml
  format: yaml
  label: PerpFinder Mi CA API
  slug: perpfinder-com-mica-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perpfinder-com/openapi/perpfinder-com-mica-api-openapi.yml
- filename: perpfinder-com-options-api-openapi.yml
  format: yaml
  label: PerpFinder Options API
  slug: perpfinder-com-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perpfinder-com/openapi/perpfinder-com-options-api-openapi.yml
- filename: perpfinder-com-volume-api-openapi.yml
  format: yaml
  label: PerpFinder Volume API
  slug: perpfinder-com-volume-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perpfinder-com/openapi/perpfinder-com-volume-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: perpfinder.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 29 18:06:45 2027 GMT
  host: perpfinder.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PerpFinder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PerpFinder, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: PerpFinder
provider_slug: perpfinder-com
slug: perpfinder-com-domain-security
source_filename: perpfinder-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: perpfinder.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 18:06:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: perpfinder.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/perpfinder-com/security/perpfinder-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Cryptocurrency
- Derivatives
- Perpetual Futures
- Market Data
- Research
---
