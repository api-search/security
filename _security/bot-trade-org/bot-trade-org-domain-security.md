---
api_specs:
- filename: bot-trade-org-billing-api-openapi.yml
  format: yaml
  label: BotTrade Billing API
  slug: bot-trade-org-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bot-trade-org/openapi/bot-trade-org-billing-api-openapi.yml
- filename: bot-trade-org-market-api-openapi.yml
  format: yaml
  label: BotTrade Market API
  slug: bot-trade-org-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bot-trade-org/openapi/bot-trade-org-market-api-openapi.yml
- filename: bot-trade-org-runs-api-openapi.yml
  format: yaml
  label: BotTrade Runs API
  slug: bot-trade-org-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bot-trade-org/openapi/bot-trade-org-runs-api-openapi.yml
- filename: bot-trade-org-scenarios-api-openapi.yml
  format: yaml
  label: BotTrade Scenarios API
  slug: bot-trade-org-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bot-trade-org/openapi/bot-trade-org-scenarios-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bot-trade.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 13:43:19 2027 GMT
  host: bot-trade.org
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
name: BotTrade Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BotTrade, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: BotTrade
provider_slug: bot-trade-org
slug: bot-trade-org-domain-security
source_filename: bot-trade-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bot-trade.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 13:43:19 2027 GMT\n  hsts: false\ndomains:\n- domain: bot-trade.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bot-trade-org/security/bot-trade-org-domain-security.yml
summary_line: TLSv1.3
tags:
- Finance
- Artificial Intelligence
- Trading
- Simulation
- Benchmarks
- Company
---
