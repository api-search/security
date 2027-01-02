---
api_specs:
- filename: fingoal-enrichment-api-openapi.yml
  format: yaml
  label: FinGoal Enrichment API
  slug: fingoal-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fingoal/openapi/fingoal-enrichment-api-openapi.yml
- filename: fingoal-user-tagging-api-openapi.yml
  format: yaml
  label: FinGoal User Tagging API
  slug: fingoal-user-tagging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fingoal/openapi/fingoal-user-tagging-api-openapi.yml
- filename: fingoal-webhook-configurations-api-openapi.yml
  format: yaml
  label: FinGoal Webhook Configurations API
  slug: fingoal-webhook-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fingoal/openapi/fingoal-webhook-configurations-api-openapi.yml
- filename: fingoal-client-management-api-openapi.yml
  format: yaml
  label: FinGoal Client Management API
  slug: fingoal-client-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fingoal/openapi/fingoal-client-management-api-openapi.yml
- filename: fingoal-fastlink-api-openapi.yml
  format: yaml
  label: FinGoal Fastlink API
  slug: fingoal-fastlink-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fingoal/openapi/fingoal-fastlink-api-openapi.yml
- filename: fingoal-webhooks-api-openapi.yml
  format: yaml
  label: FinGoal Webhooks API
  slug: fingoal-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fingoal/openapi/fingoal-webhooks-api-openapi.yml
- filename: fingoal-oauth-api-openapi.yml
  format: yaml
  label: FinGoal OAUTH API
  slug: fingoal-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fingoal/openapi/fingoal-oauth-api-openapi.yml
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
  domain: fingoal.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - hubspot
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fingoal.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 12 23:11:53 2027 GMT
  host: fingoal.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 09:45:50 2027 GMT
  host: docs.fingoal.dev
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 22:18:08 2027 GMT
  host: findmoney.fingoal.com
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
name: FinGoal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FinGoal, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: FinGoal
provider_slug: fingoal
slug: fingoal-domain-security
source_filename: fingoal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fingoal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 23:11:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.fingoal.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 09:45:50 2027 GMT\n  hsts: false\n- host: findmoney.fingoal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 22:18:08 2027 GMT\n  hsts: null\ndomains:\n- domain: fingoal.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: fingoal.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fingoal/security/fingoal-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Financial Services
- Fintech
- Transaction Enrichment
- Data Enrichment
- Personal Financial Management
- Banking
- Categorization
- Webhook
---
