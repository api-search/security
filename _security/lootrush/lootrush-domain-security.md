---
api_specs:
- filename: lootrush-connect-api-openapi.yml
  format: yaml
  label: LootRush Connect API
  slug: lootrush-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lootrush/openapi/lootrush-connect-api-openapi.yml
- filename: lootrush-history-api-openapi.yml
  format: yaml
  label: LootRush History API
  slug: lootrush-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lootrush/openapi/lootrush-history-api-openapi.yml
- filename: lootrush-mcp-api-openapi.yml
  format: yaml
  label: LootRush MCP API
  slug: lootrush-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lootrush/openapi/lootrush-mcp-api-openapi.yml
- filename: lootrush-withdrawals-api-openapi.yml
  format: yaml
  label: LootRush Withdrawals API
  slug: lootrush-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lootrush/openapi/lootrush-withdrawals-api-openapi.yml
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
  domain: lootrush.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 06:02:31 2027 GMT
  host: www.lootrush.com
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
- cert_expires: Feb 25 06:02:31 2027 GMT
  host: docs.lootrush.com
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
- cert_expires: Feb 25 06:02:31 2027 GMT
  host: third-party.lootrush.com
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
name: LootRush Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LootRush, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: LootRush
provider_slug: lootrush
slug: lootrush-domain-security
source_filename: lootrush-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lootrush.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 06:02:31 2027 GMT\n  hsts: null\n- host: docs.lootrush.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 06:02:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: third-party.lootrush.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 06:02:31 2027 GMT\n  hsts: null\ndomains:\n- domain: lootrush.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n \
  \ null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lootrush/security/lootrush-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Gaming
- Cryptocurrency
- Payments
- Withdrawals
- MCP
---
