---
api_specs:
- filename: getsimplo-ai-credits-api-openapi.yml
  format: yaml
  label: Simplo Credits API
  slug: getsimplo-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getsimplo-ai/openapi/getsimplo-ai-credits-api-openapi.yml
- filename: getsimplo-ai-generate-api-openapi.yml
  format: yaml
  label: Simplo Generate API
  slug: getsimplo-ai-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getsimplo-ai/openapi/getsimplo-ai-generate-api-openapi.yml
- filename: getsimplo-ai-openapi-json-api-openapi.yml
  format: yaml
  label: Simplo Openapi.json API
  slug: getsimplo-ai-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getsimplo-ai/openapi/getsimplo-ai-openapi-json-api-openapi.yml
- filename: getsimplo-ai-posts-api-openapi.yml
  format: yaml
  label: Simplo Posts API
  slug: getsimplo-ai-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getsimplo-ai/openapi/getsimplo-ai-posts-api-openapi.yml
- filename: getsimplo-ai-projects-api-openapi.yml
  format: yaml
  label: Simplo Projects API
  slug: getsimplo-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getsimplo-ai/openapi/getsimplo-ai-projects-api-openapi.yml
- filename: getsimplo-ai-uploads-api-openapi.yml
  format: yaml
  label: Simplo Uploads API
  slug: getsimplo-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getsimplo-ai/openapi/getsimplo-ai-uploads-api-openapi.yml
- filename: getsimplo-ai-videos-api-openapi.yml
  format: yaml
  label: Simplo Videos API
  slug: getsimplo-ai-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getsimplo-ai/openapi/getsimplo-ai-videos-api-openapi.yml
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
  domain: getsimplo.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 23 08:32:22 2027 GMT
  host: getsimplo.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 23 08:32:46 2027 GMT
  host: api.getsimplo.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Simplo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Simplo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Simplo
provider_slug: getsimplo-ai
slug: getsimplo-ai-domain-security
source_filename: getsimplo-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getsimplo.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 08:32:22 2027 GMT\n  hsts: false\n- host: api.getsimplo.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 08:32:46 2027 GMT\n  hsts: null\ndomains:\n- domain: getsimplo.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getsimplo-ai/security/getsimplo-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Social Media
- Automation
- Small Business
---
