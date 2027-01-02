---
api_specs:
- filename: dropto-run-abuse-api-openapi.yml
  format: yaml
  label: Dropto Abuse API
  slug: dropto-run-abuse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropto-run/openapi/dropto-run-abuse-api-openapi.yml
- filename: dropto-run-account-api-openapi.yml
  format: yaml
  label: Dropto Account API
  slug: dropto-run-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropto-run/openapi/dropto-run-account-api-openapi.yml
- filename: dropto-run-announcements-api-openapi.yml
  format: yaml
  label: Dropto Announcements API
  slug: dropto-run-announcements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropto-run/openapi/dropto-run-announcements-api-openapi.yml
- filename: dropto-run-auth-api-openapi.yml
  format: yaml
  label: Dropto Auth API
  slug: dropto-run-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropto-run/openapi/dropto-run-auth-api-openapi.yml
- filename: dropto-run-billing-api-openapi.yml
  format: yaml
  label: Dropto Billing API
  slug: dropto-run-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropto-run/openapi/dropto-run-billing-api-openapi.yml
- filename: dropto-run-deploys-api-openapi.yml
  format: yaml
  label: Dropto Deploys API
  slug: dropto-run-deploys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropto-run/openapi/dropto-run-deploys-api-openapi.yml
- filename: dropto-run-health-api-openapi.yml
  format: yaml
  label: Dropto Health API
  slug: dropto-run-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropto-run/openapi/dropto-run-health-api-openapi.yml
- filename: dropto-run-plans-api-openapi.yml
  format: yaml
  label: Dropto Plans API
  slug: dropto-run-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropto-run/openapi/dropto-run-plans-api-openapi.yml
- filename: dropto-run-promotions-api-openapi.yml
  format: yaml
  label: Dropto Promotions API
  slug: dropto-run-promotions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropto-run/openapi/dropto-run-promotions-api-openapi.yml
- filename: dropto-run-site-folders-api-openapi.yml
  format: yaml
  label: Dropto Site folders API
  slug: dropto-run-site-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropto-run/openapi/dropto-run-site-folders-api-openapi.yml
- filename: dropto-run-sites-api-openapi.yml
  format: yaml
  label: Dropto Sites API
  slug: dropto-run-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropto-run/openapi/dropto-run-sites-api-openapi.yml
- filename: dropto-run-support-api-openapi.yml
  format: yaml
  label: Dropto Support API
  slug: dropto-run-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropto-run/openapi/dropto-run-support-api-openapi.yml
- filename: dropto-run-tokens-api-openapi.yml
  format: yaml
  label: Dropto Tokens API
  slug: dropto-run-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropto-run/openapi/dropto-run-tokens-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - mcp
      target: mcp.dropto.run
    published: true
  dnssec: true
  dnssec_validated: true
  domain: dropto.run
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Jan 30 10:18:19 2027 GMT
  host: dropto.run
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dropto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dropto, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Dropto
provider_slug: dropto-run
slug: dropto-run-domain-security
source_filename: dropto-run-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dropto.run\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 10:18:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: dropto.run\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: mcp.dropto.run\n      alpn:\n      - mcp\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/dropto-run/security/dropto-run-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Hosting
- Artificial Intelligence
- Static Sites
- Developer Tools
- Cloud
---
