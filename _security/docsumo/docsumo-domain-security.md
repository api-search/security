---
api_specs:
- filename: docsumo-document-types-api-openapi.yml
  format: yaml
  label: Docsumo Document Types API
  slug: docsumo-document-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docsumo/openapi/docsumo-document-types-api-openapi.yml
- filename: docsumo-documents-api-openapi.yml
  format: yaml
  label: Docsumo Documents API
  slug: docsumo-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docsumo/openapi/docsumo-documents-api-openapi.yml
- filename: docsumo-extraction-api-openapi.yml
  format: yaml
  label: Docsumo Extraction API
  slug: docsumo-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docsumo/openapi/docsumo-extraction-api-openapi.yml
- filename: docsumo-review-api-openapi.yml
  format: yaml
  label: Docsumo Review API
  slug: docsumo-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docsumo/openapi/docsumo-review-api-openapi.yml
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
  domain: docsumo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Jan 27 05:37:23 2027 GMT
  host: www.docsumo.com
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
- cert_expires: Jan 29 19:23:26 2027 GMT
  host: support.docsumo.com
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
- cert_expires: Jan 27 05:37:23 2027 GMT
  host: app.docsumo.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Docsumo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Docsumo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Docsumo
provider_slug: docsumo
slug: docsumo-domain-security
source_filename: docsumo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.docsumo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 05:37:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: support.docsumo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 19:23:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.docsumo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 05:37:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: docsumo.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf:\
  \ true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/docsumo/security/docsumo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Document Processing
- Intelligent Document Processing
- OCR
- Data Extraction
- Artificial Intelligence
---
