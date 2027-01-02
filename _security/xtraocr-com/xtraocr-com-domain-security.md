---
api_specs:
- filename: xtraocr-com-documents-api-openapi.yml
  format: yaml
  label: xtra-ocr Documents API
  slug: xtraocr-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtraocr-com/openapi/xtraocr-com-documents-api-openapi.yml
- filename: xtraocr-com-healthz-api-openapi.yml
  format: yaml
  label: xtra-ocr Healthz API
  slug: xtraocr-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtraocr-com/openapi/xtraocr-com-healthz-api-openapi.yml
- filename: xtraocr-com-jobs-api-openapi.yml
  format: yaml
  label: xtra-ocr Jobs API
  slug: xtraocr-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtraocr-com/openapi/xtraocr-com-jobs-api-openapi.yml
- filename: xtraocr-com-pricing-api-openapi.yml
  format: yaml
  label: xtra-ocr Pricing API
  slug: xtraocr-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtraocr-com/openapi/xtraocr-com-pricing-api-openapi.yml
- filename: xtraocr-com-usage-api-openapi.yml
  format: yaml
  label: xtra-ocr Usage API
  slug: xtraocr-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtraocr-com/openapi/xtraocr-com-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-29'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: xtraocr.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 17 07:20:11 2027 GMT
  host: xtraocr.com
  hsts: true
  hsts_max_age: 86400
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
name: xtra-ocr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for xtra-ocr, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: xtra-ocr
provider_slug: xtraocr-com
slug: xtraocr-com-domain-security
source_filename: xtraocr-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xtraocr.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 07:20:11 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: xtraocr.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xtraocr-com/security/xtraocr-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- OCR
- PDF
- Markdown
- Artificial Intelligence
- Software-as-a-Service
---
