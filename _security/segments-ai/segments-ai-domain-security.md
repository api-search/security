---
api_specs:
- filename: segments-ai-datasets-api-openapi.yml
  format: yaml
  label: Segments.ai Datasets API
  slug: segments-ai-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segments-ai/openapi/segments-ai-datasets-api-openapi.yml
- filename: segments-ai-labels-api-openapi.yml
  format: yaml
  label: Segments.ai Labels API
  slug: segments-ai-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segments-ai/openapi/segments-ai-labels-api-openapi.yml
- filename: segments-ai-releases-api-openapi.yml
  format: yaml
  label: Segments.ai Releases API
  slug: segments-ai-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segments-ai/openapi/segments-ai-releases-api-openapi.yml
- filename: segments-ai-samples-api-openapi.yml
  format: yaml
  label: Segments.ai Samples API
  slug: segments-ai-samples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segments-ai/openapi/segments-ai-samples-api-openapi.yml
- filename: segments-ai-label-sets-api-openapi.yml
  format: yaml
  label: Segments.ai Label Sets API
  slug: segments-ai-label-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segments-ai/openapi/segments-ai-label-sets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: segments.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 13 21:00:32 2027 GMT
  host: segments.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 07:25:46 2027 GMT
  host: docs.segments.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 01:01:32 2027 GMT
  host: api.segments.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Segments.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Segments.ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Segments.ai
provider_slug: segments-ai
slug: segments-ai-domain-security
source_filename: segments-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: segments.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 21:00:32 2027 GMT\n  hsts: false\n- host: docs.segments.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 07:25:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.segments.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 01:01:32 2027 GMT\n  hsts: null\ndomains:\n- domain: segments.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/segments-ai/security/segments-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Labeling
- Computer Vision
- Point Cloud
- Annotation
- Machine Learning
---
