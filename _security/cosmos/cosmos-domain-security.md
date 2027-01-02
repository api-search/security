---
api_specs:
- filename: cosmos-query-api-openapi.yml
  format: yaml
  label: Cosmos Query API
  slug: cosmos-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmos/openapi/cosmos-query-api-openapi.yml
- filename: cosmos-service-api-openapi.yml
  format: yaml
  label: Cosmos Service API
  slug: cosmos-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmos/openapi/cosmos-service-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: cosmos.network
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 20:16:15 2027 GMT
  host: cosmos.network
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 29 16:19:26 2027 GMT
  host: docs.cosmos.network
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 00:50:14 2027 GMT
  host: lcd.cosmos.network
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
name: Cosmos Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cosmos, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Cosmos
provider_slug: cosmos
slug: cosmos-domain-security
source_filename: cosmos-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cosmos.network\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 20:16:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.cosmos.network\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 16:19:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: lcd.cosmos.network\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 00:50:14 2027 GMT\n  hsts: null\ndomains:\n- domain: cosmos.network\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cosmos/security/cosmos-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Blockchain
- Cosmos
- IBC
- Staking
- Governance
- DeFi
- Web3
---
