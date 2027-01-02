---
api_specs:
- filename: project-account-api-openapi.yml
  format: yaml
  label: Project Ø Account API
  slug: project-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-account-api-openapi.yml
- filename: project-activity-api-openapi.yml
  format: yaml
  label: Project Ø Activity API
  slug: project-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-activity-api-openapi.yml
- filename: project-banks-api-openapi.yml
  format: yaml
  label: Project Ø Banks API
  slug: project-banks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-banks-api-openapi.yml
- filename: project-get-started-api-openapi.yml
  format: yaml
  label: Project Ø Get Started API
  slug: project-get-started-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-get-started-api-openapi.yml
- filename: project-health-api-openapi.yml
  format: yaml
  label: Project Ø Health API
  slug: project-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-health-api-openapi.yml
- filename: project-history-api-openapi.yml
  format: yaml
  label: Project Ø History API
  slug: project-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-history-api-openapi.yml
- filename: project-notifications-api-openapi.yml
  format: yaml
  label: Project Ø Notifications API
  slug: project-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-notifications-api-openapi.yml
- filename: project-strategies-api-openapi.yml
  format: yaml
  label: Project Ø Strategies API
  slug: project-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-strategies-api-openapi.yml
- filename: project-summary-api-openapi.yml
  format: yaml
  label: Project Ø Summary API
  slug: project-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-summary-api-openapi.yml
- filename: project-tx-api-openapi.yml
  format: yaml
  label: Project Ø Tx API
  slug: project-tx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-tx-api-openapi.yml
- filename: project-vaults-api-openapi.yml
  format: yaml
  label: Project Ø Vaults API
  slug: project-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-vaults-api-openapi.yml
- filename: project-wallet-api-openapi.yml
  format: yaml
  label: Project Ø Wallet API
  slug: project-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-wallet-api-openapi.yml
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
  domain: 0.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 18:17:07 2027 GMT
  host: www.0.xyz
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Project Ø Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Project Ø, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Project Ø
provider_slug: project
slug: project-domain-security
source_filename: project-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.0.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 18:17:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: 0.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/project/security/project-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- DeFi
- Solana
- Lending
- Borrowing
- Prime Brokerage
- Cryptocurrency
- MCP
- x402
- Agents
---
