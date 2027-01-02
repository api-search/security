---
api_specs:
- filename: airdna-market-data-api-openapi.yml
  format: yaml
  label: AirDNA Market Data API
  slug: airdna-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airdna/openapi/airdna-market-data-api-openapi.yml
- filename: airdna-smart-rates-api-openapi.yml
  format: yaml
  label: AirDNA Smart Rates API
  slug: airdna-smart-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airdna/openapi/airdna-smart-rates-api-openapi.yml
- filename: airdna-listing-data-api-openapi.yml
  format: yaml
  label: AirDNA Listing Data API
  slug: airdna-listing-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airdna/openapi/airdna-listing-data-api-openapi.yml
- filename: airdna-rentalizer-data-api-openapi.yml
  format: yaml
  label: AirDNA Rentalizer Data API
  slug: airdna-rentalizer-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airdna/openapi/airdna-rentalizer-data-api-openapi.yml
- filename: airdna-rentalizer-summary-data-api-openapi.yml
  format: yaml
  label: AirDNA Rentalizer Summary Data API
  slug: airdna-rentalizer-summary-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airdna/openapi/airdna-rentalizer-summary-data-api-openapi.yml
- filename: airdna-submarket-data-api-openapi.yml
  format: yaml
  label: AirDNA Submarket Data API
  slug: airdna-submarket-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airdna/openapi/airdna-submarket-data-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: airdna.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - postman
  - slack
  - stripe
  - twilio
hosts:
- cert_expires: Feb  9 06:34:39 2027 GMT
  host: www.airdna.co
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
- cert_expires: Feb  9 06:34:39 2027 GMT
  host: docs.airdna.co
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  9 23:59:59 2027 GMT
  host: api.airdna.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AirDNA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AirDNA, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AirDNA
provider_slug: airdna
slug: airdna-domain-security
source_filename: airdna-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.airdna.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 06:34:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.airdna.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 06:34:39 2027 GMT\n  hsts: false\n- host: api.airdna.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: airdna.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - postman\n  - slack\n  - stripe\n  - twilio\n  mx: 5\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/airdna/security/airdna-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Short-Term Rental
- Vacation Rentals
- Market Data
- Real Estate
- Analytics
---
