---
api_specs:
- filename: wallabi-content-api-openapi.yml
  format: yaml
  label: Wallabi Content API
  slug: wallabi-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallabi/openapi/wallabi-content-api-openapi.yml
- filename: wallabi-meta-api-openapi.yml
  format: yaml
  label: Wallabi Meta API
  slug: wallabi-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallabi/openapi/wallabi-meta-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: wallabi.ai
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - google
  - hubspot
hosts:
- cert_expires: Mar 12 00:36:16 2027 GMT
  host: www.wallabi.ai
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
name: Wallabi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wallabi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Wallabi
provider_slug: wallabi
slug: wallabi-domain-security
source_filename: wallabi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wallabi.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 00:36:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: wallabi.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - hubspot\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wallabi/security/wallabi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- AI Strategy
- Analytics
- Business Intelligence
- Data Apps
- Consulting
---
