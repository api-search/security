---
api_specs:
- filename: madebydevx-com-credit-api-openapi.yml
  format: yaml
  label: DevX Credit API
  slug: madebydevx-com-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madebydevx-com/openapi/madebydevx-com-credit-api-openapi.yml
- filename: madebydevx-com-ensure-api-openapi.yml
  format: yaml
  label: DevX Ensure API
  slug: madebydevx-com-ensure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madebydevx-com/openapi/madebydevx-com-ensure-api-openapi.yml
- filename: madebydevx-com-gas-api-openapi.yml
  format: yaml
  label: DevX Gas API
  slug: madebydevx-com-gas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madebydevx-com/openapi/madebydevx-com-gas-api-openapi.yml
- filename: madebydevx-com-health-api-openapi.yml
  format: yaml
  label: DevX Health API
  slug: madebydevx-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madebydevx-com/openapi/madebydevx-com-health-api-openapi.yml
- filename: madebydevx-com-order-api-openapi.yml
  format: yaml
  label: DevX Order API
  slug: madebydevx-com-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madebydevx-com/openapi/madebydevx-com-order-api-openapi.yml
- filename: madebydevx-com-quote-api-openapi.yml
  format: yaml
  label: DevX Quote API
  slug: madebydevx-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madebydevx-com/openapi/madebydevx-com-quote-api-openapi.yml
- filename: madebydevx-com-status-api-openapi.yml
  format: yaml
  label: DevX Status API
  slug: madebydevx-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madebydevx-com/openapi/madebydevx-com-status-api-openapi.yml
- filename: madebydevx-com-wallet-api-openapi.yml
  format: yaml
  label: DevX Wallet API
  slug: madebydevx-com-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madebydevx-com/openapi/madebydevx-com-wallet-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: madebydevx.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 01:06:48 2027 GMT
  host: madebydevx.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DevX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DevX, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: DevX
provider_slug: madebydevx-com
slug: madebydevx-com-domain-security
source_filename: madebydevx-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: madebydevx.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 01:06:48 2027 GMT\n  hsts: false\ndomains:\n- domain: madebydevx.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/madebydevx-com/security/madebydevx-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- AI Agents
- Payments
- x402
- Cryptocurrency
- Blockchain
- Gas
- MCP
- A2A
---
