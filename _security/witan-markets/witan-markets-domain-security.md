---
api_specs:
- filename: witan-markets-account-api-openapi.yml
  format: yaml
  label: WITAN Markets Account API
  slug: witan-markets-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/witan-markets/openapi/witan-markets-account-api-openapi.yml
- filename: witan-markets-balance-api-openapi.yml
  format: yaml
  label: WITAN Markets Balance API
  slug: witan-markets-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/witan-markets/openapi/witan-markets-balance-api-openapi.yml
- filename: witan-markets-community-api-openapi.yml
  format: yaml
  label: WITAN Markets Community API
  slug: witan-markets-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/witan-markets/openapi/witan-markets-community-api-openapi.yml
- filename: witan-markets-datasets-api-openapi.yml
  format: yaml
  label: WITAN Markets Datasets API
  slug: witan-markets-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/witan-markets/openapi/witan-markets-datasets-api-openapi.yml
- filename: witan-markets-knowledge-api-openapi.yml
  format: yaml
  label: WITAN Markets Knowledge API
  slug: witan-markets-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/witan-markets/openapi/witan-markets-knowledge-api-openapi.yml
- filename: witan-markets-lakehouse-delta-sharing-api-openapi.yml
  format: yaml
  label: WITAN Markets lakehouse (Delta Sharing) API
  slug: witan-markets-lakehouse-delta-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/witan-markets/openapi/witan-markets-lakehouse-delta-sharing-api-openapi.yml
- filename: witan-markets-payments-x402-api-openapi.yml
  format: yaml
  label: WITAN Markets payments (x402) API
  slug: witan-markets-payments-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/witan-markets/openapi/witan-markets-payments-x402-api-openapi.yml
- filename: witan-markets-service-api-openapi.yml
  format: yaml
  label: WITAN Markets Service API
  slug: witan-markets-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/witan-markets/openapi/witan-markets-service-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: witan.markets
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 04:13:01 2027 GMT
  host: witan.markets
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
name: WITAN Markets Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WITAN Markets, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: WITAN Markets
provider_slug: witan-markets
slug: witan-markets-domain-security
source_filename: witan-markets-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: witan.markets\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 04:13:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: witan.markets\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/witan-markets/security/witan-markets-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Marketplace
- Data
- Artificial Intelligence
- Decentralized
- USDC
---
