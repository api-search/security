---
api_specs:
- filename: saturnsql-com-api-keys-api-openapi.yml
  format: yaml
  label: SaturnSQL API Keys API
  slug: saturnsql-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-api-keys-api-openapi.yml
- filename: saturnsql-com-authentication-api-openapi.yml
  format: yaml
  label: SaturnSQL Authentication API
  slug: saturnsql-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-authentication-api-openapi.yml
- filename: saturnsql-com-connections-api-openapi.yml
  format: yaml
  label: SaturnSQL Connections API
  slug: saturnsql-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-connections-api-openapi.yml
- filename: saturnsql-com-context-api-openapi.yml
  format: yaml
  label: SaturnSQL Context API
  slug: saturnsql-com-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-context-api-openapi.yml
- filename: saturnsql-com-governance-api-openapi.yml
  format: yaml
  label: SaturnSQL Governance API
  slug: saturnsql-com-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-governance-api-openapi.yml
- filename: saturnsql-com-queries-api-openapi.yml
  format: yaml
  label: SaturnSQL Queries API
  slug: saturnsql-com-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-queries-api-openapi.yml
- filename: saturnsql-com-reports-api-openapi.yml
  format: yaml
  label: SaturnSQL Reports API
  slug: saturnsql-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-reports-api-openapi.yml
- filename: saturnsql-com-schedules-api-openapi.yml
  format: yaml
  label: SaturnSQL Schedules API
  slug: saturnsql-com-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-schedules-api-openapi.yml
- filename: saturnsql-com-schema-api-openapi.yml
  format: yaml
  label: SaturnSQL Schema API
  slug: saturnsql-com-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-schema-api-openapi.yml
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
  domain: saturnsql.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 19 14:27:08 2027 GMT
  host: saturnsql.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SaturnSQL Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SaturnSQL, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SaturnSQL
provider_slug: saturnsql-com
slug: saturnsql-com-domain-security
source_filename: saturnsql-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: saturnsql.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 14:27:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: saturnsql.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/saturnsql-com/security/saturnsql-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Database
- Collaboration
- AI Assistant
- Analytics
- Software-as-a-Service
---
