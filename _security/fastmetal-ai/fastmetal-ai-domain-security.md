---
api_specs:
- filename: fastmetal-ai-api-openapi-generated.yml
  format: yaml
  label: fastmetal-ai api API
  slug: api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastmetal-ai/openapi/_ae-authored/fastmetal-ai-api-openapi-generated.yml
- filename: fastmetal-ai-core-openapi-generated.yml
  format: yaml
  label: fastmetal-ai core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastmetal-ai/openapi/_ae-authored/fastmetal-ai-core-openapi-generated.yml
- filename: fastmetal-ai-guides-openapi-generated.yml
  format: yaml
  label: fastmetal-ai All guides API
  slug: guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastmetal-ai/openapi/_ae-authored/fastmetal-ai-guides-openapi-generated.yml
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
  domain: fastmetal.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 08:27:46 2027 GMT
  host: fastmetal.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May  9 23:59:59 2027 GMT
  host: api.fastmetal.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: fastmetal-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for fastmetal-ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: fastmetal-ai
provider_slug: fastmetal-ai
slug: fastmetal-ai-domain-security
source_filename: fastmetal-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fastmetal.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 08:27:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fastmetal.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fastmetal.ai\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fastmetal-ai/security/fastmetal-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Platform
- Cloud
---
