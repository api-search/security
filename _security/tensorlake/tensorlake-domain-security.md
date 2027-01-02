---
api_specs:
- filename: tensorlake-datasets-api-openapi.yml
  format: yaml
  label: Tensorlake Datasets API
  slug: tensorlake-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorlake/openapi/tensorlake-datasets-api-openapi.yml
- filename: tensorlake-files-api-openapi.yml
  format: yaml
  label: Tensorlake Files API
  slug: tensorlake-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorlake/openapi/tensorlake-files-api-openapi.yml
- filename: tensorlake-parse-api-openapi.yml
  format: yaml
  label: Tensorlake Parse API
  slug: tensorlake-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorlake/openapi/tensorlake-parse-api-openapi.yml
- filename: tensorlake-sandboxes-api-openapi.yml
  format: yaml
  label: Tensorlake Sandboxes API
  slug: tensorlake-sandboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorlake/openapi/tensorlake-sandboxes-api-openapi.yml
- filename: tensorlake-structured-extraction-api-openapi.yml
  format: yaml
  label: Tensorlake Structured Extraction API
  slug: tensorlake-structured-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorlake/openapi/tensorlake-structured-extraction-api-openapi.yml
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
  domain: tensorlake.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
hosts:
- cert_expires: Jan 19 02:20:31 2027 GMT
  host: www.tensorlake.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 21:29:28 2027 GMT
  host: docs.tensorlake.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 25 23:59:59 2027 GMT
  host: api.tensorlake.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tensorlake Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tensorlake, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tensorlake
provider_slug: tensorlake
slug: tensorlake-domain-security
source_filename: tensorlake-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tensorlake.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 02:20:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.tensorlake.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 21:29:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.tensorlake.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: tensorlake.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tensorlake/security/tensorlake-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Document Extraction
- Data Extraction
- Document Ingestion
- Document Parsing
- OCR
- Data Ingestion
- Artificial Intelligence
- Unstructured Data
- Document AI
- RAG
---
