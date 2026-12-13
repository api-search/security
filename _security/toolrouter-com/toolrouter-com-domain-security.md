---
api_specs:
- filename: toolrouter-com-api-openapi.json
  format: json
  label: ToolRouter API API
  slug: toolrouter-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolrouter-com/openapi/_original/toolrouter-com-api-openapi.json
description: ''
domains:
- caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: toolrouter.com
  spf: true
hosts:
- cert_expires: Jan 19 08:25:23 2027 GMT
  host: toolrouter.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ToolRouter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ToolRouter, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ToolRouter
provider_slug: toolrouter-com
slug: toolrouter-com-domain-security
source_filename: toolrouter-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: toolrouter.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 08:25:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: toolrouter.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/toolrouter-com/security/toolrouter-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Marketplace
- Tools
- Integration
- Developers
---
