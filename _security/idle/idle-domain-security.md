---
api_specs:
- filename: idle-pools-api-openapi.yml
  format: yaml
  label: Idle Finance Pools API
  slug: idle-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idle/openapi/idle-pools-api-openapi.yml
- filename: idle-rates-api-openapi.yml
  format: yaml
  label: Idle Finance Rates API
  slug: idle-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idle/openapi/idle-rates-api-openapi.yml
- filename: idle-tvl-api-openapi.yml
  format: yaml
  label: Idle Finance TVL API
  slug: idle-tvl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idle/openapi/idle-tvl-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: idle.finance
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 26 13:20:25 2027 GMT
  host: idle.finance
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 16:25:59 2027 GMT
  host: docs.idle.finance
  hsts: true
  hsts_max_age: 31536000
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
- host: api-zkevm.idle.finance
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Idle Finance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Idle Finance, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Idle Finance
provider_slug: idle
slug: idle-domain-security
source_filename: idle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: idle.finance\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 13:20:25 2027 GMT\n  hsts: false\n- host: docs.idle.finance\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 16:25:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-zkevm.idle.finance\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: idle.finance\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/idle/security/idle-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- DeFi
- Yield Optimization
- Finance
- Cryptocurrency
- Staking
- Governance
- TVL
- APY
---
