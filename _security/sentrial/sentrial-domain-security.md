---
api_specs:
- filename: sentrial-events-api-openapi.yml
  format: yaml
  label: Sentrial Events API
  slug: sentrial-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrial/openapi/sentrial-events-api-openapi.yml
- filename: sentrial-sessions-api-openapi.yml
  format: yaml
  label: Sentrial Sessions API
  slug: sentrial-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrial/openapi/sentrial-sessions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sentrial.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 10:41:19 2027 GMT
  host: www.sentrial.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 03:00:55 2027 GMT
  host: api.sentrial.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sentrial Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sentrial, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sentrial
provider_slug: sentrial
slug: sentrial-domain-security
source_filename: sentrial-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sentrial.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 10:41:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.sentrial.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 03:00:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sentrial.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sentrial/security/sentrial-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Observability
- Monitoring
- LLM
- Developer Tools
- Tracing
---
