---
api_specs:
- filename: kapa-ai-analytics-api-openapi.yml
  format: yaml
  label: kapa.ai Analytics API
  slug: kapa-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kapa-ai/openapi/kapa-ai-analytics-api-openapi.yml
- filename: kapa-ai-chat-api-openapi.yml
  format: yaml
  label: kapa.ai Chat API
  slug: kapa-ai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kapa-ai/openapi/kapa-ai-chat-api-openapi.yml
- filename: kapa-ai-feedback-api-openapi.yml
  format: yaml
  label: kapa.ai Feedback API
  slug: kapa-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kapa-ai/openapi/kapa-ai-feedback-api-openapi.yml
- filename: kapa-ai-projects-api-openapi.yml
  format: yaml
  label: kapa.ai Projects API
  slug: kapa-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kapa-ai/openapi/kapa-ai-projects-api-openapi.yml
- filename: kapa-ai-retrieval-api-openapi.yml
  format: yaml
  label: kapa.ai Retrieval API
  slug: kapa-ai-retrieval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kapa-ai/openapi/kapa-ai-retrieval-api-openapi.yml
- filename: kapa-ai-threads-api-openapi.yml
  format: yaml
  label: kapa.ai Threads API
  slug: kapa-ai-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kapa-ai/openapi/kapa-ai-threads-api-openapi.yml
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
  domain: kapa.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 21 02:50:35 2027 GMT
  host: www.kapa.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 13:39:20 2027 GMT
  host: docs.kapa.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 09:14:50 2027 GMT
  host: api.kapa.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: kapa.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for kapa.ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: kapa.ai
provider_slug: kapa-ai
slug: kapa-ai-domain-security
source_filename: kapa-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kapa.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 02:50:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.kapa.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 13:39:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.kapa.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 09:14:50 2027 GMT\n  hsts: null\ndomains:\n- domain: kapa.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kapa-ai/security/kapa-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Answer Engine
- RAG
- Documentation
- Developer Tools
---
