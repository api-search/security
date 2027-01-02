---
api_specs:
- filename: optimistic-etherscan-accounts-api-openapi.yml
  format: yaml
  label: Optimism Etherscan Accounts API
  slug: optimistic-etherscan-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optimistic-etherscan/openapi/optimistic-etherscan-accounts-api-openapi.yml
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
  domain: etherscan.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 06:19:28 2027 GMT
  host: optimistic.etherscan.io
  hsts: null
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
- host: docs.optimism.etherscan.io
  https: false
  https_record:
    present: false
- cert_expires: Feb 14 06:19:28 2027 GMT
  host: api-optimistic.etherscan.io
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Optimism Etherscan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Optimism Etherscan, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Optimism Etherscan
provider_slug: optimistic-etherscan
slug: optimistic-etherscan-domain-security
source_filename: optimistic-etherscan-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: optimistic.etherscan.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 06:19:28 2027 GMT\n  hsts: null\n- host: docs.optimism.etherscan.io\n  https_record:\n    present: false\n  https: false\n- host: api-optimistic.etherscan.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 06:19:28 2027 GMT\n  hsts: null\ndomains:\n- domain: etherscan.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/optimistic-etherscan/security/optimistic-etherscan-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Blockchain
- Optimism
- Layer 2
- Ethereum
- EVM
- Web3
- Cryptocurrency
---
