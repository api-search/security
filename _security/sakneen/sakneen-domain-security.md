---
api_specs:
- filename: sakneen-compounds-api-openapi.yml
  format: yaml
  label: Sakneen Compounds API
  slug: sakneen-compounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sakneen/openapi/sakneen-compounds-api-openapi.yml
- filename: sakneen-health-api-openapi.yml
  format: yaml
  label: Sakneen Health API
  slug: sakneen-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sakneen/openapi/sakneen-health-api-openapi.yml
- filename: sakneen-leads-api-openapi.yml
  format: yaml
  label: Sakneen Leads API
  slug: sakneen-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sakneen/openapi/sakneen-leads-api-openapi.yml
- filename: sakneen-reservations-api-openapi.yml
  format: yaml
  label: Sakneen Reservations API
  slug: sakneen-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sakneen/openapi/sakneen-reservations-api-openapi.yml
- filename: sakneen-units-api-openapi.yml
  format: yaml
  label: Sakneen Units API
  slug: sakneen-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sakneen/openapi/sakneen-units-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: sakneen.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar 14 15:30:42 2027 GMT
  host: www.sakneen.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sakneen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sakneen, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Sakneen
provider_slug: sakneen
slug: sakneen-domain-security
source_filename: sakneen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sakneen.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 15:30:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sakneen.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sakneen/security/sakneen-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Real Estate
- PropTech
- Property Developers
- Brokerages
- Inventory
- Leads
- Reservations
- Webhook
- MCP
---
