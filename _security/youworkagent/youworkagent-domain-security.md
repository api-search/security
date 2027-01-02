---
api_specs:
- filename: youworkagent-overdue-invoice-follow-up-api-openapi.yml
  format: yaml
  label: YouWork Agent Overdue Invoice Follow Up API
  slug: youworkagent-overdue-invoice-follow-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youworkagent/openapi/youworkagent-overdue-invoice-follow-up-api-openapi.yml
- filename: youworkagent-project-quote-api-openapi.yml
  format: yaml
  label: YouWork Agent Project Quote API
  slug: youworkagent-project-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youworkagent/openapi/youworkagent-project-quote-api-openapi.yml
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
  domain: youworkagent.online
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 18 21:31:27 2027 GMT
  host: youworkagent.online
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
- cert_expires: Jan 18 21:31:27 2027 GMT
  host: scopewise.youworkagent.online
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: YouWork Agent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for YouWork Agent, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: YouWork Agent
provider_slug: youworkagent
slug: youworkagent-domain-security
source_filename: youworkagent-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: youworkagent.online\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 21:31:27 2027 GMT\n  hsts: null\n- host: scopewise.youworkagent.online\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 21:31:27 2027 GMT\n  hsts: null\ndomains:\n- domain: youworkagent.online\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/youworkagent/security/youworkagent-domain-security.yml
summary_line: TLSv1.3
tags:
- Freelance
- Project Pricing
- INR
- Business
- Deterministic API
- Agent API
---
