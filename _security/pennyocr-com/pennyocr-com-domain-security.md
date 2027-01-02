---
api_specs:
- filename: pennyocr-com-admin-api-openapi.yml
  format: yaml
  label: PennyOCR Admin API
  slug: pennyocr-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-admin-api-openapi.yml
- filename: pennyocr-com-auth-api-openapi.yml
  format: yaml
  label: PennyOCR Auth API
  slug: pennyocr-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-auth-api-openapi.yml
- filename: pennyocr-com-balance-api-openapi.yml
  format: yaml
  label: PennyOCR Balance API
  slug: pennyocr-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-balance-api-openapi.yml
- filename: pennyocr-com-billing-api-openapi.yml
  format: yaml
  label: PennyOCR Billing API
  slug: pennyocr-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-billing-api-openapi.yml
- filename: pennyocr-com-dashboard-api-openapi.yml
  format: yaml
  label: PennyOCR Dashboard API
  slug: pennyocr-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-dashboard-api-openapi.yml
- filename: pennyocr-com-demo-api-openapi.yml
  format: yaml
  label: PennyOCR Demo API
  slug: pennyocr-com-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-demo-api-openapi.yml
- filename: pennyocr-com-estimate-api-openapi.yml
  format: yaml
  label: PennyOCR Estimate API
  slug: pennyocr-com-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-estimate-api-openapi.yml
- filename: pennyocr-com-health-api-openapi.yml
  format: yaml
  label: PennyOCR Health API
  slug: pennyocr-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-health-api-openapi.yml
- filename: pennyocr-com-models-api-openapi.yml
  format: yaml
  label: PennyOCR Models API
  slug: pennyocr-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-models-api-openapi.yml
- filename: pennyocr-com-ocr-api-openapi.yml
  format: yaml
  label: PennyOCR Ocr API
  slug: pennyocr-com-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-ocr-api-openapi.yml
- filename: pennyocr-com-webhooks-api-openapi.yml
  format: yaml
  label: PennyOCR Webhooks API
  slug: pennyocr-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-webhooks-api-openapi.yml
- filename: pennyocr-com-chat-completions-api-openapi.yml
  format: yaml
  label: PennyOCR Chat Completions API
  slug: pennyocr-com-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-chat-completions-api-openapi.yml
- filename: pennyocr-com-open-router-api-openapi.yml
  format: yaml
  label: PennyOCR Open Router API
  slug: pennyocr-com-open-router-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-open-router-api-openapi.yml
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
  domain: pennyocr.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 23:29:13 2027 GMT
  host: pennyocr.com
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
- cert_expires: Feb 14 21:34:23 2027 GMT
  host: api.pennyocr.com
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
name: PennyOCR Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PennyOCR, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: PennyOCR
provider_slug: pennyocr-com
slug: pennyocr-com-domain-security
source_filename: pennyocr-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pennyocr.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 23:29:13 2027 GMT\n  hsts: false\n- host: api.pennyocr.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 21:34:23 2027 GMT\n  hsts: null\ndomains:\n- domain: pennyocr.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pennyocr-com/security/pennyocr-com-domain-security.yml
summary_line: TLSv1.3
tags:
- OCR
- Software-as-a-Service
- Document Processing
- Artificial Intelligence
---
