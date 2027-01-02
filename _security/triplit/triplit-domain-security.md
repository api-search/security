---
api_specs:
- filename: triplit-advanced-api-openapi.yml
  format: yaml
  label: Triplit Advanced API
  slug: triplit-advanced-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplit/openapi/triplit-advanced-api-openapi.yml
- filename: triplit-auth-api-openapi.yml
  format: yaml
  label: Triplit Auth API
  slug: triplit-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplit/openapi/triplit-auth-api-openapi.yml
- filename: triplit-data-api-openapi.yml
  format: yaml
  label: Triplit Data API
  slug: triplit-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplit/openapi/triplit-data-api-openapi.yml
- filename: triplit-schema-api-openapi.yml
  format: yaml
  label: Triplit Schema API
  slug: triplit-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplit/openapi/triplit-schema-api-openapi.yml
- filename: triplit-system-api-openapi.yml
  format: yaml
  label: Triplit System API
  slug: triplit-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplit/openapi/triplit-system-api-openapi.yml
- filename: triplit-webhooks-api-openapi.yml
  format: yaml
  label: Triplit Webhooks API
  slug: triplit-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplit/openapi/triplit-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: triplit.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: triplit.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan  2 10:20:50 2027 GMT
  host: www.triplit.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: <project-id>.triplit.io
  https: false
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Triplit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Triplit, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Triplit
provider_slug: triplit
slug: triplit-domain-security
source_filename: triplit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.triplit.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 10:20:50 2027 GMT\n  hsts: null\n- host: <project-id>.triplit.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: false\ndomains:\n- domain: triplit.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: triplit.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/triplit/security/triplit-domain-security.yml
summary_line: TLSv1.3
tags:
- Database
- Real-Time
- Sync
- Local-First
- Developer Tools
- TypeScript
- Open Source
---
