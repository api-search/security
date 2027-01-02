---
api_specs:
- filename: turbopuffer-namespaces-api-openapi.yml
  format: yaml
  label: turbopuffer Namespaces API
  slug: turbopuffer-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbopuffer/openapi/turbopuffer-namespaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: turbopuffer.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Jan 15 14:11:06 2027 GMT
  host: turbopuffer.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 10:52:31 2027 GMT
  host: api.turbopuffer.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: turbopuffer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for turbopuffer, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: turbopuffer
provider_slug: turbopuffer
slug: turbopuffer-domain-security
source_filename: turbopuffer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: turbopuffer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 14:11:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.turbopuffer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 10:52:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: turbopuffer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/turbopuffer/security/turbopuffer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Vector Search
- Full-Text Search
- Hybrid Search
- BM25
- Serverless
- Object Storage
- RAG
- Semantic Search
- AI Infrastructure
- Embeddings
---
