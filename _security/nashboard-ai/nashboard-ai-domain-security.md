---
api_specs:
- filename: nashboard-ai-flywheel-api-openapi.yml
  format: yaml
  label: Nashboard Flywheel API
  slug: nashboard-ai-flywheel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nashboard-ai/openapi/nashboard-ai-flywheel-api-openapi.yml
- filename: nashboard-ai-key-management-api-openapi.yml
  format: yaml
  label: Nashboard Key Management API
  slug: nashboard-ai-key-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nashboard-ai/openapi/nashboard-ai-key-management-api-openapi.yml
- filename: nashboard-ai-merchant-enrichment-api-openapi.yml
  format: yaml
  label: Nashboard Merchant Enrichment API
  slug: nashboard-ai-merchant-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nashboard-ai/openapi/nashboard-ai-merchant-enrichment-api-openapi.yml
- filename: nashboard-ai-public-api-openapi.yml
  format: yaml
  label: Nashboard Public API
  slug: nashboard-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nashboard-ai/openapi/nashboard-ai-public-api-openapi.yml
- filename: nashboard-ai-receipt-ocr-api-openapi.yml
  format: yaml
  label: Nashboard Receipt OCR API
  slug: nashboard-ai-receipt-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nashboard-ai/openapi/nashboard-ai-receipt-ocr-api-openapi.yml
- filename: nashboard-ai-self-serve-api-openapi.yml
  format: yaml
  label: Nashboard Self Serve API
  slug: nashboard-ai-self-serve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nashboard-ai/openapi/nashboard-ai-self-serve-api-openapi.yml
- filename: nashboard-ai-usage-sla-api-openapi.yml
  format: yaml
  label: Nashboard Usage & SLA API
  slug: nashboard-ai-usage-sla-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nashboard-ai/openapi/nashboard-ai-usage-sla-api-openapi.yml
- filename: nashboard-ai-webhooks-api-openapi.yml
  format: yaml
  label: Nashboard Webhooks API
  slug: nashboard-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nashboard-ai/openapi/nashboard-ai-webhooks-api-openapi.yml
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
  domain: nashboard.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 18:13:58 2027 GMT
  host: nashboard.ai
  hsts: false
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
- cert_expires: Mar  3 18:13:58 2027 GMT
  host: api.nashboard.ai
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
name: Nashboard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nashboard, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Nashboard
provider_slug: nashboard-ai
slug: nashboard-ai-domain-security
source_filename: nashboard-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nashboard.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 18:13:58 2027 GMT\n  hsts: false\n- host: api.nashboard.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 18:13:58 2027 GMT\n  hsts: null\ndomains:\n- domain: nashboard.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nashboard-ai/security/nashboard-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- Finance
- Personal Finance
- iOS
- Artificial Intelligence
- Privacy
---
