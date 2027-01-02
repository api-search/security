---
api_specs:
- filename: prospectar-io-catalogo-api-openapi.yml
  format: yaml
  label: Prospectar Catálogo API
  slug: prospectar-io-catalogo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospectar-io/openapi/prospectar-io-catalogo-api-openapi.yml
- filename: prospectar-io-funil-api-openapi.yml
  format: yaml
  label: Prospectar Funil API
  slug: prospectar-io-funil-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospectar-io/openapi/prospectar-io-funil-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: prospectar.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 22:29:43 2027 GMT
  host: prospectar.io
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
name: Prospectar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prospectar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Prospectar
provider_slug: prospectar-io
slug: prospectar-io-domain-security
source_filename: prospectar-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prospectar.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 22:29:43 2027 GMT\n  hsts: false\ndomains:\n- domain: prospectar.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prospectar-io/security/prospectar-io-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- WhatsApp
- Sales Automation
- CRM
- Artificial Intelligence
- MCP
- Lead Generation
- Brazil
---
