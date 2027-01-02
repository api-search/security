---
api_specs:
- filename: stremai-com-admin-api-openapi.yml
  format: yaml
  label: StremAI Admin API
  slug: stremai-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-admin-api-openapi.yml
- filename: stremai-com-auth-api-openapi.yml
  format: yaml
  label: StremAI Auth API
  slug: stremai-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-auth-api-openapi.yml
- filename: stremai-com-dashboard-api-openapi.yml
  format: yaml
  label: StremAI Dashboard API
  slug: stremai-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-dashboard-api-openapi.yml
- filename: stremai-com-health-api-openapi.yml
  format: yaml
  label: StremAI Health API
  slug: stremai-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-health-api-openapi.yml
- filename: stremai-com-models-api-openapi.yml
  format: yaml
  label: StremAI Models API
  slug: stremai-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-models-api-openapi.yml
- filename: stremai-com-strem-ai-api-openapi.yml
  format: yaml
  label: StremAI Strem AI API
  slug: stremai-com-strem-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-strem-ai-api-openapi.yml
- filename: stremai-com-tenants-api-openapi.yml
  format: yaml
  label: StremAI Tenants API
  slug: stremai-com-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-tenants-api-openapi.yml
- filename: stremai-com-waitlist-api-openapi.yml
  format: yaml
  label: StremAI Waitlist API
  slug: stremai-com-waitlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-waitlist-api-openapi.yml
- filename: stremai-com-chat-completions-api-openapi.yml
  format: yaml
  label: StremAI Chat Completions API
  slug: stremai-com-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-chat-completions-api-openapi.yml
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
  domain: stremai.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 11 15:14:06 2027 GMT
  host: stremai.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar 15 17:29:08 2027 GMT
  host: api.stremai.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: StremAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StremAI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: StremAI
provider_slug: stremai-com
slug: stremai-com-domain-security
source_filename: stremai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stremai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 15:14:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.stremai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 17:29:08 2027 GMT\n  hsts: null\ndomains:\n- domain: stremai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stremai-com/security/stremai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Memory
- Collaboration
- Developer Tools
---
