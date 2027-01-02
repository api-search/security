---
api_specs:
- filename: allium-explorer-api-openapi.yml
  format: yaml
  label: Allium Explorer API
  slug: allium-explorer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allium/openapi/allium-explorer-api-openapi.yml
- filename: allium-ping-api-openapi.yml
  format: yaml
  label: Allium Ping API
  slug: allium-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allium/openapi/allium-ping-api-openapi.yml
- filename: allium-polygon-api-openapi.yml
  format: yaml
  label: Allium Polygon API
  slug: allium-polygon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allium/openapi/allium-polygon-api-openapi.yml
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
  domain: allium.so
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
  - openai
  - slack
hosts:
- cert_expires: Feb 14 04:08:24 2027 GMT
  host: allium.so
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
- cert_expires: Feb 14 09:34:35 2027 GMT
  host: docs.allium.so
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
- cert_expires: Feb 14 09:34:35 2027 GMT
  host: api.allium.so
  hsts: null
  https: true
  https_record:
    alpn:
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
name: Allium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Allium, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Allium
provider_slug: allium
slug: allium-domain-security
source_filename: allium-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: allium.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 04:08:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.allium.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 09:34:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.allium.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 09:34:35 2027 GMT\n  hsts: null\ndomains:\n- domain: allium.so\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n\
  \  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/allium/security/allium-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data Analytics
- Blockchain
- Cryptocurrency
- Web3
- Data Infrastructure
- Real-Time Data
- Stablecoins
- DeFi
- Machine Payments
---
