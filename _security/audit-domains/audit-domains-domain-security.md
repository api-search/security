---
api_specs:
- filename: audit-domains-account-api-openapi.yml
  format: yaml
  label: audit.domains Account API
  slug: audit-domains-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audit-domains/openapi/audit-domains-account-api-openapi.yml
- filename: audit-domains-appraisals-api-openapi.yml
  format: yaml
  label: audit.domains Appraisals API
  slug: audit-domains-appraisals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audit-domains/openapi/audit-domains-appraisals-api-openapi.yml
- filename: audit-domains-bulk-api-openapi.yml
  format: yaml
  label: audit.domains Bulk API
  slug: audit-domains-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audit-domains/openapi/audit-domains-bulk-api-openapi.yml
- filename: audit-domains-sales-api-openapi.yml
  format: yaml
  label: audit.domains Sales API
  slug: audit-domains-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audit-domains/openapi/audit-domains-sales-api-openapi.yml
- filename: audit-domains-domains-api-openapi.yml
  format: yaml
  label: audit.domains Domain Reports API
  slug: audit-domains-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audit-domains/openapi/audit-domains-domains-api-openapi.yml
- filename: audit-domains-expiring-api-openapi.yml
  format: yaml
  label: audit.domains Expiring Domains API
  slug: audit-domains-expiring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audit-domains/openapi/audit-domains-expiring-api-openapi.yml
- filename: audit-domains-awards-api-openapi.yml
  format: yaml
  label: audit.domains Government Awards API
  slug: audit-domains-awards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audit-domains/openapi/audit-domains-awards-api-openapi.yml
- filename: audit-domains-catalog-api-openapi.yml
  format: yaml
  label: audit.domains Government Catalog API
  slug: audit-domains-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audit-domains/openapi/audit-domains-catalog-api-openapi.yml
- filename: audit-domains-packets-api-openapi.yml
  format: yaml
  label: audit.domains Government Award Packets API
  slug: audit-domains-packets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audit-domains/openapi/audit-domains-packets-api-openapi.yml
- filename: audit-domains-wallet-api-openapi.yml
  format: yaml
  label: audit.domains Government Wallet API
  slug: audit-domains-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audit-domains/openapi/audit-domains-wallet-api-openapi.yml
- filename: audit-domains-watch-api-openapi.yml
  format: yaml
  label: audit.domains Watch API
  slug: audit-domains-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audit-domains/openapi/audit-domains-watch-api-openapi.yml
- filename: audit-domains-market-events-asyncapi.yml
  format: yaml
  label: audit.domains Marketplace Change Feed
  slug: audit-domains-market-events-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/audit-domains/asyncapi/audit-domains-market-events-asyncapi.yml
- filename: audit-domains-machine-api-openapi.yml
  format: yaml
  label: audit.domains Machine API
  slug: audit-domains-machine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audit-domains/openapi/audit-domains-machine-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: audit.domains
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 06:59:08 2027 GMT
  host: audit.domains
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: audit.domains Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for audit.domains, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: audit.domains
provider_slug: audit-domains
slug: audit-domains-domain-security
source_filename: audit-domains-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: audit.domains\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 06:59:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: audit.domains\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/audit-domains/security/audit-domains-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Domain
- Valuation
- Analytics
- Portfolio
- Domain Appraisal
- Marketplace
- Valuation Tools
- Verifiable Certificates
- x402
- MCP
- AI Agents
---
