---
api_specs:
- filename: papergarden-ai-books-api-openapi.yml
  format: yaml
  label: Papergarden Books API
  slug: papergarden-ai-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-books-api-openapi.yml
- filename: papergarden-ai-credits-api-openapi.yml
  format: yaml
  label: Papergarden Credits API
  slug: papergarden-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-credits-api-openapi.yml
- filename: papergarden-ai-feedback-api-openapi.yml
  format: yaml
  label: Papergarden Feedback API
  slug: papergarden-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-feedback-api-openapi.yml
- filename: papergarden-ai-guide-api-openapi.yml
  format: yaml
  label: Papergarden Guide API
  slug: papergarden-ai-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-guide-api-openapi.yml
- filename: papergarden-ai-image-jobs-api-openapi.yml
  format: yaml
  label: Papergarden Image Jobs API
  slug: papergarden-ai-image-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-image-jobs-api-openapi.yml
- filename: papergarden-ai-images-api-openapi.yml
  format: yaml
  label: Papergarden Images API
  slug: papergarden-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-images-api-openapi.yml
- filename: papergarden-ai-orders-api-openapi.yml
  format: yaml
  label: Papergarden Orders API
  slug: papergarden-ai-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-orders-api-openapi.yml
- filename: papergarden-ai-shared-api-openapi.yml
  format: yaml
  label: Papergarden Shared API
  slug: papergarden-ai-shared-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-shared-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: papergarden.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 19:53:42 2027 GMT
  host: papergarden.ai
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Papergarden Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Papergarden, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Papergarden
provider_slug: papergarden-ai
slug: papergarden-ai-domain-security
source_filename: papergarden-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: papergarden.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 19:53:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: papergarden.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/papergarden-ai/security/papergarden-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Children
- Storytelling
- Printing
---
