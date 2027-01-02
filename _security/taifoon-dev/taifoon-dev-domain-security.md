---
api_specs:
- filename: taifoon-dev-agents-api-openapi.yml
  format: yaml
  label: Taifoon Agents API
  slug: taifoon-dev-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-dev/openapi/taifoon-dev-agents-api-openapi.yml
- filename: taifoon-dev-bridge-api-openapi.yml
  format: yaml
  label: Taifoon Bridge API
  slug: taifoon-dev-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-dev/openapi/taifoon-dev-bridge-api-openapi.yml
- filename: taifoon-dev-chain-api-openapi.yml
  format: yaml
  label: Taifoon Chain API
  slug: taifoon-dev-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-dev/openapi/taifoon-dev-chain-api-openapi.yml
- filename: taifoon-dev-commerce-api-openapi.yml
  format: yaml
  label: Taifoon Commerce API
  slug: taifoon-dev-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-dev/openapi/taifoon-dev-commerce-api-openapi.yml
- filename: taifoon-dev-jev-api-openapi.yml
  format: yaml
  label: Taifoon Jev API
  slug: taifoon-dev-jev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-dev/openapi/taifoon-dev-jev-api-openapi.yml
- filename: taifoon-dev-pipe-api-openapi.yml
  format: yaml
  label: Taifoon Pipe API
  slug: taifoon-dev-pipe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-dev/openapi/taifoon-dev-pipe-api-openapi.yml
- filename: taifoon-dev-proof-api-openapi.yml
  format: yaml
  label: Taifoon Proof API
  slug: taifoon-dev-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-dev/openapi/taifoon-dev-proof-api-openapi.yml
- filename: taifoon-dev-root-api-openapi.yml
  format: yaml
  label: Taifoon Root API
  slug: taifoon-dev-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-dev/openapi/taifoon-dev-root-api-openapi.yml
- filename: taifoon-dev-routes-api-openapi.yml
  format: yaml
  label: Taifoon Routes API
  slug: taifoon-dev-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-dev/openapi/taifoon-dev-routes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: taifoon.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: taifoon.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  5 08:51:32 2027 GMT
  host: www.taifoon.io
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
- cert_expires: Feb  7 12:19:59 2027 GMT
  host: coord.taifoon.dev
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
- cert_expires: Feb  7 12:19:59 2027 GMT
  host: api.taifoon.dev
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Taifoon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Taifoon, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Taifoon
provider_slug: taifoon-dev
slug: taifoon-dev-domain-security
source_filename: taifoon-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.taifoon.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 08:51:32 2027 GMT\n  hsts: false\n- host: coord.taifoon.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 12:19:59 2027 GMT\n  hsts: false\n- host: api.taifoon.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 12:19:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: taifoon.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n\
  \  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n- domain: taifoon.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taifoon-dev/security/taifoon-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Agent Coordination
- Blockchain
- Cross-Chain Proofs
- MCP
- A2A
- x402
---
