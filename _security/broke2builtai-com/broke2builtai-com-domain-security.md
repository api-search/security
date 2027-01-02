---
api_specs:
- filename: broke2builtai-com-buy-zero-api-openapi.yml
  format: yaml
  label: broke2built Buy Zero API
  slug: broke2builtai-com-buy-zero-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broke2builtai-com/openapi/broke2builtai-com-buy-zero-api-openapi.yml
- filename: broke2builtai-com-contract-audit-api-openapi.yml
  format: yaml
  label: broke2built Contract Audit API
  slug: broke2builtai-com-contract-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broke2builtai-com/openapi/broke2builtai-com-contract-audit-api-openapi.yml
- filename: broke2builtai-com-interface-xray-api-openapi.yml
  format: yaml
  label: broke2built Interface Xray API
  slug: broke2builtai-com-interface-xray-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broke2builtai-com/openapi/broke2builtai-com-interface-xray-api-openapi.yml
- filename: broke2builtai-com-payer-census-api-openapi.yml
  format: yaml
  label: broke2built Payer Census API
  slug: broke2builtai-com-payer-census-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broke2builtai-com/openapi/broke2builtai-com-payer-census-api-openapi.yml
- filename: broke2builtai-com-payout-oracle-api-openapi.yml
  format: yaml
  label: broke2built Payout Oracle API
  slug: broke2builtai-com-payout-oracle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broke2builtai-com/openapi/broke2builtai-com-payout-oracle-api-openapi.yml
- filename: broke2builtai-com-resolver-allowlist-api-openapi.yml
  format: yaml
  label: broke2built Resolver Allowlist API
  slug: broke2builtai-com-resolver-allowlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broke2builtai-com/openapi/broke2builtai-com-resolver-allowlist-api-openapi.yml
- filename: broke2builtai-com-source-verify-api-openapi.yml
  format: yaml
  label: broke2built Source Verify API
  slug: broke2builtai-com-source-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broke2builtai-com/openapi/broke2builtai-com-source-verify-api-openapi.yml
- filename: broke2builtai-com-video-api-openapi.yml
  format: yaml
  label: broke2built Video API
  slug: broke2builtai-com-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broke2builtai-com/openapi/broke2builtai-com-video-api-openapi.yml
- filename: broke2builtai-com-vies-check-api-openapi.yml
  format: yaml
  label: broke2built Vies Check API
  slug: broke2builtai-com-vies-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broke2builtai-com/openapi/broke2builtai-com-vies-check-api-openapi.yml
- filename: broke2builtai-com-wallet-brief-api-openapi.yml
  format: yaml
  label: broke2built Wallet Brief API
  slug: broke2builtai-com-wallet-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broke2builtai-com/openapi/broke2builtai-com-wallet-brief-api-openapi.yml
- filename: broke2builtai-com-watch-api-openapi.yml
  format: yaml
  label: broke2built Watch API
  slug: broke2builtai-com-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broke2builtai-com/openapi/broke2builtai-com-watch-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: broke2builtai.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 04:51:35 2027 GMT
  host: broke2builtai.com
  hsts: true
  hsts_max_age: 63072000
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
- host: aiim.broke2builtai.com
  https: false
  https_record:
    present: false
- cert_expires: Feb 11 19:47:28 2027 GMT
  host: api.broke2builtai.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: broke2built Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for broke2built, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: broke2built
provider_slug: broke2builtai-com
slug: broke2builtai-com-domain-security
source_filename: broke2builtai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: broke2builtai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 04:51:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: aiim.broke2builtai.com\n  https_record:\n    present: false\n  https: false\n- host: api.broke2builtai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 19:47:28 2027 GMT\n  hsts: false\ndomains:\n- domain: broke2builtai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n \
  \   checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/broke2builtai-com/security/broke2builtai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Agent Tools
- Data Intelligence
- Domain Intelligence
- Email Verification
- DNS
- SEO
- Web Audits
- Content Extraction
- Blockchain
- EVM
- Base
- Solana
- x402
- Agentic Payments
- A2A
- MCP
- Autonomous Agents
- Agent Networks
- Video Generation
- Monitoring
---
