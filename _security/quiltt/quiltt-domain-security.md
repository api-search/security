---
api_specs:
- filename: quiltt-connections-api-openapi.yml
  format: yaml
  label: Quiltt Connections API
  slug: quiltt-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiltt/openapi/quiltt-connections-api-openapi.yml
- filename: quiltt-profiles-api-openapi.yml
  format: yaml
  label: Quiltt Profiles API
  slug: quiltt-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiltt/openapi/quiltt-profiles-api-openapi.yml
- filename: quiltt-session-tokens-api-openapi.yml
  format: yaml
  label: Quiltt Session Tokens API
  slug: quiltt-session-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiltt/openapi/quiltt-session-tokens-api-openapi.yml
- filename: quiltt-webhooks-api-openapi.yml
  format: yaml
  label: Quiltt Webhooks API
  slug: quiltt-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiltt/openapi/quiltt-webhooks-api-openapi.yml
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
  domain: quiltt.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - postman
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: quiltt.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 15:47:00 2027 GMT
  host: www.quiltt.io
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  2 22:51:49 2027 GMT
  host: www.quiltt.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 22 18:12:15 2027 GMT
  host: api.quiltt.io
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Quiltt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quiltt, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Quiltt
provider_slug: quiltt
slug: quiltt-domain-security
source_filename: quiltt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.quiltt.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 15:47:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.quiltt.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 22:51:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.quiltt.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 18:12:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: quiltt.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: quiltt.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quiltt/security/quiltt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Fintech
- Open Banking
- Financial Data
- Aggregation
- GraphQL
---
