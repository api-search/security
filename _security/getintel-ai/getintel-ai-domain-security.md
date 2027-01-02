---
api_specs:
- filename: getintel-ai-api-openapi-generated.yml
  format: yaml
  label: GetIntel api API
  slug: api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getintel-ai/openapi/_ae-authored/getintel-ai-api-openapi-generated.yml
- filename: getintel-ai-core-openapi-generated.yml
  format: yaml
  label: GetIntel core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getintel-ai/openapi/_ae-authored/getintel-ai-core-openapi-generated.yml
- filename: getintel-ai-v1-openapi-generated.yml
  format: yaml
  label: GetIntel v1 API
  slug: v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getintel-ai/openapi/_ae-authored/getintel-ai-v1-openapi-generated.yml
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
  domain: getintel.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 21:43:28 2027 GMT
  host: getintel.ai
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
- cert_expires: Feb 28 07:58:38 2027 GMT
  host: app.getintel.ai
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: GetIntel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GetIntel, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: GetIntel
provider_slug: getintel-ai
slug: getintel-ai-domain-security
source_filename: getintel-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getintel.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 21:43:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.getintel.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 07:58:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: getintel.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getintel-ai/security/getintel-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Visibility
- Marketing
- Analytics
- Software-as-a-Service
---
