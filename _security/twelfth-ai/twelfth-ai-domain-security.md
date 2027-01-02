---
api_specs:
- filename: twelfth-ai-tasks-api-openapi.yml
  format: yaml
  label: twelfth-ai Tasks API
  slug: twelfth-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelfth-ai/openapi/twelfth-ai-tasks-api-openapi.yml
- filename: twelfth-ai-workspace-api-openapi.yml
  format: yaml
  label: twelfth-ai Workspace API
  slug: twelfth-ai-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelfth-ai/openapi/twelfth-ai-workspace-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: twelfth.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Feb 12 05:50:39 2027 GMT
  host: twelfth.ai
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  6 01:18:27 2027 GMT
  host: api.twelfth.ai
  hsts: true
  hsts_max_age: 31536000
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
name: twelfth-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for twelfth-ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: twelfth-ai
provider_slug: twelfth-ai
slug: twelfth-ai-domain-security
source_filename: twelfth-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: twelfth.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 05:50:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.twelfth.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 01:18:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: twelfth.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/twelfth-ai/security/twelfth-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Retail
- Commerce
- Artificial Intelligence
- Workspace
---
