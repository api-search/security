---
api_specs:
- filename: kitforai-batch-api-openapi.yml
  format: yaml
  label: Kit For AI Batch API
  slug: kitforai-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kitforai/openapi/kitforai-batch-api-openapi.yml
- filename: kitforai-convert-api-openapi.yml
  format: yaml
  label: Kit For AI Convert API
  slug: kitforai-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kitforai/openapi/kitforai-convert-api-openapi.yml
- filename: kitforai-knowledge-bases-api-openapi.yml
  format: yaml
  label: Kit For AI Knowledge Bases API
  slug: kitforai-knowledge-bases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kitforai/openapi/kitforai-knowledge-bases-api-openapi.yml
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
  domain: kitforai.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 02:46:30 2027 GMT
  host: kitforai.com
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
name: Kit For AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kit For AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Kit For AI
provider_slug: kitforai
slug: kitforai-domain-security
source_filename: kitforai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kitforai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 02:46:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kitforai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kitforai/security/kitforai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Memory
- Document Conversion
- RAG
- Knowledge Base
---
