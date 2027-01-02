---
api_specs:
- filename: extracthub-io-batch-api-openapi.yml
  format: yaml
  label: ExtractHub Batch API
  slug: extracthub-io-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracthub-io/openapi/extracthub-io-batch-api-openapi.yml
- filename: extracthub-io-extractor-api-openapi.yml
  format: yaml
  label: ExtractHub Extractor API
  slug: extracthub-io-extractor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracthub-io/openapi/extracthub-io-extractor-api-openapi.yml
- filename: extracthub-io-jobs-api-openapi.yml
  format: yaml
  label: ExtractHub Jobs API
  slug: extracthub-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracthub-io/openapi/extracthub-io-jobs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: extracthub.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 09:21:09 2027 GMT
  host: extracthub.io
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
name: ExtractHub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ExtractHub, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ExtractHub
provider_slug: extracthub-io
slug: extracthub-io-domain-security
source_filename: extracthub-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: extracthub.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 09:21:09 2027 GMT\n  hsts: false\ndomains:\n- domain: extracthub.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/extracthub-io/security/extracthub-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Web Scraping
- Data Extraction
- MCP
- AI Agents
- Structured Data
- Batch Processing
---
