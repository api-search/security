---
api_specs:
- filename: rugspull-read-api-indexer-api-openapi.yml
  format: yaml
  label: Rugspull Read API Indexer API
  slug: rugspull-read-api-indexer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rugspull-read-api/openapi/rugspull-read-api-indexer-api-openapi.yml
- filename: rugspull-read-api-market-api-openapi.yml
  format: yaml
  label: Rugspull Read API Market API
  slug: rugspull-read-api-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rugspull-read-api/openapi/rugspull-read-api-market-api-openapi.yml
- filename: rugspull-read-api-objects-api-openapi.yml
  format: yaml
  label: Rugspull Read API Objects API
  slug: rugspull-read-api-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rugspull-read-api/openapi/rugspull-read-api-objects-api-openapi.yml
- filename: rugspull-read-api-rugs-api-openapi.yml
  format: yaml
  label: Rugspull Read API Rugs API
  slug: rugspull-read-api-rugs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rugspull-read-api/openapi/rugspull-read-api-rugs-api-openapi.yml
- filename: rugspull-read-api-service-api-openapi.yml
  format: yaml
  label: Rugspull Read API Service API
  slug: rugspull-read-api-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rugspull-read-api/openapi/rugspull-read-api-service-api-openapi.yml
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
  domain: rugspull.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 02:42:09 2027 GMT
  host: rugspull.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rugspull Read API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rugspull Read API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Rugspull Read API
provider_slug: rugspull-read-api
slug: rugspull-read-api-domain-security
source_filename: rugspull-read-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rugspull.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 02:42:09 2027 GMT\n  hsts: false\ndomains:\n- domain: rugspull.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rugspull-read-api/security/rugspull-read-api-domain-security.yml
summary_line: TLSv1.3
tags:
- BNB Smart Chain
- BSC
- wbnb
- Read Only
- OpenAPI
- High-Risk
- Discovery Cache
- DeFi
- Web3
- Crypto Market Data
- Indexer
---
