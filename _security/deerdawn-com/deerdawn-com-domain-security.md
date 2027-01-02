---
api_specs:
- filename: deerdawn-com-auth-api-openapi.yml
  format: yaml
  label: DeerDawn Auth API
  slug: deerdawn-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deerdawn-com/openapi/deerdawn-com-auth-api-openapi.yml
- filename: deerdawn-com-keys-api-openapi.yml
  format: yaml
  label: DeerDawn Keys API
  slug: deerdawn-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deerdawn-com/openapi/deerdawn-com-keys-api-openapi.yml
- filename: deerdawn-com-session-memory-api-openapi.yml
  format: yaml
  label: DeerDawn Session Memory API
  slug: deerdawn-com-session-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deerdawn-com/openapi/deerdawn-com-session-memory-api-openapi.yml
- filename: deerdawn-com-system-api-openapi.yml
  format: yaml
  label: DeerDawn System API
  slug: deerdawn-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deerdawn-com/openapi/deerdawn-com-system-api-openapi.yml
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
      - h2
      - http/1.1
      target: deerdawn.com
    published: true
  dnssec: true
  dnssec_validated: false
  domain: deerdawn.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 16:02:47 2027 GMT
  host: deerdawn.com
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
- cert_expires: Feb  2 11:34:08 2027 GMT
  host: api.deerdawn.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DeerDawn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DeerDawn, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: DeerDawn
provider_slug: deerdawn-com
slug: deerdawn-com-domain-security
source_filename: deerdawn-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: deerdawn.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 16:02:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.deerdawn.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 11:34:08 2027 GMT\n  hsts: null\ndomains:\n- domain: deerdawn.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: deerdawn.com\n      alpn:\n      - h2\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/deerdawn-com/security/deerdawn-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Session Memory
- MCP
- Productivity
- Platform
- Company
---
