---
api_specs:
- filename: totalis-api-keys-api-openapi.yml
  format: yaml
  label: Totalis API Keys API
  slug: totalis-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalis/openapi/totalis-api-keys-api-openapi.yml
- filename: totalis-markets-api-openapi.yml
  format: yaml
  label: Totalis Markets API
  slug: totalis-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalis/openapi/totalis-markets-api-openapi.yml
- filename: totalis-portfolio-api-openapi.yml
  format: yaml
  label: Totalis Portfolio API
  slug: totalis-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalis/openapi/totalis-portfolio-api-openapi.yml
- filename: totalis-user-api-openapi.yml
  format: yaml
  label: Totalis User API
  slug: totalis-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalis/openapi/totalis-user-api-openapi.yml
- filename: totalis-vault-api-openapi.yml
  format: yaml
  label: Totalis Vault API
  slug: totalis-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalis/openapi/totalis-vault-api-openapi.yml
- filename: totalis-webhooks-api-openapi.yml
  format: yaml
  label: Totalis Webhooks API
  slug: totalis-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalis/openapi/totalis-webhooks-api-openapi.yml
- filename: totalis-rfqs-api-openapi.yml
  format: yaml
  label: Totalis RF Qs API
  slug: totalis-rfqs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalis/openapi/totalis-rfqs-api-openapi.yml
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
  domain: totalis.trade
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 12 02:49:42 2027 GMT
  host: www.totalis.trade
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 19:13:28 2027 GMT
  host: docs.totalis.trade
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
- cert_expires: Feb 10 18:33:56 2027 GMT
  host: api.totalis.trade
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Totalis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Totalis, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Totalis
provider_slug: totalis
slug: totalis-domain-security
source_filename: totalis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.totalis.trade\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 02:49:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.totalis.trade\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 19:13:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.totalis.trade\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 18:33:56 2027 GMT\n  hsts: false\ndomains:\n- domain: totalis.trade\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/totalis/security/totalis-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Prediction Markets
- Derivatives
- Parlays
- Trading
- RFQ
- Solana
- Web3
- Market Data
- Webhook
- Real-Time
- Cryptocurrency
---
