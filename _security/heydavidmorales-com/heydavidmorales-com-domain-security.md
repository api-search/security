---
api_specs:
- filename: heydavidmorales-com-index-md-api-openapi.yml
  format: yaml
  label: David Morales Index.md API
  slug: heydavidmorales-com-index-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heydavidmorales-com/openapi/heydavidmorales-com-index-md-api-openapi.yml
- filename: heydavidmorales-com-mcp-api-openapi.yml
  format: yaml
  label: David Morales MCP API
  slug: heydavidmorales-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heydavidmorales-com/openapi/heydavidmorales-com-mcp-api-openapi.yml
- filename: heydavidmorales-com-profile-json-api-openapi.yml
  format: yaml
  label: David Morales Profile.json API
  slug: heydavidmorales-com-profile-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heydavidmorales-com/openapi/heydavidmorales-com-profile-json-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: heydavidmorales.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 06:32:51 2027 GMT
  host: heydavidmorales.com
  hsts: true
  hsts_max_age: 15552000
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
name: David Morales Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for David Morales, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: David Morales
provider_slug: heydavidmorales-com
slug: heydavidmorales-com-domain-security
source_filename: heydavidmorales-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: heydavidmorales.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 06:32:51 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: heydavidmorales.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/heydavidmorales-com/security/heydavidmorales-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Contact Center
- Staffing
- Remote Work
- Job
- MCP
- A2A
- AI Agents
- Portfolio
---
