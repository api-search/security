---
api_specs:
- filename: exponential-agent-api-openapi.yml
  format: yaml
  label: Exponential Agent API
  slug: exponential-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exponential/openapi/exponential-agent-api-openapi.yml
- filename: exponential-history-api-openapi.yml
  format: yaml
  label: Exponential History API
  slug: exponential-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exponential/openapi/exponential-history-api-openapi.yml
- filename: exponential-performance-api-openapi.yml
  format: yaml
  label: Exponential Performance API
  slug: exponential-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exponential/openapi/exponential-performance-api-openapi.yml
- filename: exponential-public-api-openapi.yml
  format: yaml
  label: Exponential Public API
  slug: exponential-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exponential/openapi/exponential-public-api-openapi.yml
- filename: exponential-vault-api-openapi.yml
  format: yaml
  label: Exponential Vault API
  slug: exponential-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exponential/openapi/exponential-vault-api-openapi.yml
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
  domain: exponential.fi
  mta_sts: false
  mx: 6
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: yo.xyz
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 00:53:30 2027 GMT
  host: exponential.fi
  hsts: null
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
- cert_expires: Mar  5 20:34:35 2027 GMT
  host: docs.yo.xyz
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
- cert_expires: Jan 21 08:07:43 2027 GMT
  host: risk.yo.xyz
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
name: Exponential Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Exponential, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Exponential
provider_slug: exponential
slug: exponential-domain-security
source_filename: exponential-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: exponential.fi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 00:53:30 2027 GMT\n  hsts: null\n- host: docs.yo.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 20:34:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: risk.yo.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 08:07:43 2027 GMT\n  hsts: null\ndomains:\n- domain: exponential.fi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - anthropic\n  - google\n \
  \ mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: yo.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/exponential/security/exponential-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- DeFi
- Decentralized Finance
- Yield
- Yield Optimizer
- Vault
- ERC-4626
- Cross-Chain
- Blockchain
- Cryptocurrency
- Risk Management
- Risk Ratings
- Agents
- x402
- Web3
---
