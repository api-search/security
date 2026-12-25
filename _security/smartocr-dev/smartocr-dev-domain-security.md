---
api_specs:
- filename: smartocr-dev-extract-api-openapi.yml
  format: yaml
  label: Smart OCR Extract API
  slug: smartocr-dev-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartocr-dev/openapi/smartocr-dev-extract-api-openapi.yml
- filename: smartocr-dev-extract-async-api-openapi.yml
  format: yaml
  label: Smart OCR Extract Async API
  slug: smartocr-dev-extract-async-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartocr-dev/openapi/smartocr-dev-extract-async-api-openapi.yml
- filename: smartocr-dev-extract-table-api-openapi.yml
  format: yaml
  label: Smart OCR Extract Table API
  slug: smartocr-dev-extract-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartocr-dev/openapi/smartocr-dev-extract-table-api-openapi.yml
- filename: smartocr-dev-job-api-openapi.yml
  format: yaml
  label: Smart OCR Job API
  slug: smartocr-dev-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartocr-dev/openapi/smartocr-dev-job-api-openapi.yml
- filename: smartocr-dev-mcp-api-openapi.yml
  format: yaml
  label: Smart OCR MCP API
  slug: smartocr-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartocr-dev/openapi/smartocr-dev-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: smartocr.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 21:39:40 2027 GMT
  host: smartocr.dev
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Smart OCR Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Smart OCR, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Smart OCR
provider_slug: smartocr-dev
slug: smartocr-dev-domain-security
source_filename: smartocr-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smartocr.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 21:39:40 2027 GMT\n  hsts: false\ndomains:\n- domain: smartocr.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smartocr-dev/security/smartocr-dev-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- OCR
- Document Extraction
- Invoices
- Receipts
- PDF
- JSON
- MCP
- Artificial Intelligence
---
