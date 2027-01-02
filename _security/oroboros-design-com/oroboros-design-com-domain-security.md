---
api_specs:
- filename: oroboros-design-com-agenten-api-openapi.yml
  format: yaml
  label: Oroboros Design Agenten API
  slug: oroboros-design-com-agenten-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oroboros-design-com/openapi/oroboros-design-com-agenten-api-openapi.yml
- filename: oroboros-design-com-trading-api-openapi.yml
  format: yaml
  label: Oroboros Design Trading API
  slug: oroboros-design-com-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oroboros-design-com/openapi/oroboros-design-com-trading-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: oroboros-design.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 23 15:13:57 2027 GMT
  host: oroboros-design.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Oroboros Design Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Oroboros Design, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Oroboros Design
provider_slug: oroboros-design-com
slug: oroboros-design-com-domain-security
source_filename: oroboros-design-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: oroboros-design.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 15:13:57 2027 GMT\n  hsts: null\ndomains:\n- domain: oroboros-design.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oroboros-design-com/security/oroboros-design-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- AI Agents
- A2A
- MCP
- x402
- Agentic Payments
- Cryptocurrency
- Trading Signals
- Prompt Injection
- Web Scraping
- Security
---
