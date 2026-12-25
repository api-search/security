---
api_specs:
- filename: skip-money-fungible-api-openapi.yml
  format: yaml
  label: Skip Fungible API
  slug: skip-money-fungible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skip-money/openapi/skip-money-fungible-api-openapi.yml
- filename: skip-money-info-api-openapi.yml
  format: yaml
  label: Skip Info API
  slug: skip-money-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skip-money/openapi/skip-money-info-api-openapi.yml
- filename: skip-money-transaction-api-openapi.yml
  format: yaml
  label: Skip Transaction API
  slug: skip-money-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skip-money/openapi/skip-money-transaction-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: skip.money
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Mar 21 19:52:19 2027 GMT
  host: skip.money
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Skip Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Skip, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Skip
provider_slug: skip-money
slug: skip-money-domain-security
source_filename: skip-money-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skip.money\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 19:52:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: skip.money\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - notion\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skip-money/security/skip-money-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Blockchain
- Cosmos
- Cross-Chain
- Interoperability
- DeFi
- Oracles
- Web3
---
