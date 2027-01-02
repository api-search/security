---
api_specs:
- filename: nectar-hr-analytics-api-openapi.yml
  format: yaml
  label: Nectar Analytics API
  slug: nectar-hr-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nectar-hr/openapi/nectar-hr-analytics-api-openapi.yml
- filename: nectar-hr-custom-awards-api-openapi.yml
  format: yaml
  label: Nectar Custom Awards API
  slug: nectar-hr-custom-awards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nectar-hr/openapi/nectar-hr-custom-awards-api-openapi.yml
- filename: nectar-hr-flows-api-openapi.yml
  format: yaml
  label: Nectar Flows API
  slug: nectar-hr-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nectar-hr/openapi/nectar-hr-flows-api-openapi.yml
- filename: nectar-hr-health-api-openapi.yml
  format: yaml
  label: Nectar Health API
  slug: nectar-hr-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nectar-hr/openapi/nectar-hr-health-api-openapi.yml
- filename: nectar-hr-recognition-api-openapi.yml
  format: yaml
  label: Nectar Recognition API
  slug: nectar-hr-recognition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nectar-hr/openapi/nectar-hr-recognition-api-openapi.yml
- filename: nectar-hr-users-api-openapi.yml
  format: yaml
  label: Nectar Users API
  slug: nectar-hr-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nectar-hr/openapi/nectar-hr-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: nectarhr.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Feb  9 22:49:48 2027 GMT
  host: nectarhr.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 12:25:39 2027 GMT
  host: api.nectarhr.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nectar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nectar, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Nectar
provider_slug: nectar-hr
slug: nectar-hr-domain-security
source_filename: nectar-hr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nectarhr.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 22:49:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.nectarhr.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 12:25:39 2027 GMT\n  hsts: null\ndomains:\n- domain: nectarhr.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  - openai\n  - stripe\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/nectar-hr/security/nectar-hr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Employee Recognition
- Rewards
- Points
- Human Resources
- Employee Engagement
- Culture
- People Operations
- Loyalty & Incentives
---
