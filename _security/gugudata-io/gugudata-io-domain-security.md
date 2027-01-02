---
api_specs:
- filename: gugudata-io-ai-api-openapi.yml
  format: yaml
  label: GuGuData AI API
  slug: gugudata-io-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-ai-api-openapi.yml
- filename: gugudata-io-document-api-openapi.yml
  format: yaml
  label: GuGuData Document API
  slug: gugudata-io-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-document-api-openapi.yml
- filename: gugudata-io-education-api-openapi.yml
  format: yaml
  label: GuGuData Education API
  slug: gugudata-io-education-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-education-api-openapi.yml
- filename: gugudata-io-finance-api-openapi.yml
  format: yaml
  label: GuGuData Finance API
  slug: gugudata-io-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-finance-api-openapi.yml
- filename: gugudata-io-imagerecognition-api-openapi.yml
  format: yaml
  label: GuGuData Imagerecognition API
  slug: gugudata-io-imagerecognition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-imagerecognition-api-openapi.yml
- filename: gugudata-io-location-api-openapi.yml
  format: yaml
  label: GuGuData Location API
  slug: gugudata-io-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-location-api-openapi.yml
- filename: gugudata-io-qrcode-barcode-api-openapi.yml
  format: yaml
  label: GuGuData Qrcode Barcode API
  slug: gugudata-io-qrcode-barcode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-qrcode-barcode-api-openapi.yml
- filename: gugudata-io-text-api-openapi.yml
  format: yaml
  label: GuGuData Text API
  slug: gugudata-io-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-text-api-openapi.yml
- filename: gugudata-io-websitetools-api-openapi.yml
  format: yaml
  label: GuGuData Websitetools API
  slug: gugudata-io-websitetools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-websitetools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: gugudata.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb  1 03:05:43 2027 GMT
  host: gugudata.io
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GuGuData Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GuGuData, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: GuGuData
provider_slug: gugudata-io
slug: gugudata-io-domain-security
source_filename: gugudata-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gugudata.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 03:05:43 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: gugudata.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gugudata-io/security/gugudata-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Data
- Documents
- OCR
- Web Scraping
- Financial Data
- Compliance
- MCP
- Education
---
