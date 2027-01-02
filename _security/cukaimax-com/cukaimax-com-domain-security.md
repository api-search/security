---
api_specs:
- filename: cukaimax-com-ask-api-openapi.yml
  format: yaml
  label: CukaiMax Ask API
  slug: cukaimax-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cukaimax-com/openapi/cukaimax-com-ask-api-openapi.yml
- filename: cukaimax-com-capabilities-api-openapi.yml
  format: yaml
  label: CukaiMax Capabilities API
  slug: cukaimax-com-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cukaimax-com/openapi/cukaimax-com-capabilities-api-openapi.yml
- filename: cukaimax-com-tax-reliefs-api-openapi.yml
  format: yaml
  label: CukaiMax Tax Reliefs API
  slug: cukaimax-com-tax-reliefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cukaimax-com/openapi/cukaimax-com-tax-reliefs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cukaimax.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 13:14:23 2027 GMT
  host: cukaimax.com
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
- cert_expires: Feb  5 13:14:23 2027 GMT
  host: www.cukaimax.com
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
- cert_expires: Feb  5 13:14:23 2027 GMT
  host: app.cukaimax.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CukaiMax Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CukaiMax, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: CukaiMax
provider_slug: cukaimax-com
slug: cukaimax-com-domain-security
source_filename: cukaimax-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cukaimax.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 13:14:23 2027 GMT\n  hsts: false\n- host: www.cukaimax.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 13:14:23 2027 GMT\n  hsts: false\n- host: app.cukaimax.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 13:14:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: cukaimax.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n \
  \ - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cukaimax-com/security/cukaimax-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Tax
- Personal Finance
- Malaysia
- Receipts
- Efiling
- MCP
- AI Agents
---
