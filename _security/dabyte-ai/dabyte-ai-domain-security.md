---
api_specs:
- filename: dabyte-ai-aiv-csv-api-openapi.yml
  format: yaml
  label: DABYTE Aiv.csv API
  slug: dabyte-ai-aiv-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dabyte-ai/openapi/dabyte-ai-aiv-csv-api-openapi.yml
- filename: dabyte-ai-aiv-json-api-openapi.yml
  format: yaml
  label: DABYTE Aiv.json API
  slug: dabyte-ai-aiv-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dabyte-ai/openapi/dabyte-ai-aiv-json-api-openapi.yml
- filename: dabyte-ai-brands-api-openapi.yml
  format: yaml
  label: DABYTE Brands API
  slug: dabyte-ai-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dabyte-ai/openapi/dabyte-ai-brands-api-openapi.yml
- filename: dabyte-ai-brands-json-api-openapi.yml
  format: yaml
  label: DABYTE Brands.json API
  slug: dabyte-ai-brands-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dabyte-ai/openapi/dabyte-ai-brands-json-api-openapi.yml
- filename: dabyte-ai-history-json-api-openapi.yml
  format: yaml
  label: DABYTE History.json API
  slug: dabyte-ai-history-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dabyte-ai/openapi/dabyte-ai-history-json-api-openapi.yml
- filename: dabyte-ai-index-md-api-openapi.yml
  format: yaml
  label: DABYTE Index.md API
  slug: dabyte-ai-index-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dabyte-ai/openapi/dabyte-ai-index-md-api-openapi.yml
- filename: dabyte-ai-measurement-status-json-api-openapi.yml
  format: yaml
  label: DABYTE Measurement Status.json API
  slug: dabyte-ai-measurement-status-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dabyte-ai/openapi/dabyte-ai-measurement-status-json-api-openapi.yml
- filename: dabyte-ai-methodology-json-api-openapi.yml
  format: yaml
  label: DABYTE Methodology.json API
  slug: dabyte-ai-methodology-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dabyte-ai/openapi/dabyte-ai-methodology-json-api-openapi.yml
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
  domain: dabyte.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 13:24:23 2027 GMT
  host: dabyte.ai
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
name: DABYTE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DABYTE, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: DABYTE
provider_slug: dabyte-ai
slug: dabyte-ai-domain-security
source_filename: dabyte-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dabyte.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 13:24:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: dabyte.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dabyte-ai/security/dabyte-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Software-as-a-Service
- AI Tools
- Visibility Index
- Open Data
- CC-BY
---
