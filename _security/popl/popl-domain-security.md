---
api_specs:
- filename: popl-events-api-openapi.yml
  format: yaml
  label: Popl Events API
  slug: popl-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popl/openapi/popl-events-api-openapi.yml
- filename: popl-pub-api-openapi.yml
  format: yaml
  label: Popl Pub API
  slug: popl-pub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popl/openapi/popl-pub-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: popl.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Feb 21 18:27:49 2027 GMT
  host: popl.co
  hsts: true
  hsts_max_age: 7889238
  https: true
  https_record:
    alpn:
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
name: Popl Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Popl, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Popl
provider_slug: popl
slug: popl-domain-security
source_filename: popl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: popl.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 18:27:49 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: popl.co\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/popl/security/popl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Event Lead Capture
- Trade Shows
- Lead Generation
- Digital Business Cards
- CRM Integration
- Data Enrichment
- MCP
- Sales Prospecting
---
