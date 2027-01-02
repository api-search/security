---
api_specs:
- filename: sfomo-ai-data-api-openapi.yml
  format: yaml
  label: Bay Area Events Data API
  slug: sfomo-ai-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sfomo-ai/openapi/sfomo-ai-data-api-openapi.yml
- filename: sfomo-ai-llms-txt-api-openapi.yml
  format: yaml
  label: Bay Area Events Llms.txt API
  slug: sfomo-ai-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sfomo-ai/openapi/sfomo-ai-llms-txt-api-openapi.yml
- filename: sfomo-ai-status-api-openapi.yml
  format: yaml
  label: Bay Area Events Status API
  slug: sfomo-ai-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sfomo-ai/openapi/sfomo-ai-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: sfomo.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 18:55:58 2027 GMT
  host: sfomo.ai
  hsts: true
  hsts_max_age: 604800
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
name: Bay Area Events Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bay Area Events, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Bay Area Events
provider_slug: sfomo-ai
slug: sfomo-ai-domain-security
source_filename: sfomo-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sfomo.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 18:55:58 2027 GMT\n  hsts: true\n  hsts_max_age: 604800\ndomains:\n- domain: sfomo.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sfomo-ai/security/sfomo-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Event
- Bay Area
- Calendar
- Free
- OpenAPI
---
