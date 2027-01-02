---
api_specs:
- filename: mysiren-ai-account-webhooks-api-openapi.yml
  format: yaml
  label: Siren Account Webhooks API
  slug: mysiren-ai-account-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mysiren-ai/openapi/mysiren-ai-account-webhooks-api-openapi.yml
- filename: mysiren-ai-health-api-openapi.yml
  format: yaml
  label: Siren Health API
  slug: mysiren-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mysiren-ai/openapi/mysiren-ai-health-api-openapi.yml
- filename: mysiren-ai-programmatic-ads-api-openapi.yml
  format: yaml
  label: Siren Programmatic Ads API
  slug: mysiren-ai-programmatic-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mysiren-ai/openapi/mysiren-ai-programmatic-ads-api-openapi.yml
- filename: mysiren-ai-programmatic-api-openapi.yml
  format: yaml
  label: Siren Programmatic API
  slug: mysiren-ai-programmatic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mysiren-ai/openapi/mysiren-ai-programmatic-api-openapi.yml
- filename: mysiren-ai-programmatic-help-api-openapi.yml
  format: yaml
  label: Siren Programmatic Help API
  slug: mysiren-ai-programmatic-help-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mysiren-ai/openapi/mysiren-ai-programmatic-help-api-openapi.yml
- filename: mysiren-ai-studio-api-openapi.yml
  format: yaml
  label: Siren Studio API
  slug: mysiren-ai-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mysiren-ai/openapi/mysiren-ai-studio-api-openapi.yml
- filename: mysiren-ai-studio-custom-templates-api-openapi.yml
  format: yaml
  label: Siren Studio Custom Templates API
  slug: mysiren-ai-studio-custom-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mysiren-ai/openapi/mysiren-ai-studio-custom-templates-api-openapi.yml
- filename: mysiren-ai-studio-sessions-api-openapi.yml
  format: yaml
  label: Siren Studio Sessions API
  slug: mysiren-ai-studio-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mysiren-ai/openapi/mysiren-ai-studio-sessions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: mysiren.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 14:31:19 2027 GMT
  host: mysiren.ai
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 15 12:54:40 2027 GMT
  host: api.mysiren.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Siren Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Siren, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Siren
provider_slug: mysiren-ai
slug: mysiren-ai-domain-security
source_filename: mysiren-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mysiren.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 14:31:19 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.mysiren.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 12:54:40 2027 GMT\n  hsts: null\ndomains:\n- domain: mysiren.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mysiren-ai/security/mysiren-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Marketing
- Video
- Advertising
- Software-as-a-Service
---
