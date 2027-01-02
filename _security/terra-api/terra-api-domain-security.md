---
api_specs:
- filename: terra-api-activity-api-openapi.yml
  format: yaml
  label: Terra Activity API
  slug: terra-api-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terra-api/openapi/terra-api-activity-api-openapi.yml
- filename: terra-api-athlete-api-openapi.yml
  format: yaml
  label: Terra Athlete API
  slug: terra-api-athlete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terra-api/openapi/terra-api-athlete-api-openapi.yml
- filename: terra-api-authentication-api-openapi.yml
  format: yaml
  label: Terra Authentication API
  slug: terra-api-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terra-api/openapi/terra-api-authentication-api-openapi.yml
- filename: terra-api-body-api-openapi.yml
  format: yaml
  label: Terra Body API
  slug: terra-api-body-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terra-api/openapi/terra-api-body-api-openapi.yml
- filename: terra-api-daily-api-openapi.yml
  format: yaml
  label: Terra Daily API
  slug: terra-api-daily-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terra-api/openapi/terra-api-daily-api-openapi.yml
- filename: terra-api-integrations-api-openapi.yml
  format: yaml
  label: Terra Integrations API
  slug: terra-api-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terra-api/openapi/terra-api-integrations-api-openapi.yml
- filename: terra-api-menstruation-api-openapi.yml
  format: yaml
  label: Terra Menstruation API
  slug: terra-api-menstruation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terra-api/openapi/terra-api-menstruation-api-openapi.yml
- filename: terra-api-nutrition-api-openapi.yml
  format: yaml
  label: Terra Nutrition API
  slug: terra-api-nutrition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terra-api/openapi/terra-api-nutrition-api-openapi.yml
- filename: terra-api-sleep-api-openapi.yml
  format: yaml
  label: Terra Sleep API
  slug: terra-api-sleep-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terra-api/openapi/terra-api-sleep-api-openapi.yml
- filename: terra-api-users-api-openapi.yml
  format: yaml
  label: Terra Users API
  slug: terra-api-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terra-api/openapi/terra-api-users-api-openapi.yml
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
  domain: tryterra.co
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - google
  - openai
  - stripe
hosts:
- cert_expires: Feb 26 10:55:25 2027 GMT
  host: tryterra.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 07:22:26 2027 GMT
  host: docs.tryterra.co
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
- cert_expires: Feb 24 05:37:16 2027 GMT
  host: api.tryterra.co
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Terra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Terra, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Terra
provider_slug: terra-api
slug: terra-api-domain-security
source_filename: terra-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tryterra.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 10:55:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.tryterra.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 07:22:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tryterra.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 05:37:16 2027 GMT\n  hsts: null\ndomains:\n- domain: tryterra.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - google\n  - openai\n  - stripe\n  mx: 6\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/terra-api/security/terra-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Wearables
- Health Data
- Fitness
- Aggregator
- Webhook
- Digital Health
---
