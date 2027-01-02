---
api_specs:
- filename: space-ocr-com-amount-api-openapi.yml
  format: yaml
  label: space-ocr-com Amount API
  slug: space-ocr-com-amount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/space-ocr-com/openapi/space-ocr-com-amount-api-openapi.yml
- filename: space-ocr-com-create-api-openapi.yml
  format: yaml
  label: space-ocr-com Create API
  slug: space-ocr-com-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/space-ocr-com/openapi/space-ocr-com-create-api-openapi.yml
- filename: space-ocr-com-edit-api-openapi.yml
  format: yaml
  label: space-ocr-com Edit API
  slug: space-ocr-com-edit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/space-ocr-com/openapi/space-ocr-com-edit-api-openapi.yml
- filename: space-ocr-com-health-api-openapi.yml
  format: yaml
  label: space-ocr-com Health API
  slug: space-ocr-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/space-ocr-com/openapi/space-ocr-com-health-api-openapi.yml
- filename: space-ocr-com-jobs-api-openapi.yml
  format: yaml
  label: space-ocr-com Jobs API
  slug: space-ocr-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/space-ocr-com/openapi/space-ocr-com-jobs-api-openapi.yml
- filename: space-ocr-com-ocr-api-openapi.yml
  format: yaml
  label: space-ocr-com Ocr API
  slug: space-ocr-com-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/space-ocr-com/openapi/space-ocr-com-ocr-api-openapi.yml
- filename: space-ocr-com-remove-api-openapi.yml
  format: yaml
  label: space-ocr-com Remove API
  slug: space-ocr-com-remove-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/space-ocr-com/openapi/space-ocr-com-remove-api-openapi.yml
- filename: space-ocr-com-space-api-openapi.yml
  format: yaml
  label: space-ocr-com Space API
  slug: space-ocr-com-space-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/space-ocr-com/openapi/space-ocr-com-space-api-openapi.yml
- filename: space-ocr-com-upload-api-openapi.yml
  format: yaml
  label: space-ocr-com Upload API
  slug: space-ocr-com-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/space-ocr-com/openapi/space-ocr-com-upload-api-openapi.yml
- filename: space-ocr-com-view-api-openapi.yml
  format: yaml
  label: space-ocr-com View API
  slug: space-ocr-com-view-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/space-ocr-com/openapi/space-ocr-com-view-api-openapi.yml
- filename: space-ocr-com-webhook-api-openapi.yml
  format: yaml
  label: space-ocr-com Webhook API
  slug: space-ocr-com-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/space-ocr-com/openapi/space-ocr-com-webhook-api-openapi.yml
- filename: space-ocr-com-webhooks-api-openapi.yml
  format: yaml
  label: space-ocr-com Webhooks API
  slug: space-ocr-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/space-ocr-com/openapi/space-ocr-com-webhooks-api-openapi.yml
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
  domain: space-ocr.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 21 20:53:59 2027 GMT
  host: space-ocr.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 03:45:12 2027 GMT
  host: api.space-ocr.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: space-ocr-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for space-ocr-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: space-ocr-com
provider_slug: space-ocr-com
slug: space-ocr-com-domain-security
source_filename: space-ocr-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: space-ocr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 20:53:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: api.space-ocr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 03:45:12 2027 GMT\n  hsts: null\ndomains:\n- domain: space-ocr.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/space-ocr-com/security/space-ocr-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- OCR
- Artificial Intelligence
- Document Processing
- Field-Extraction
---
