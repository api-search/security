---
api_specs:
- filename: vectorizer-ai-account-api-openapi.yml
  format: yaml
  label: Vectorizer.AI Account API
  slug: vectorizer-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorizer-ai/openapi/vectorizer-ai-account-api-openapi.yml
- filename: vectorizer-ai-vectorization-api-openapi.yml
  format: yaml
  label: Vectorizer.AI Vectorization API
  slug: vectorizer-ai-vectorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorizer-ai/openapi/vectorizer-ai-vectorization-api-openapi.yml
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
  domain: vectorizer.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 18 23:59:59 2027 GMT
  host: vectorizer.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 18 23:59:59 2027 GMT
  host: api.vectorizer.ai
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
name: Vectorizer.AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vectorizer.AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vectorizer.AI
provider_slug: vectorizer-ai
slug: vectorizer-ai-domain-security
source_filename: vectorizer-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vectorizer.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.vectorizer.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vectorizer.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vectorizer-ai/security/vectorizer-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- image vectorization
- raster to vector
- Image Conversion
- SVG
- PDF
- EPS
- DXF
---
