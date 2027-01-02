---
api_specs:
- filename: githunt-ai-briefs-api-openapi.yml
  format: yaml
  label: githunt-ai Briefs API
  slug: githunt-ai-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/githunt-ai/openapi/githunt-ai-briefs-api-openapi.yml
- filename: githunt-ai-lists-api-openapi.yml
  format: yaml
  label: githunt-ai Lists API
  slug: githunt-ai-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/githunt-ai/openapi/githunt-ai-lists-api-openapi.yml
- filename: githunt-ai-profile-api-openapi.yml
  format: yaml
  label: githunt-ai Profile API
  slug: githunt-ai-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/githunt-ai/openapi/githunt-ai-profile-api-openapi.yml
- filename: githunt-ai-search-api-openapi.yml
  format: yaml
  label: githunt-ai Search API
  slug: githunt-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/githunt-ai/openapi/githunt-ai-search-api-openapi.yml
- filename: githunt-ai-users-api-openapi.yml
  format: yaml
  label: githunt-ai Users API
  slug: githunt-ai-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/githunt-ai/openapi/githunt-ai-users-api-openapi.yml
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
  domain: githunt.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 25 06:40:06 2027 GMT
  host: githunt.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 28 13:52:57 2027 GMT
  host: api.githunt.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: githunt-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for githunt-ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: githunt-ai
provider_slug: githunt-ai
slug: githunt-ai-domain-security
source_filename: githunt-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: githunt.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 25 06:40:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.githunt.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 13:52:57 2027 GMT\n  hsts: null\ndomains:\n- domain: githunt.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/githunt-ai/security/githunt-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Talent
- Recruiting
- Developers
---
