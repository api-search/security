---
api_specs:
- filename: millimetric-identity-api-openapi.yml
  format: yaml
  label: Millimetric Identity API
  slug: millimetric-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/millimetric/openapi/millimetric-identity-api-openapi.yml
- filename: millimetric-ingest-api-openapi.yml
  format: yaml
  label: Millimetric Ingest API
  slug: millimetric-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/millimetric/openapi/millimetric-ingest-api-openapi.yml
- filename: millimetric-read-api-openapi.yml
  format: yaml
  label: Millimetric Read API
  slug: millimetric-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/millimetric/openapi/millimetric-read-api-openapi.yml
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
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: millimetric.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 22:16:39 2027 GMT
  host: millimetric.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 13:33:33 2027 GMT
  host: docs.millimetric.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  7 23:02:19 2027 GMT
  host: api.millimetric.ai
  hsts: null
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
name: Millimetric Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Millimetric, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Millimetric
provider_slug: millimetric
slug: millimetric-domain-security
source_filename: millimetric-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: millimetric.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 22:16:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.millimetric.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 13:33:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.millimetric.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:02:19 2027 GMT\n  hsts: null\ndomains:\n- domain: millimetric.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\
  \n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/millimetric/security/millimetric-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Analytics
- Web Analytics
- Product Analytics
- Attribution
- Privacy
- MCP
- AI Agents
- Event
- Developer Tools
---
