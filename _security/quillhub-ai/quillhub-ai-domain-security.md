---
api_specs:
- filename: quillhub-ai-account-api-openapi.yml
  format: yaml
  label: QuillHub Account API
  slug: quillhub-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quillhub-ai/openapi/quillhub-ai-account-api-openapi.yml
- filename: quillhub-ai-ai-knowledge-api-openapi.yml
  format: yaml
  label: QuillHub AI Knowledge API
  slug: quillhub-ai-ai-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quillhub-ai/openapi/quillhub-ai-ai-knowledge-api-openapi.yml
- filename: quillhub-ai-desktop-api-openapi.yml
  format: yaml
  label: QuillHub Desktop API
  slug: quillhub-ai-desktop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quillhub-ai/openapi/quillhub-ai-desktop-api-openapi.yml
- filename: quillhub-ai-public-api-openapi.yml
  format: yaml
  label: QuillHub Public API
  slug: quillhub-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quillhub-ai/openapi/quillhub-ai-public-api-openapi.yml
- filename: quillhub-ai-transcriptions-api-openapi.yml
  format: yaml
  label: QuillHub Transcriptions API
  slug: quillhub-ai-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quillhub-ai/openapi/quillhub-ai-transcriptions-api-openapi.yml
- filename: quillhub-ai-workspaces-api-openapi.yml
  format: yaml
  label: QuillHub Workspaces API
  slug: quillhub-ai-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quillhub-ai/openapi/quillhub-ai-workspaces-api-openapi.yml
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
  domain: quillhub.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 04:09:17 2027 GMT
  host: quillhub.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 10:32:21 2027 GMT
  host: api.quillhub.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: QuillHub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QuillHub, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: QuillHub
provider_slug: quillhub-ai
slug: quillhub-ai-domain-security
source_filename: quillhub-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quillhub.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 04:09:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.quillhub.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 10:32:21 2027 GMT\n  hsts: null\ndomains:\n- domain: quillhub.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quillhub-ai/security/quillhub-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Transcription
- Artificial Intelligence
- Audio
- Video
---
