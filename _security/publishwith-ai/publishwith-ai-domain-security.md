---
api_specs:
- filename: publishwith-ai-artifacts-api-openapi.yml
  format: yaml
  label: Publish with AI Artifacts API
  slug: publishwith-ai-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publishwith-ai/openapi/publishwith-ai-artifacts-api-openapi.yml
- filename: publishwith-ai-call-api-openapi.yml
  format: yaml
  label: Publish with AI Call API
  slug: publishwith-ai-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publishwith-ai/openapi/publishwith-ai-call-api-openapi.yml
- filename: publishwith-ai-people-api-openapi.yml
  format: yaml
  label: Publish with AI People API
  slug: publishwith-ai-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publishwith-ai/openapi/publishwith-ai-people-api-openapi.yml
- filename: publishwith-ai-publish-api-openapi.yml
  format: yaml
  label: Publish with AI Publish API
  slug: publishwith-ai-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publishwith-ai/openapi/publishwith-ai-publish-api-openapi.yml
- filename: publishwith-ai-search-api-openapi.yml
  format: yaml
  label: Publish with AI Search API
  slug: publishwith-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publishwith-ai/openapi/publishwith-ai-search-api-openapi.yml
- filename: publishwith-ai-upload-api-openapi.yml
  format: yaml
  label: Publish with AI Upload API
  slug: publishwith-ai-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publishwith-ai/openapi/publishwith-ai-upload-api-openapi.yml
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
  domain: publishwith.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb 17 08:17:59 2027 GMT
  host: publishwith.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Publish with AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Publish with AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Publish with AI
provider_slug: publishwith-ai
slug: publishwith-ai-domain-security
source_filename: publishwith-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: publishwith.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 08:17:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: publishwith.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/publishwith-ai/security/publishwith-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Publishing
- Enterprise
- Software-as-a-Service
- Collaboration
---
