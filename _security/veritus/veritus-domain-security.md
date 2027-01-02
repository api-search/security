---
api_specs:
- filename: veritus-calls-api-openapi.yml
  format: yaml
  label: Veritus Calls API
  slug: veritus-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritus/openapi/veritus-calls-api-openapi.yml
- filename: veritus-clients-api-openapi.yml
  format: yaml
  label: Veritus Clients API
  slug: veritus-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritus/openapi/veritus-clients-api-openapi.yml
- filename: veritus-customers-api-openapi.yml
  format: yaml
  label: Veritus Customers API
  slug: veritus-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritus/openapi/veritus-customers-api-openapi.yml
- filename: veritus-interactions-api-openapi.yml
  format: yaml
  label: Veritus Interactions API
  slug: veritus-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritus/openapi/veritus-interactions-api-openapi.yml
- filename: veritus-veritus-api-api-openapi.yml
  format: yaml
  label: Veritus API
  slug: veritus-veritus-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritus/openapi/veritus-veritus-api-api-openapi.yml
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
  domain: veritus.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - hubspot
  - microsoft
  - twilio
  - zoom
hosts:
- cert_expires: Jan 21 07:45:02 2027 GMT
  host: veritus.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 21 07:45:02 2027 GMT
  host: docs.veritus.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 21 07:45:02 2027 GMT
  host: app.veritus.com
  hsts: true
  hsts_max_age: 15552000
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
name: Veritus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Veritus, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Veritus
provider_slug: veritus
slug: veritus-domain-security
source_filename: veritus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: veritus.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 07:45:02 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.veritus.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 07:45:02 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: app.veritus.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 07:45:02 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: veritus.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - google\n  - hubspot\n  - microsoft\n  - twilio\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/veritus/security/veritus-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Consumer Lending
- Collection
- AI Agents
- Voice AI
- Communications
- Compliance
- Debt Collection
---
