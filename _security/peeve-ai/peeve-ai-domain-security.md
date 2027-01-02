---
api_specs:
- filename: peeve-ai-analytics-api-openapi.yml
  format: yaml
  label: Peeve Analytics API
  slug: peeve-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peeve-ai/openapi/peeve-ai-analytics-api-openapi.yml
- filename: peeve-ai-ask-api-openapi.yml
  format: yaml
  label: Peeve Ask API
  slug: peeve-ai-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peeve-ai/openapi/peeve-ai-ask-api-openapi.yml
- filename: peeve-ai-configuration-api-openapi.yml
  format: yaml
  label: Peeve Configuration API
  slug: peeve-ai-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peeve-ai/openapi/peeve-ai-configuration-api-openapi.yml
- filename: peeve-ai-contacts-api-openapi.yml
  format: yaml
  label: Peeve Contacts API
  slug: peeve-ai-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peeve-ai/openapi/peeve-ai-contacts-api-openapi.yml
- filename: peeve-ai-hand-offs-api-openapi.yml
  format: yaml
  label: Peeve Hand Offs API
  slug: peeve-ai-hand-offs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peeve-ai/openapi/peeve-ai-hand-offs-api-openapi.yml
- filename: peeve-ai-leads-api-openapi.yml
  format: yaml
  label: Peeve Leads API
  slug: peeve-ai-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peeve-ai/openapi/peeve-ai-leads-api-openapi.yml
- filename: peeve-ai-meetings-api-openapi.yml
  format: yaml
  label: Peeve Meetings API
  slug: peeve-ai-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peeve-ai/openapi/peeve-ai-meetings-api-openapi.yml
- filename: peeve-ai-sessions-api-openapi.yml
  format: yaml
  label: Peeve Sessions API
  slug: peeve-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peeve-ai/openapi/peeve-ai-sessions-api-openapi.yml
- filename: peeve-ai-users-api-openapi.yml
  format: yaml
  label: Peeve Users API
  slug: peeve-ai-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peeve-ai/openapi/peeve-ai-users-api-openapi.yml
- filename: peeve-ai-webhooks-api-openapi.yml
  format: yaml
  label: Peeve Webhooks API
  slug: peeve-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peeve-ai/openapi/peeve-ai-webhooks-api-openapi.yml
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
  domain: peeve.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 14:55:42 2027 GMT
  host: peeve.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 10:02:37 2027 GMT
  host: docs.peeve.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 17 02:15:50 2027 GMT
  host: api.peeve.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Peeve Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Peeve, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Peeve
provider_slug: peeve-ai
slug: peeve-ai-domain-security
source_filename: peeve-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: peeve.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 14:55:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.peeve.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 10:02:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.peeve.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 02:15:50 2027 GMT\n  hsts: null\ndomains:\n- domain: peeve.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/peeve-ai/security/peeve-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Customer Support
- Software-as-a-Service
- In‑app Help
- Backend Integration
- Analytics
---
