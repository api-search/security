---
api_specs:
- filename: nowadays-admin-api-openapi.yml
  format: yaml
  label: Nowadays Admin API
  slug: nowadays-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowadays/openapi/nowadays-admin-api-openapi.yml
- filename: nowadays-events-api-openapi.yml
  format: yaml
  label: Nowadays Events API
  slug: nowadays-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowadays/openapi/nowadays-events-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nowadays.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Jan 30 16:48:41 2027 GMT
  host: nowadays.ai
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
name: Nowadays Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nowadays, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nowadays
provider_slug: nowadays
slug: nowadays-domain-security
source_filename: nowadays-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nowadays.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 16:48:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: nowadays.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nowadays/security/nowadays-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Event Planning
- Corporate Events
- Venue Sourcing
- Hospitality
- RFP
- Event
- Meetings
- MCP
---
